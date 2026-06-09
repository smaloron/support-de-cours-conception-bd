# Modélisation orientée graphe

## Introduction

Comment représenteriez-vous votre réseau d'amis sur papier ?
Probablement par des cercles reliés par des traits. Chaque cercle
est une personne, chaque trait est une relation : "ami de",
"collègue de", "frère de". Vous venez d'inventer, à votre façon,
un graphe. Et c'est précisément ainsi que pensent les bases comme
Neo4j.

Là où le modèle relationnel cache les relations dans des clés
étrangères, et où MongoDB les évite par l'embedding, les bases
graphe placent les relations au centre. Une relation n'est pas un
sous-produit du modèle : c'est un objet à part entière, avec son
propre type, ses propres propriétés, sa propre identité. Cette
philosophie change radicalement ce que vous pouvez exprimer et
interroger, surtout quand les liens entre données sont aussi
importants que les données elles-mêmes.

### Nœuds, relations, propriétés

Avez-vous déjà essayé de calculer en SQL le degré de séparation
entre deux personnes dans un réseau social ? Si oui, vous avez
sûrement écrit une requête à rallonge avec des `JOIN` en cascade
et obtenu des performances décevantes. C'est exactement le
problème que les bases graphe résolvent élégamment.

Le modèle de Neo4j repose sur trois éléments très simples :

- Les **nœuds** (nodes) représentent les entités : une personne,
  un film, une ville
- Les **relations** (relationships) connectent deux nœuds avec un
  type et une direction : `KNOWS`, `ACTED_IN`, `LIVES_IN`
- Les **propriétés** (properties) sont des paires clé-valeur
  portées par les nœuds **ou** par les relations

Voici un petit graphe représentant trois personnes et un film :

```mermaid
graph TD
    A[Alice<br/>age: 30]
    B[Bob<br/>age: 32]
    C[Carole<br/>age: 28]
    F[Inception<br/>year: 2010]
    A -->|KNOWS<br/>since: 2018| B
    B -->|KNOWS<br/>since: 2020| C
    A -->|RATED<br/>score: 5| F
    B -->|RATED<br/>score: 4| F
```

Notez quelques points importants. Les relations ont une
**direction** (la flèche), un **type** en majuscules par
convention (`KNOWS`, `RATED`), et peuvent porter des
**propriétés** comme `since` ou `score`. Cette richesse est
impossible à exprimer naturellement en SQL, où une table
d'association n'a pas de "type" propre, juste un nom.

#### Exemple pratique {id="creation-graphe-neo4j"}

Le langage de requête de Neo4j s'appelle **Cypher**. Sa syntaxe
imite visuellement le dessin d'un graphe avec des parenthèses
pour les nœuds et des crochets pour les relations.

```cypher
// Création de trois personnes
CREATE (alice:Person {name: 'Alice', age: 30})
CREATE (bob:Person {name: 'Bob', age: 32})
CREATE (carole:Person {name: 'Carole', age: 28})

// Création d'un film
CREATE (inception:Movie {title: 'Inception', year: 2010})

// Création des relations
MATCH (a:Person {name: 'Alice'}),
      (b:Person {name: 'Bob'})
CREATE (a)-[:KNOWS {since: 2018}]->(b)
```

Lisez la dernière instruction : `(a)-[:KNOWS]->(b)`. Vous
"voyez" littéralement la flèche entre les deux nœuds. C'est
l'esprit Cypher : un dessin ASCII de ce que vous voulez exprimer.

<tip>
Les noms de types de nœuds (appelés labels) sont en CamelCase
singulier (Person, Movie). Les noms de relations sont en
SCREAMING_SNAKE_CASE (KNOWS, ACTED_IN, FOLLOWS). Ces conventions
ne sont pas obligatoires mais largement adoptées dans la
communauté Neo4j.
</tip>

### Cypher contre SQL : la requête par traversée

Vous connaissez les `JOIN` SQL. Vous allez voir comment Cypher
transforme une jointure complexe en une traversée naturelle.

Imaginez la question suivante : "Quels sont les amis des amis
d'Alice qu'elle ne connaît pas encore directement ?". En SQL,
cela implique au moins deux jointures de la table d'association
sur elle-même, avec une exclusion. En Cypher, cela donne :

```cypher
MATCH (alice:Person {name: 'Alice'})-[:KNOWS]->(friend)
      -[:KNOWS]->(fof:Person)
WHERE NOT (alice)-[:KNOWS]->(fof) AND alice <> fof
RETURN fof.name
```

Lisez la requête à haute voix : "Alice connaît un ami, qui
connaît un ami d'ami, et Alice ne connaît pas directement cet
ami d'ami, et ce n'est pas elle-même". La requête se lit comme
une phrase.

Voici une comparaison synthétique des deux approches :

| Aspect             | SQL relationnel        | Cypher (Neo4j)         |
|--------------------|------------------------|------------------------|
| Représentation     | Tables et clés         | Nœuds et relations     |
| Jointures          | `JOIN ... ON ...`      | Motif `-[:REL]->`      |
| Profondeur fixe    | Oui, JOIN par niveau   | Non, `[:REL*1..3]`     |
| Lisibilité réseau  | Faible                 | Élevée                 |
| Performances liens | Dégradation avec degré | Stables (index local)  |

Le dernier point est crucial : dans une base relationnelle,
chaque `JOIN` doit consulter un index pour retrouver les lignes
liées. Plus le graphe est profond, plus c'est coûteux. Dans
Neo4j, chaque nœud connaît directement ses voisins (pointeurs
physiques). Parcourir une relation est en O(1), quelle que soit
la taille de la base.

#### Exemple pratique {id="chemin-variable-cypher"}

Cherchons tous les amis jusqu'au troisième degré, en une seule
requête :

```cypher
MATCH path = (alice:Person {name: 'Alice'})
             -[:KNOWS*1..3]-(other:Person)
WHERE alice <> other
RETURN DISTINCT other.name, length(path) AS distance
ORDER BY distance
```

L'expression `[:KNOWS*1..3]` signifie "suivre la relation KNOWS
entre 1 et 3 sauts". Exprimer cela en SQL nécessiterait une
requête récursive (CTE), bien plus verbeuse et lente.

### Cas d'usage typiques

Quand un graphe vaut-il mieux qu'une base relationnelle ou
documentaire ? La règle empirique est simple : **dès que les
relations entre données sont aussi importantes que les données
elles-mêmes, et qu'on les parcourt en profondeur**.

Quelques domaines où les bases graphe excellent :

- **Réseaux sociaux** : amis, abonnés, recommandations basées
  sur les amis d'amis
- **Moteurs de recommandation** : "les utilisateurs qui ont aimé
  X ont aussi aimé Y"
- **Détection de fraude** : identifier des anneaux de fraudeurs
  reliés par des comptes, adresses, téléphones partagés
- **Gestion d'identités et droits** : qui a accès à quoi, via
  quels rôles, à travers quelle organisation
- **Cartographie de réseaux** : topologie réseau, dépendances
  entre microservices, supply chain

Voici un exemple typique d'analyse de fraude :

```mermaid
graph TD
    P1[Personne A] -->|USES| C1[Compte 1]
    P2[Personne B] -->|USES| C1
    P2 -->|USES| C2[Compte 2]
    P3[Personne C] -->|USES| C2
    P3 -->|USES| C3[Compte 3]
    P1 -->|LIVES_AT| AD[Adresse X]
    P3 -->|LIVES_AT| AD
```

Trois personnes prétendument indépendantes partagent comptes et
adresse. Une requête Cypher de quelques lignes détecte ces
clusters suspects. En SQL, on transpire vite.

<warning>
Ne tombez pas dans le piège inverse : tout n'est pas un graphe.
Pour stocker un catalogue produits consulté par identifiant, ou
des sessions utilisateur volatiles, ou des séries temporelles
massives, un graphe est inadapté. Choisissez l'outil selon la
nature dominante des requêtes, pas selon la mode.
</warning>

#### Exercice 1

Pour chacun des cas suivants, dites si vous choisiriez une base
graphe et justifiez en une phrase :

1. Stocker le catalogue de 50 000 livres d'une bibliothèque,
   consulté principalement par ISBN
2. Analyser qui a recommandé quel livre à qui dans un club de
   lecture, sur plusieurs niveaux
3. Stocker les logs d'accès au site (50 millions de lignes par
   jour)
4. Modéliser les liens hiérarchiques d'une grande entreprise
   (manager, équipe, département) pour des analyses RH

##### Correction exercice 1 {collapsible="true"}

1. **Non graphe**. Accès simple par clé, aucune traversée. Une
   base documentaire ou relationnelle convient mieux.
2. **Oui graphe**. La donnée intéressante est dans les chaînes
   de recommandation, exactement le cas d'usage de Neo4j.
3. **Non graphe**. Données volumineuses et plates, sans
   relations à parcourir. Une base orientée colonnes
   (Cassandra) ou un stockage analytique sera plus adapté.
4. **Oui graphe**. Hiérarchies de profondeur variable, requêtes
   transversales ("qui sont tous les subordonnés directs et
   indirects de X ?") : un graphe excelle.

### Modélisation : nœuds, relations, ou propriétés ?

Une fois choisi le graphe, vient la vraie question : qu'est-ce
qui doit devenir un nœud, qu'est-ce qui doit devenir une
relation, qu'est-ce qui reste une propriété ?

Voici trois critères pour décider :

<deflist>
<def title="Nœud">
Un élément est un nœud s'il a une existence propre, peut être
relié à d'autres éléments, et fait l'objet de requêtes ciblées.
Un acteur, un film, une ville sont des nœuds.
</def>
<def title="Relation">
Un lien est une relation s'il connecte deux nœuds existants, a
un sens, et porte une sémantique métier. ACTED_IN, LIVES_IN,
FRIEND_OF sont des relations.
</def>
<def title="Propriété">
Un attribut est une propriété s'il décrit un nœud ou une
relation, mais n'a pas besoin d'exister indépendamment. Le nom
d'une personne, l'année d'un film, la date d'une rencontre sont
des propriétés.
</def>
</deflist>

Le piège fréquent est de transformer une propriété en nœud
(modélisation excessive) ou l'inverse (sous-modélisation).
Exemple : le **genre** d'un film. Si vous voulez juste
l'afficher, une propriété suffit. Si vous voulez interroger
"quels acteurs jouent surtout dans des comédies ?", il vaut
mieux le promouvoir en nœud relié par `HAS_GENRE`.

```mermaid
graph LR
    F1[Film: Inception]
    F2[Film: Memento]
    G1[Genre: Thriller]
    G2[Genre: Drame]
    F1 -->|HAS_GENRE| G1
    F1 -->|HAS_GENRE| G2
    F2 -->|HAS_GENRE| G1
```

Cette promotion permet de répondre vite à "tous les films d'un
genre" en partant du nœud genre, sans parcourir tous les films.

#### Exemple pratique {id="cinema-graphe-cypher"}

Construisons un petit graphe cinéma avec Cypher :

```cypher
// Nœuds
CREATE (nolan:Director {name: 'Christopher Nolan'})
CREATE (dicaprio:Actor {name: 'Leonardo DiCaprio'})
CREATE (mcconaughey:Actor {name: 'Matthew McConaughey'})
CREATE (inception:Movie {title: 'Inception', year: 2010})
CREATE (interstellar:Movie {title: 'Interstellar', year: 2014})

// Relations de réalisation
MATCH (n:Director {name: 'Christopher Nolan'}),
      (i:Movie {title: 'Inception'})
CREATE (n)-[:DIRECTED]->(i)

MATCH (n:Director {name: 'Christopher Nolan'}),
      (i:Movie {title: 'Interstellar'})
CREATE (n)-[:DIRECTED]->(i)

// Relations de jeu d'acteur
MATCH (a:Actor {name: 'Leonardo DiCaprio'}),
      (i:Movie {title: 'Inception'})
CREATE (a)-[:ACTED_IN {role: 'Cobb'}]->(i)

MATCH (a:Actor {name: 'Matthew McConaughey'}),
      (i:Movie {title: 'Interstellar'})
CREATE (a)-[:ACTED_IN {role: 'Cooper'}]->(i)
```

Et une requête utile : "Quels acteurs ont joué dans un film de
Nolan ?".

```cypher
MATCH (n:Director {name: 'Christopher Nolan'})
      -[:DIRECTED]->(m:Movie)
      <-[:ACTED_IN]-(a:Actor)
RETURN DISTINCT a.name, m.title
```

Lisez le motif : Nolan a réalisé un film, dans lequel un acteur
a joué. Le `<-` indique simplement la direction inverse de la
flèche. Élégant et lisible.

#### Exercice 2

À partir du graphe cinéma ci-dessus, écrivez en Cypher la
requête qui trouve les **acteurs ayant déjà joué dans deux
films du même réalisateur**.

##### Correction exercice 2 {collapsible="true"}

```cypher
MATCH (a:Actor)-[:ACTED_IN]->(m1:Movie)<-[:DIRECTED]-(d:Director)
      -[:DIRECTED]->(m2:Movie)<-[:ACTED_IN]-(a)
WHERE m1 <> m2
RETURN a.name, d.name, collect(DISTINCT m1.title) AS films
```

Le motif décrit "un acteur qui joue dans deux films distincts du
même réalisateur". La condition `m1 <> m2` évite les
appariements triviaux. `collect()` regroupe les titres dans une
liste pour l'affichage.

### Du MCD au graphe

Comment passer d'un schéma relationnel à un graphe ? La
transposition est en général **plus naturelle que vers MongoDB**,
car le MCD décrit déjà des entités et des associations.

| MCD relationnel              | Modèle graphe                |
|------------------------------|------------------------------|
| Entité                       | Nœud avec label              |
| Attribut d'entité            | Propriété du nœud            |
| Association binaire simple   | Relation typée et orientée   |
| Association porteuse de data | Relation avec propriétés     |
| Association n-aire (n > 2)   | Nœud intermédiaire + N rels  |
| Hiérarchie/héritage          | Plusieurs labels par nœud    |

Exemple : une association ternaire "un étudiant suit un cours
avec un enseignant". On crée un nœud intermédiaire `Enrollment`
relié aux trois.

```mermaid
graph LR
    E[Etudiant]
    C[Cours]
    P[Professeur]
    EN[Enrollment<br/>date inscription]
    E -->|ENROLLED_IN| EN
    EN -->|FOR_COURSE| C
    EN -->|TAUGHT_BY| P
```

<note>
Conserver la direction des relations a un sens métier important.
"Alice FOLLOWS Bob" n'est pas la même chose que "Bob FOLLOWS
Alice". Sur Instagram, vous suivez quelqu'un sans qu'il vous
suive en retour. Réfléchissez bien à l'orientation, même si
Cypher permet de parcourir une relation dans les deux sens.
</note>

## Exercice final

Vous concevez la base d'une plateforme professionnelle de type
LinkedIn léger. Les fonctionnalités prévues sont :

1. Les utilisateurs ont un profil avec nom, titre, photo
2. Les utilisateurs se connectent entre eux (relation symétrique
   acceptée par les deux parties)
3. Les utilisateurs travaillent dans une entreprise à une période
   donnée, avec un poste (titre, date début, date fin éventuelle)
4. Les utilisateurs peuvent recommander d'autres utilisateurs
   pour une compétence (Python, gestion projet, etc.)
5. L'application doit pouvoir afficher : le profil complet d'un
   utilisateur, ses relations directes, les entreprises où il a
   travaillé, les compétences recommandées et par qui

Votre tâche :

- Lister les nœuds et leurs propriétés
- Lister les relations et leurs propriétés
- Écrire en Cypher la requête qui retourne le profil complet
  d'un utilisateur donné

### Correction exercice final {collapsible="true"}

**Nœuds identifiés** :

- `User` avec `name`, `headline`, `photo_url`
- `Company` avec `name`, `industry`, `website`
- `Skill` avec `name`

**Relations identifiées** :

- `(User)-[:CONNECTED_TO {since}]->(User)` : connexion
  professionnelle (créée deux fois pour symétriser, ou une fois
  et parcourue sans direction)
- `(User)-[:WORKED_AT {position, start_date, end_date}]->(Company)`
  : un emploi devient une relation porteuse de propriétés
- `(User)-[:RECOMMENDS_FOR]->(Skill)` avec un nœud intermédiaire
  pour porter le recommandeur, ou plus simplement :
  `(User)-[:RECOMMENDS {skill, date}]->(User)` reliant le
  recommandeur au recommandé

Le choix entre une relation portant la compétence et un nœud
`Skill` partagé dépend des requêtes : si on veut "tous les
utilisateurs recommandés pour Python", un nœud `Skill` partagé
est préférable. Modélisons ainsi :

```mermaid
graph TD
    U1[User: Alice]
    U2[User: Bob]
    U3[User: Carole]
    C1[Company: Acme]
    S1[Skill: Python]
    U1 -->|CONNECTED_TO<br/>since: 2020| U2
    U1 -->|WORKED_AT<br/>position: Dev| C1
    U2 -->|WORKED_AT<br/>position: PO| C1
    U2 -->|RECOMMENDED<br/>for_skill: Python| U1
    U1 -->|HAS_SKILL| S1
```

**Requête profil complet d'Alice** :

```cypher
MATCH (alice:User {name: 'Alice'})
OPTIONAL MATCH (alice)-[:CONNECTED_TO]-(friend:User)
OPTIONAL MATCH (alice)-[w:WORKED_AT]->(c:Company)
OPTIONAL MATCH (alice)-[:HAS_SKILL]->(s:Skill)
OPTIONAL MATCH (recommender:User)
              -[r:RECOMMENDED {for_skill: s.name}]->(alice)
RETURN alice,
       collect(DISTINCT friend.name) AS connections,
       collect(DISTINCT {
         company: c.name,
         position: w.position,
         from: w.start_date,
         to: w.end_date
       }) AS jobs,
       collect(DISTINCT {
         skill: s.name,
         recommended_by: recommender.name
       }) AS endorsed_skills
```

Quelques points à noter :

- `OPTIONAL MATCH` permet de récupérer le profil même si Alice
  n'a aucune connexion, aucun emploi, ou aucune compétence
  recommandée (équivalent du `LEFT JOIN` en SQL)
- `collect(DISTINCT ...)` agrège les résultats multiples en
  listes, évitant les lignes dupliquées
- La relation `CONNECTED_TO` est parcourue sans direction
  (`-[:CONNECTED_TO]-` au lieu de `-[:CONNECTED_TO]->`) pour
  refléter sa nature symétrique

Cette unique requête remplace ce qui demanderait en SQL au moins
trois requêtes ou une jointure massive avec agrégation. C'est la
force du modèle graphe : la requête épouse la forme de la
question.

## Conclusion de la partie

Vous savez désormais penser **graphe** : nœuds, relations
typées, propriétés. Vous avez vu que la valeur ajoutée se révèle
quand les liens sont riches et nombreux, et que Cypher transforme
des requêtes SQL pénibles en motifs lisibles à voix haute. Vous
connaissez le triptyque de modélisation (nœud, relation,
propriété) et savez quand promouvoir une propriété en nœud.

Dans la prochaine partie, vous découvrirez deux familles encore
différentes : les bases clé-valeur (Redis), redoutables de
simplicité et de vitesse, et les bases orientées colonnes
(Cassandra), conçues pour la scalabilité massive. Vous verrez
aussi comment décider, face à un projet réel, quelle famille
choisir, ou comment les combiner.

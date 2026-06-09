# Clé-valeur, colonnes larges, et synthèse MCD vers NoSQL

## Introduction

Avez-vous déjà utilisé une consigne automatique en gare ? Vous
insérez un objet, vous recevez un code. Plus tard, vous tapez le
code, vous récupérez votre objet. Aucune question sur le contenu,
aucune indexation par couleur ou par poids : juste une
correspondance code-objet, ultra-rapide. C'est exactement le
fonctionnement d'une base clé-valeur.

Dans cette partie, vous allez découvrir deux familles
complémentaires aux précédentes : les bases clé-valeur, championnes
de la simplicité et de la vitesse, et les bases orientées colonnes,
pensées pour les très grands volumes distribués. Puis vous prendrez
de la hauteur pour synthétiser : face à un MCD existant ou à un
nouveau projet, comment décider quelle famille adopter, et même
comment les combiner.

### Redis et la simplicité clé-valeur

À quoi reconnaît-on un bon outil ? À ce qu'il fait une chose, et la
fait extrêmement bien. Redis est ce genre d'outil. Sa promesse :
stocker des valeurs accessibles par clé, en mémoire, à la
nanoseconde.

Le modèle est aussi simple qu'un dictionnaire Python :

- Une **clé** (chaîne de caractères) identifie une valeur
- Une **valeur** peut être de plusieurs types : chaîne, liste,
  hash, set, sorted set
- Aucune relation entre clés, aucun index secondaire (ou presque),
  aucun schéma

```mermaid
graph TD
    DB[Base Redis]
    DB --> K1["user:1042 → hash<br/>name, email, age"]
    DB --> K2["cart:1042 → list<br/>prod_3, prod_7, prod_9"]
    DB --> K3["session:abc123 → string<br/>user_id=1042"]
    DB --> K4["leaderboard → sorted set<br/>alice:300, bob:280"]
```

La convention de nommage des clés est essentielle : on utilise un
**namespace** séparé par `:`, par exemple `user:1042` ou
`order:2026:janvier:001`. Cette structure est purement
conventionnelle (Redis ne la comprend pas), mais elle permet
l'organisation et le filtrage par pattern.

#### Exemple pratique {id="redis-types"}

Voyons les principaux types et leurs commandes typiques :

```text
# Strings (compteurs, caches simples)
SET page:home:views 1500
INCR page:home:views
GET page:home:views

# Hashes (objet structuré)
HSET user:1042 name "Alice" email "alice@example.fr" age 30
HGET user:1042 email
HGETALL user:1042

# Lists (file d'attente, historique)
LPUSH notifications:1042 "Nouveau message"
LRANGE notifications:1042 0 9

# Sets (collections sans doublons)
SADD followers:42 1042 1099 1234
SISMEMBER followers:42 1099

# Sorted sets (classements)
ZADD leaderboard 300 "alice" 280 "bob" 250 "carole"
ZREVRANGE leaderboard 0 2 WITHSCORES
```

Chaque type a un cas d'usage canonique. Les sorted sets, par
exemple, donnent un classement instantané et trié sans aucun
calcul ad-hoc. Une opération `ZADD` suivie d'un `ZREVRANGE` répond
à "qui sont les 10 meilleurs joueurs ?" en quelques microsecondes.

<tip>
Redis permet aussi de définir un TTL (time to live) sur chaque
clé avec EXPIRE ou directement à l'écriture. Une session
utilisateur de 30 minutes : SET session:abc123 user_id_1042 EX
1800. Passé ce délai, Redis supprime la clé automatiquement.
Idéal pour les caches et les données volatiles.
</tip>

### Cas d'usage de Redis

Redis n'est presque jamais utilisé comme base principale. Il vient
en complément d'une base de référence (PostgreSQL, MongoDB) pour
accélérer ce qui est lent ou pour stocker ce qui est éphémère.

Quelques cas classiques :

- **Cache de pages ou requêtes** : on conserve quelques minutes le
  résultat d'une requête coûteuse
- **Sessions utilisateurs** : stockage temporaire avec expiration
  automatique
- **Files d'attente** : LPUSH/RPOP pour des traitements
  asynchrones légers
- **Compteurs en temps réel** : nombre de vues, likes, présences
  en ligne
- **Classements** : top joueurs, articles les plus lus
- **Pub/Sub** : diffusion de messages entre services en mémoire

#### Exercice 1

Vous concevez le panier d'achat d'un site e-commerce, accessible
en moins de 50 ms même en période de soldes. Le panier doit
contenir les identifiants produits et leurs quantités, expirer
après 24 heures d'inactivité, et survivre à un changement de page.

Proposez la structure Redis adaptée (type, clé, exemple
d'opérations).

##### Correction exercice 1 {collapsible="true"}

**Structure proposée** : un **hash** par utilisateur, clé
`cart:<user_id>`, champs = identifiants produits, valeurs =
quantités. Le hash permet d'ajouter, modifier, retirer un produit
sans relire tout le panier.

```text
# Ajouter ou mettre à jour 2 unités du produit 7
HSET cart:1042 prod_7 2

# Retirer un produit
HDEL cart:1042 prod_7

# Voir le panier complet
HGETALL cart:1042

# Renouveler le TTL à chaque action utilisateur
EXPIRE cart:1042 86400
```

Le `EXPIRE` à 86400 secondes (24h) est rafraîchi à chaque
interaction, garantissant l'expiration après inactivité. Si
l'utilisateur valide la commande, on copie le contenu du hash
dans la base principale (PostgreSQL) puis on supprime la clé
Redis avec `DEL cart:1042`.

### Cassandra et les colonnes larges

Comment stocker des milliards de lignes accessibles en
millisecondes, sur des centaines de serveurs, sans goulot
d'étranglement central ? C'est le problème que Cassandra résout,
en partant de principes radicaux.

Le modèle Cassandra ressemble en surface à du relationnel : il y a
des tables, des colonnes, des lignes. Mais sous le capot, tout est
différent. Une table Cassandra est répartie en **partitions**,
distribuées sur plusieurs nœuds par hachage d'une **clé de
partition**. Chaque partition contient des lignes triées par une
**clé de clustering**.

```mermaid
graph TD
    T[Table: messages_par_utilisateur]
    T --> P1[Partition user_id=1042]
    T --> P2[Partition user_id=2056]
    T --> P3[Partition user_id=3071]
    P1 --> L1[date=2026-05-22 contenu=...]
    P1 --> L2[date=2026-05-21 contenu=...]
    P2 --> L3[date=2026-05-22 contenu=...]
```

La conséquence pratique est forte : **on conçoit la table autour
de la requête principale**. Si l'application demande souvent "les
derniers messages de l'utilisateur X triés par date", on crée une
table dont la clé de partition est `user_id` et la clé de
clustering est `date DESC`. La lecture devient un accès direct à
une partition triée, sans tri ni jointure.

#### Exemple pratique {id="cassandra-cql"}

Le langage de requête de Cassandra s'appelle **CQL** (Cassandra
Query Language). Sa syntaxe ressemble à SQL mais avec des
restrictions importantes :

```sql
CREATE TABLE messages_by_user (
  user_id     UUID,
  sent_at     TIMESTAMP,
  message_id  UUID,
  content     TEXT,
  PRIMARY KEY (user_id, sent_at, message_id)
) WITH CLUSTERING ORDER BY (sent_at DESC);

-- Insertion
INSERT INTO messages_by_user
  (user_id, sent_at, message_id, content)
VALUES
  (uuid(), toTimestamp(now()), uuid(), 'Bonjour !');

-- Lecture des 20 derniers messages d'un utilisateur
SELECT content, sent_at FROM messages_by_user
WHERE user_id = ?
LIMIT 20;
```

Notez la clé primaire composite : `(user_id, sent_at,
message_id)`. Le premier élément est la clé de partition, les
suivants forment la clé de clustering. Cette table répond
efficacement à "messages d'un utilisateur par date". Si vous
voulez en plus "messages d'une conversation", vous créerez une
**deuxième table** avec une clé différente.

<warning>
Cette duplication des données entre tables est volontaire et
assumée en Cassandra. Le stockage est bon marché, la lecture
rapide est précieuse. Stocker la même information dans deux
tables structurées différemment est une bonne pratique, pas une
erreur. C'est le contraire exact de la normalisation
relationnelle.
</warning>

### Cas d'usage de Cassandra

Cassandra brille sur des volumes massifs, des écritures
intensives, et un besoin de haute disponibilité. En contrepartie,
elle est inadaptée aux requêtes ad-hoc, aux jointures, aux
transactions multi-lignes complexes.

Quelques domaines typiques :

- **Logs et événements** : capture d'événements applicatifs,
  télémétrie, traces
- **Séries temporelles** : mesures IoT, métriques de monitoring
- **Messageries** : timeline d'utilisateur, historiques de
  conversation
- **Catalogues à très grand volume** : produits, contenus, où la
  recherche se fait par identifiant ou par filtre simple

Voici la comparaison synthétique des quatre familles avec leurs
points forts :

| Famille     | Représentant | Force principale         | Faiblesse              |
|-------------|--------------|--------------------------|------------------------|
| Document    | MongoDB      | Schéma flexible riche    | Jointures multiples    |
| Clé-valeur  | Redis        | Vitesse extrême          | Requêtes complexes     |
| Colonnes    | Cassandra    | Volume et écriture       | Requêtes non prévues   |
| Graphe      | Neo4j        | Relations profondes      | Volumes très massifs   |

#### Exercice 2

Pour chacun des scénarios suivants, identifiez la famille NoSQL
(ou relationnelle) la plus adaptée et justifiez en une phrase :

1. Compteur de likes en temps réel sur des articles, avec mise à
   jour à chaque clic
2. Plateforme de cours en ligne : utilisateurs, cours, leçons,
   quiz, certifications, paiements
3. Capture des données de 100 000 capteurs envoyant une mesure
   par seconde
4. Détection de communautés dans un réseau social de 10 millions
   d'utilisateurs

##### Correction exercice 2 {collapsible="true"}

1. **Redis (clé-valeur)**. Compteur incrémental fréquent, valeur
   simple, besoin de vitesse. `INCR likes:article:42` fait le
   travail en microsecondes.
2. **PostgreSQL (relationnel)**. Domaine structuré, fortes
   contraintes d'intégrité (paiements, certifications),
   transactions multi-tables. NoSQL apporterait plus de problèmes
   que de bénéfices.
3. **Cassandra (colonnes)**. Écritures massives en continu,
   lectures par capteur et plage de temps. Cas d'école pour
   Cassandra ou une base spécialisée timeseries.
4. **Neo4j (graphe)**. Détection de communautés = parcours de
   graphe et algorithmes type Louvain. Exactement ce que Neo4j
   propose nativement.

### Du MCD au NoSQL : tableau de synthèse

Vous savez maintenant penser dans chaque famille. Voici un tableau
récapitulatif pour transposer un MCD relationnel selon le type de
base NoSQL choisi :

| Concept MCD      | Document (Mongo)        | Graphe (Neo4j)      | Clé-valeur (Redis)  | Colonnes (Cassandra) |
|------------------|-------------------------|---------------------|---------------------|----------------------|
| Entité           | Document                | Nœud                | Valeur sous clé     | Ligne dans table     |
| Attribut         | Champ du document       | Propriété           | Champ d'un hash     | Colonne              |
| Association 1:1  | Embedding               | Relation orientée   | Clé liée            | Colonne référence    |
| Association 1:N  | Embedding ou référence  | Relation orientée   | Liste sous clé      | Table dédiée par clé |
| Association N:N  | Référence double sens   | Relation symétrique | Sets croisés        | Deux tables symétriques |
| Contrainte unicité | Index unique          | Contrainte node key | Naturelle par clé   | Clé primaire         |
| Intégrité référentielle | Applicative      | Native (relations)  | Applicative         | Applicative          |

Une lecture verticale révèle la philosophie de chaque famille :

- **Mongo** regroupe ce qui est lu ensemble
- **Neo4j** modélise les liens en tant que tels
- **Redis** suppose un seul axe d'accès, la clé
- **Cassandra** prévoit une table par requête

### Critères de choix : SQL ou NoSQL ?

Comment décider sur un projet réel ? Voici une grille pratique
articulée autour de questions à se poser dans l'ordre :

<procedure title="Choisir entre SQL et NoSQL" id="choix-sql-nosql">
<step>
<b>Le domaine est-il fortement transactionnel ?</b> Paiements,
réservations, comptabilité ? Si oui, SQL relationnel par défaut.
Les transactions ACID multi-tables sont quasi gratuites en SQL,
coûteuses ou impossibles en NoSQL.
</step>
<step>
<b>Les requêtes principales sont-elles prévisibles ?</b> Si les
écrans et exports sont connus, NoSQL peut s'adapter en
optimisant pour ces requêtes. Si l'utilisateur fera des
requêtes ad-hoc imprévues, SQL est plus flexible.
</step>
<step>
<b>Quel est le volume cible et la projection sur 3 ans ?</b>
Quelques millions de lignes : SQL suffit. Plusieurs milliards de
lignes ou téraoctets : NoSQL distribué devient nécessaire.
</step>
<step>
<b>Le schéma évolue-t-il fréquemment ?</b> Domaine instable,
champs émergents, multi-tenants avec besoins différents : NoSQL
documentaire pardonne mieux. Schéma stable et critique : SQL.
</step>
<step>
<b>La nature des données dominantes</b> : très liées (graphe),
massivement écrites (colonnes), volatiles et chaudes
(clé-valeur), riches et imbriquées (document), normalisées et
contraintes (relationnel).
</step>
</procedure>

<note>
En 2026, l'approche **polyglot persistence** est devenue
mainstream. Une application sérieuse combine souvent : PostgreSQL
pour le domaine métier transactionnel, Redis pour le cache et les
sessions, Elasticsearch pour la recherche full-text, et parfois
Neo4j ou MongoDB pour des sous-domaines spécifiques. Choisir une
seule famille n'est presque jamais la bonne réponse à grande
échelle.
</note>

## Exercice final

Vous êtes architecte sur un projet de plateforme MOOC (cours en
ligne massifs) avec les caractéristiques suivantes :

- **Utilisateurs** : 2 millions, avec profils enrichis (bio,
  photos, badges)
- **Cours** : 5 000 cours composés de modules et de leçons (texte,
  vidéo, quiz)
- **Progression** : chaque utilisateur a une progression par
  leçon, mise à jour en temps réel
- **Recommandations** : "les apprenants comme vous ont aussi suivi
  X et Y" basées sur des similarités
- **Sessions de connexion** : 500 000 utilisateurs actifs
  simultanément en pointe
- **Paiements** : abonnements mensuels, transactions critiques

Votre tâche : proposez une architecture **polyglot** avec 3 ou 4
bases de données différentes, en justifiant chaque choix par les
critères vus ci-dessus. Présentez sous forme de tableau.

### Correction exercice final {collapsible="true"}

**Architecture polyglot proposée** :

| Base choisie | Données stockées | Justification |
|--------------|-----------------|---------------|
| PostgreSQL   | Utilisateurs (compte, email, hash mot de passe), abonnements, paiements, transactions | Données critiques avec ACID, contraintes fortes, requêtes structurées sur abonnements et factures |
| MongoDB      | Catalogue cours, modules, leçons, contenus pédagogiques riches | Structure imbriquée naturelle (cours > modules > leçons), schéma évolutif selon types de leçons (vidéo, texte, quiz, code) |
| Redis        | Sessions actives, cache de pages, file de notifications, compteurs (vues, likes) | Volatilité, vitesse extrême requise, TTL natif pour sessions, 500k utilisateurs simultanés |
| Neo4j        | Graphe utilisateurs-cours pour recommandations "apprenants similaires" | Calculs de similarité et parcours type "amis d'amis", algorithmes natifs (Louvain, PageRank) |

**Justification globale** :

Un seul SGBD ne couvre pas tous les besoins efficacement. Le
relationnel reste indispensable pour ce qui est transactionnel
(paiements). MongoDB excelle pour le contenu pédagogique
hétérogène. Redis répond au besoin de vitesse et de volatilité
des sessions et du cache. Neo4j permet les recommandations
graphes que d'autres bases peinent à fournir avec la même
élégance et performance.

**Alternative pour la progression** : on pourrait stocker la
progression utilisateur dans Cassandra plutôt que dans MongoDB ou
PostgreSQL, car :

- Écritures massives et continues (chaque seconde regardée d'une
  vidéo)
- Requête prévisible : progression d'un utilisateur sur un cours,
  triée par date
- Pas besoin de jointure complexe

Le tableau Cassandra `progress_by_user` aurait `user_id` en clé de
partition et `(course_id, lesson_id)` en clé de clustering. C'est
le profil exact d'un cas Cassandra réussi.

**Architecture résultante** :

```mermaid
graph TD
    APP[Application MOOC]
    APP --> PG[PostgreSQL<br/>Comptes et paiements]
    APP --> MG[MongoDB<br/>Catalogue de cours]
    APP --> RD[Redis<br/>Sessions et cache]
    APP --> NE[Neo4j<br/>Recommandations]
    APP --> CA[Cassandra<br/>Progression temps réel]
```

Cette diversité a un coût opérationnel (5 systèmes à maintenir,
monitorer, sauvegarder) qu'il faut peser face aux bénéfices.
Sur un projet plus modeste, une combinaison à 2 ou 3 bases
seulement est souvent le bon équilibre.

## Conclusion de la partie

Vous avez complété votre tour des grandes familles NoSQL. Vous
savez maintenant que **Redis** offre une vitesse difficile à
égaler pour des cas simples et volatiles, et que **Cassandra**
adresse des volumes que les bases classiques ne supportent pas.
Surtout, vous disposez d'une grille de décision pour choisir, et
de la culture nécessaire pour proposer une architecture polyglot
quand un projet le justifie.

Dans le TP qui suit, vous allez mettre tout cela en pratique sur
un cas concret : modéliser une plateforme de blog d'abord en
relationnel puis en MongoDB, et comparer les deux approches sur
des requêtes réelles. Vous verrez par vous-même ce que chaque
modèle facilite et ce qu'il complique.

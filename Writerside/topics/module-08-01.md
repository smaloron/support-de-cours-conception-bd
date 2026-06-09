# Origines du modèle E/R et notation Chen

## Introduction

Pourquoi étudier une notation vieille de cinquante ans qu'on ne
rencontre quasiment plus dans les outils modernes ? Tout simplement
parce qu'elle est la grand-mère de toutes les autres. Chen, Crow's
Foot, UML, MERISE : toutes ces notations descendent du même papier
fondateur publié en 1976. Comprendre leur racine commune, c'est se
donner la clé pour passer de l'une à l'autre sans effort.

Pensez à la généalogie d'une famille. Si vous comprenez les
caractéristiques des grands-parents, vous repérez instantanément les
traits familiaux chez chaque cousin, même si les visages diffèrent.
La notation de Peter Chen, c'est l'ancêtre que tous les autres
formalismes ont copié, simplifié ou enrichi. Cette première partie
vous offre cette perspective historique, puis vous apprend à lire un
diagramme Chen lorsque vous en croiserez un dans un livre académique
ou un sujet d'examen.

### Histoire et place du modèle Entity/Relationship

Avez-vous déjà ressenti que toute la galaxie informatique parle un
sabir différent du vôtre ? En 1976, c'était pire encore : chaque
fabricant proposait son propre modèle de représentation des
données, chacun incompatible avec les autres. C'est dans ce paysage
que Peter Pin-Shan Chen, jeune chercheur au MIT, publie *The
Entity-Relationship Model: Toward a Unified View of Data*. Un
article de vingt pages qui va bouleverser la discipline et devenir
l'un des papiers les plus cités en informatique.

L'idée de Chen tient en deux mots : **entité** et **relation**.
Avant lui, les bases de données étaient modélisées en termes de
fichiers, de pointeurs, de structures de stockage. Chen propose au
contraire de partir du **sens** : qu'est-ce qui existe dans le
monde réel (les entités), et comment ces choses sont-elles reliées
(les relations) ? Cette idée, totalement intuitive aujourd'hui,
était révolutionnaire à l'époque. Elle ouvre la voie au modèle
conceptuel indépendant de la technologie, et inspirera directement
MERISE quelques années plus tard en France.

Voici une vue d'ensemble de la filiation des notations modernes :

```mermaid
flowchart TD
    A["Peter Chen 1976<br/>Notation Chen historique"]
    B["MERISE 1978<br/>Formalisme français"]
    C["Crow's Foot années 80<br/>Bachman & Barker"]
    D["UML 1997<br/>Diagramme de classes"]
    E["Outils modernes<br/>dbdiagram, Mermaid"]

    A --> B
    A --> C
    A --> D
    C --> E
    D --> E
```

Aujourd'hui, ce que l'on appelle « diagramme E/R » dans 95 % des
cas, c'est en réalité un diagramme en notation Crow's Foot, héritier
direct de Chen mais visuellement très différent. La notation Chen
originelle, elle, ne survit plus que dans deux sphères : les
ouvrages universitaires, et certains sujets d'examen ou de
concours. Vous devez donc la reconnaître pour ne pas être surpris,
mais vous ne la produirez probablement jamais en entreprise.

Voici un tableau récapitulatif de la place actuelle des notations :

| Notation    | Origine       | Adoption industrielle | Adoption pédagogique |
|-------------|---------------|-----------------------|----------------------|
| Chen        | USA, 1976     | Très faible           | Forte (universités)  |
| MERISE      | France, 1978  | Forte en France       | Forte en France      |
| Crow's Foot | USA, années 80| Très forte (mondiale) | Croissante           |
| UML         | Standard 1997 | Forte (architecture)  | Forte                |

#### Exemple pratique {id="exemple-pratique-1"}

Imaginons que l'on souhaite modéliser le concept simple « un client
passe des commandes ». Voici comment ce même concept se traduit
dans les quatre notations. Le sens est identique, seule la forme
graphique change :

```mermaid
flowchart LR
    subgraph MERISE
        M1[CLIENT]
        M2{passe}
        M3[COMMANDE]
        M1 ---|1,n| M2
        M2 ---|1,1| M3
    end
```

```mermaid
erDiagram
    CLIENT ||--o{ COMMANDE : passe
```

Le second diagramme est en Crow's Foot natif Mermaid : on retrouve
exactement la même information, dans un format radicalement plus
compact. C'est cette compacité qui explique son succès dans les
outils modernes.

#### Exercice 1

Voici une liste de quatre extraits de documents que vous pourriez
rencontrer dans votre carrière. Pour chacun, identifiez la notation
employée (Chen, MERISE, Crow's Foot, ou UML) en vous appuyant sur
les indices visuels suivants : losanges, rectangles arrondis,
pattes de corbeau, multiplicités au format `0..*`.

1. Un schéma issu d'un mémoire universitaire avec rectangles,
   losanges et ovales reliés par des traits
2. Un schéma issu de MySQL Workbench avec des rectangles et des
   traits se terminant par trois pattes
3. Un schéma issu d'un cours français avec des cardinalités notées
   `(0,n)` et `(1,1)`
4. Un diagramme de classes avec des compartiments pour attributs et
   méthodes, et des multiplicités notées `1..*`

##### Correction exercice 1 {collapsible="true"}

1. **Notation Chen historique** : la présence simultanée de
   rectangles (entités), de losanges (associations) et d'ovales
   (attributs explicites) est la signature de Chen. C'est typique
   d'un travail académique.

2. **Notation Crow's Foot** : les « trois pattes » à l'extrémité
   des traits sont littéralement la patte de corbeau qui donne son
   nom à la notation. MySQL Workbench utilise Crow's Foot par
   défaut.

3. **Notation MERISE** : le format de cardinalité `(min, max)` est
   la marque distinctive de MERISE. On ne le trouve dans aucune
   autre notation sous cette forme exacte.

4. **Notation UML** : les compartiments dans les rectangles
   (nom, attributs, méthodes) et la notation `1..*` pour les
   multiplicités sont caractéristiques d'UML.

### La notation Chen historique

Imaginez devoir dessiner sur un tableau blanc le concept « les
étudiants suivent des cours, avec une note pour chaque inscription
». Dans la notation Chen, vous ne dessinez pas seulement des cases
reliées par des traits : chaque type d'objet a sa propre forme
géométrique, et même les attributs sont rendus visibles à
l'extérieur des entités. Le résultat est très expressif, très clair
sémantiquement, mais aussi très encombrant. C'est la raison
principale de son abandon par l'industrie : un schéma Chen pour une
base de cinquante tables devient illisible.

Voici les conventions graphiques fondamentales de la notation Chen :

```plantuml
@startuml
skinparam linetype ortho

rectangle "ETUDIANT" as etudiant
card "SUIT" as suit
rectangle "COURS" as cours

usecase "num_etudiant" as ne
usecase "nom" as nom
usecase "intitule" as int
usecase "note" as note

ne -- etudiant
nom -- etudiant
int -- cours
note -- suit

etudiant -- "M" suit
suit -- "N" cours
@enduml
```

Les conventions à retenir :

- **Rectangle** : une entité (un type d'objet du monde réel)
- **Losange** : une association entre entités
- **Ovale** : un attribut (propriété d'une entité ou d'une
  association)
- **Souligné** : l'identifiant (clé primaire), trait sous le nom de
  l'attribut
- **Cardinalités** : notées sur les traits sous forme `1`, `N`,
  `M:N`, sans le détail (min, max) de MERISE

La cardinalité dans Chen est volontairement simplifiée. Là où
MERISE détaille `(0,1)`, `(1,1)`, `(0,n)`, `(1,n)`, Chen se
contente de `1` ou `N`. C'est moins précis, mais souvent suffisant
pour communiquer une idée générale. Pour les associations
*plusieurs à plusieurs*, on note `M:N` (ou parfois `N:M`) pour
indiquer que les deux côtés sont multivalués.

Une variante existe, dite *Chen étendue*, qui ajoute la cardinalité
minimale et maximale (par exemple `(0, N)`). Elle est plus rare
mais utile à connaître si vous rencontrez un schéma qui combine
losanges et notation complète des cardinalités.

#### Exemple pratique {id="exemple-pratique-2"}

Modélisons une bibliothèque simple : des lecteurs empruntent des
livres, et chaque emprunt est daté. Voici la version Chen :

```plantuml
@startuml
skinparam linetype ortho

rectangle "LECTEUR" as l
card "EMPRUNTE" as e
rectangle "LIVRE" as li

usecase "id_lecteur" as idl
usecase "nom" as nom
usecase "isbn" as isbn
usecase "titre" as titre
usecase "date_emprunt" as de

idl -- l
nom -- l
isbn -- li
titre -- li
de -- e

l -- "1" e
e -- "N" li
@enduml
```

Observez deux particularités intéressantes :

- L'attribut `date_emprunt` est rattaché au losange `EMPRUNTE`, pas
  à une entité. Chen exprime nativement les attributs d'association,
  exactement comme MERISE le fait avec ses propriétés
  d'association.
- La cardinalité côté `LECTEUR` est `1`, côté `LIVRE` elle est `N`.
  Cela signifie qu'un emprunt concerne un seul lecteur, mais qu'un
  lecteur peut emprunter plusieurs livres.

#### Exercice 2

Vous trouvez dans un vieux document technique le diagramme Chen
suivant, décrivant une école de musique. Reconstituez les règles de
gestion en français à partir de ce diagramme :

```plantuml
@startuml
skinparam linetype ortho

rectangle "ELEVE" as e
card "PREND" as p
rectangle "COURS" as c
card "ENSEIGNE" as en
rectangle "PROFESSEUR" as pr

usecase "tarif" as t
t -- p

e -- "M" p
p -- "N" c
c -- "N" en
en -- "1" pr
@enduml
```

Énoncez en langage naturel les trois ou quatre règles que ce
schéma exprime, sans utiliser de vocabulaire technique.

##### Correction exercice 2 {collapsible="true"}

Les règles de gestion exprimées par ce diagramme sont les
suivantes :

1. **Un élève peut prendre plusieurs cours, et un cours peut être
   pris par plusieurs élèves.** C'est la lecture de la cardinalité
   `M:N` entre `ELEVE` et `COURS` via l'association `PREND`.

2. **Chaque inscription d'un élève à un cours possède un tarif
   propre.** L'attribut `tarif` est porté par le losange `PREND`,
   ce qui signifie qu'il existe une valeur de tarif par couple
   (élève, cours) et non par élève ou par cours pris isolément.

3. **Un cours est enseigné par un seul professeur, mais un
   professeur peut enseigner plusieurs cours.** C'est la lecture de
   la cardinalité `N:1` entre `COURS` et `PROFESSEUR` via
   l'association `ENSEIGNE`.

4. **L'identité des entités n'est pas précisée sur ce diagramme**,
   ce qui est une limite à noter. Pour une modélisation rigoureuse,
   il faudrait ajouter les ovales soulignés représentant les
   identifiants de chaque entité (par exemple `id_eleve`,
   `id_cours`, `id_professeur`).

## Exercice final

Une association sportive vous demande de modéliser son
fonctionnement. Voici les règles de gestion qu'elle vous communique
lors d'un entretien :

- L'association propose plusieurs activités sportives (yoga,
  escalade, course à pied...). Chaque activité a un nom et une
  durée de séance.
- Chaque adhérent peut s'inscrire à plusieurs activités. Une
  activité a évidemment plusieurs adhérents.
- Pour chaque inscription d'un adhérent à une activité, on doit
  enregistrer la date d'inscription et le tarif négocié.
- Chaque activité est encadrée par un seul moniteur, mais un
  moniteur peut encadrer plusieurs activités.
- Chaque adhérent et chaque moniteur sont identifiés par un
  numéro unique et possèdent un nom.

Votre mission est de produire le diagramme correspondant en
notation Chen, en faisant apparaître clairement les entités, les
associations, les attributs principaux (au moins l'identifiant et
le nom pour chaque entité) et les cardinalités.

### Correction exercice final {collapsible="true"}

Voici une proposition de diagramme Chen complet pour ce cas :

```plantuml
@startuml
skinparam linetype ortho

rectangle "ADHERENT" as a
rectangle "ACTIVITE" as act
rectangle "MONITEUR" as m
card "INSCRIT" as ins
card "ENCADRE" as enc

usecase "id_adherent" as ida
usecase "nom_adherent" as na
usecase "id_activite" as idact
usecase "nom_activite" as nact
usecase "duree" as d
usecase "id_moniteur" as idm
usecase "nom_moniteur" as nm
usecase "date_inscription" as di
usecase "tarif" as t

ida -- a
na -- a
idact -- act
nact -- act
d -- act
idm -- m
nm -- m
di -- ins
t -- ins

a -- "M" ins
ins -- "N" act
act -- "N" enc
enc -- "1" m
@enduml
```

Quelques points de vigilance et de justification pédagogique :

- Les **deux associations distinctes** `INSCRIT` (entre adhérent et
  activité) et `ENCADRE` (entre activité et moniteur) sont bien
  séparées. Chacune a son propre losange. C'est volontaire : tenter
  de fusionner les deux conduirait à une association ternaire
  difficile à interpréter et fausse sémantiquement, car le moniteur
  n'a pas besoin de connaître chaque adhérent individuellement pour
  encadrer l'activité.

- Les attributs `date_inscription` et `tarif` sont **portés par
  l'association** `INSCRIT`, pas par une entité. C'est cohérent : la
  date et le tarif n'existent que dans le contexte d'une
  inscription spécifique. Sans inscription, ces valeurs n'ont pas
  de sens.

- Les identifiants devraient être **soulignés** dans une production
  professionnelle. Cette convention n'est pas restituable
  proprement dans tous les outils, mais elle est essentielle dans
  un livrable formel.

- Les cardinalités utilisent les conventions Chen : `M:N` entre
  adhérent et activité, `N:1` entre activité et moniteur. Notez que
  Chen est moins précis que MERISE : on ne peut pas distinguer ici
  si un adhérent doit obligatoirement être inscrit à au moins une
  activité (cardinalité minimale).

## Conclusion de la partie

Vous avez maintenant en main les origines historiques du modèle
Entity/Relationship et la maîtrise de la notation Chen. Cette
notation, bien que peu utilisée en production, reste fondamentale
pour deux raisons : elle a inspiré toutes les autres, et elle est
souvent rencontrée dans les contextes académiques. Sa caractéristique
principale, l'usage d'ovales pour les attributs, la rend très
explicite mais peu compacte.

Vous êtes désormais armé pour aborder la notation Crow's Foot, celle
que vous croiserez tous les jours dans votre future vie
professionnelle. Vous y retrouverez les mêmes concepts (entités,
associations, cardinalités), mais condensés sous une forme
beaucoup plus dense et plus rapide à produire à grande échelle.

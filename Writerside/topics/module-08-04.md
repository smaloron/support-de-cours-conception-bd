# Conversion entre notations et outils modernes

## Introduction

Vous maîtrisez désormais quatre notations différentes : MERISE,
Chen, Crow's Foot et UML. Mais la vraie compétence professionnelle,
ce n'est pas de savoir produire chacune dans son coin : c'est de
savoir **passer de l'une à l'autre sans perdre d'information**, et
d'utiliser les bons outils pour automatiser cette traduction
quand c'est possible.

Imaginez un traducteur professionnel qui parle français, anglais,
espagnol et allemand. Sa valeur ne vient pas seulement de connaître
chaque langue : elle vient de sa capacité à passer instantanément
d'une langue à l'autre, à repérer les faux-amis, et à mobiliser les
bons outils (dictionnaires, mémoires de traduction, glossaires
métier) pour gagner du temps. C'est exactement votre futur rôle de
concepteur. Cette dernière partie vous outille pour cela.

### Tableau de correspondance complet et règles de conversion

Avez-vous déjà fait du sudoku ? On commence par poser les chiffres
évidents, puis les déductions s'enchaînent. La conversion entre
notations fonctionne pareillement : si on connaît la table de
correspondance, tout le reste devient mécanique. Voici votre table
de correspondance complète, à imprimer et à garder sous la main.

**Tableau 1 : Symboles graphiques selon la notation**


Entité
: MERISE et Chen : rectangle simple
: Crow's Foot : rectangle (souvent avec compartiment d'attributs)
: UML : rectangle à compartiments (nom, attributs, méthodes)

Association
: MERISE : losange (ovale dans certains outils)
: Chen : losange
: Crow's Foot : simple ligne avec verbalisation
: UML : simple ligne avec verbalisation, parfois losange pour
  agrégation/composition

Attribut
: MERISE : listé dans le rectangle de l'entité
: Chen : ovale relié à l'entité
: Crow's Foot : listé dans le rectangle de l'entité avec type
: UML : listé dans le compartiment du milieu de la classe

Identifiant
: MERISE : souligné dans la liste d'attributs
: Chen : ovale souligné
: Crow's Foot : marqueur PK explicite
: UML : marqueur stéréotype ou attribut souligné


**Tableau 2 : Cardinalités selon la notation et position**

| MERISE  | Chen | Crow's Foot | UML       | Position sur le trait |
|---------|------|-------------|-----------|------------------------|
| (0,1)   | 0,1  | `o|`        | `0..1`    | Inversée en CF         |
| (1,1)   | 1    | `||`        | `1`       | Inversée en CF         |
| (0,n)   | N    | `o{`        | `0..*`    | Inversée en CF         |
| (1,n)   | 1..N | `|{`        | `1..*`    | Inversée en CF         |

Mémorisez cette dernière colonne : **MERISE place la cardinalité du
côté où l'on pose la question, Crow's Foot la place du côté où on
lit la réponse**. UML adopte la même convention que Crow's Foot.

Voici une procédure systématique pour convertir un MCD MERISE en
diagramme Crow's Foot, à appliquer sans réfléchir tant que le
réflexe n'est pas acquis :

<procedure title="Convertir un MCD MERISE en diagramme Crow's Foot">
    <step>
        <p>Recopier toutes les entités sous forme de rectangles
        Crow's Foot. Chaque entité devient un rectangle avec ses
        attributs listés à l'intérieur (avec types, marqueurs PK
        et FK).</p>
    </step>
    <step>
        <p>Pour chaque association binaire MERISE, dessiner un
        simple trait entre les deux entités. Verbaliser
        l'association au-dessus du trait.</p>
    </step>
    <step>
        <p>Pour chaque cardinalité MERISE côté entité A, la
        recopier en notation Crow's Foot mais du côté de l'entité
        B (inversion). Convertir avec le tableau de
        correspondance.</p>
    </step>
    <step>
        <p>Pour les associations porteuses de propriétés, créer
        une entité de jonction explicite avec les attributs de
        l'association.</p>
    </step>
    <step>
        <p>Ajouter les marqueurs PK et FK dans les entités selon
        les règles de migration de clé (vu au module 5).</p>
    </step>
</procedure>

#### Exemple pratique {id="exemple-pratique-1"}

Voici un MCD MERISE simple et sa conversion pas à pas vers chacune
des trois autres notations. Cas étudié : une plateforme de location
de vélos en libre-service.

**Schéma de départ en MERISE** :

```mermaid
flowchart LR
    U[UTILISATEUR<br/>id_user<br/>nom<br/>email]
    L{loue}
    V[VELO<br/>id_velo<br/>modele<br/>etat]
    U ---|0,n| L
    L ---|0,n| V
    L -.-|date_debut<br/>date_fin| L
```

**Conversion en Crow's Foot Mermaid** :

```mermaid
erDiagram
    UTILISATEUR ||--o{ LOCATION : effectue
    VELO ||--o{ LOCATION : concerne

    UTILISATEUR {
        int id_user PK
        string nom
        string email
    }
    VELO {
        int id_velo PK
        string modele
        string etat
    }
    LOCATION {
        int id_user FK
        int id_velo FK
        datetime date_debut
        datetime date_fin
    }
```

Observez la transformation clé : l'association `loue` avec ses
deux cardinalités `(0,n)` est devenue une **entité de jonction**
`LOCATION` explicite. Les attributs de l'association
(`date_debut`, `date_fin`) sont devenus les attributs de cette
nouvelle entité.

**Conversion en UML** :

```mermaid
classDiagram
    class Utilisateur {
        -Long idUser
        -String nom
        -String email
    }
    class Velo {
        -Long idVelo
        -String modele
        -String etat
    }
    class Location {
        -LocalDateTime dateDebut
        -LocalDateTime dateFin
    }

    Utilisateur "1" -- "0..*" Location : effectue
    Velo "1" -- "0..*" Location : concerne
```

Notez deux différences importantes en UML :

- Les **clés étrangères ne sont pas dessinées** comme attributs.
  Elles sont implicites dans les associations.
- La classe `Location` n'a pas de PK explicite (`idUser` et
  `idVelo` deviennent sa clé composite à l'implémentation, mais ce
  n'est pas montré).

**Conversion en notation Chen** :

```plantuml
@startuml
skinparam linetype ortho

rectangle "UTILISATEUR" as u
rectangle "VELO" as v
card "LOUE" as l

usecase "id_user" as iu
usecase "nom" as n
usecase "email" as e
usecase "id_velo" as iv
usecase "modele" as m
usecase "etat" as et
usecase "date_debut" as dd
usecase "date_fin" as df

iu -- u
n -- u
e -- u
iv -- v
m -- v
et -- v
dd -- l
df -- l

u -- "M" l
l -- "N" v
@enduml
```

#### Exercice 1

Un collègue vous transmet le diagramme Crow's Foot suivant, mais
votre client final exige une livraison en MERISE pur. Convertissez
ce schéma en MCD MERISE, en faisant **bien attention à l'inversion
des cardinalités**.

```mermaid
erDiagram
    PROJET ||--|{ TACHE : contient
    UTILISATEUR }|--o{ TACHE : assigne_a
    PROJET ||--o| UTILISATEUR : est_pilote
```

Indiquez explicitement chaque cardinalité en notation MERISE
(min, max).

##### Correction exercice 1 {collapsible="true"}

Voici la conversion détaillée, association par association :

**Association 1 : `PROJET ||--|{ TACHE`**

- Côté PROJET : `||` signifie « un et un seul ». Convertit en
  MERISE côté TACHE : `(1,1)` (une tâche appartient à exactement
  un projet).
- Côté TACHE : `|{` signifie « un ou plusieurs ». Convertit en
  MERISE côté PROJET : `(1,n)` (un projet contient au moins une
  tâche).

**Association 2 : `UTILISATEUR }|--o{ TACHE`**

- Côté UTILISATEUR : `}|` signifie « un ou plusieurs » (la patte
  vers la gauche). Convertit en MERISE côté TACHE : `(1,n)` (une
  tâche est assignée à au moins un utilisateur).
- Côté TACHE : `o{` signifie « zéro ou plusieurs ». Convertit en
  MERISE côté UTILISATEUR : `(0,n)` (un utilisateur peut être
  assigné à zéro, une ou plusieurs tâches).

**Association 3 : `PROJET ||--o| UTILISATEUR`**

- Côté PROJET : `||` signifie « un et un seul ». Convertit en
  MERISE côté UTILISATEUR : `(1,1)` (un utilisateur pilote un seul
  projet — attention, cette règle est restrictive !).
- Côté UTILISATEUR : `o|` signifie « zéro ou un ». Convertit en
  MERISE côté PROJET : `(0,1)` (un projet peut avoir zéro ou un
  pilote).

Voici le MCD MERISE équivalent :

```mermaid
flowchart TD
    P[PROJET] ---|1,n| C{contient}
    C ---|1,1| T[TACHE]
    U[UTILISATEUR] ---|0,n| A{assigne_a}
    A ---|1,n| T
    P ---|0,1| EP{est_pilote}
    EP ---|1,1| U
```

**Erreur classique à éviter** : un débutant produirait par réflexe
`PROJET (1,1) -- contient -- (1,n) TACHE`, c'est-à-dire en
maintenant les cardinalités du même côté qu'en Crow's Foot. Cette
erreur produit un schéma syntaxiquement correct mais
sémantiquement faux : il dirait qu'une tâche peut contenir
plusieurs projets, et qu'un projet appartient à un seul projet
parent. Vérifiez toujours en relisant chaque cardinalité à voix
haute en français : « pour un X, combien de Y ? ».

### Les outils modernes de modélisation

Avez-vous remarqué que tous les diagrammes de ce module sont en
Mermaid ou PlantUML ? Ce n'est pas un hasard : ce sont les deux
formats *textuels* qui dominent la modélisation moderne. Pourquoi
textuel ? Parce que le code se versionne avec Git, se relit en
diff, se génère automatiquement, et s'intègre nativement à toutes
les documentations Markdown.

Voici un panorama des outils que vous utiliserez en pratique :


dbdiagram.io
: Outil web gratuit, syntaxe DBML très concise (proche du SQL).
  Génération automatique du DDL pour MySQL, PostgreSQL, SQL Server.
  Export PNG, PDF, SQL. Idéal pour partager un schéma avec un client
  sans installer quoi que ce soit.

Mermaid
: Langage de diagrammes textuels intégré nativement à GitHub,
  GitLab, Notion, Obsidian, Writerside, et la plupart des outils
  Markdown modernes. Supporte Crow's Foot (`erDiagram`) et UML
  (`classDiagram`). Idéal pour la documentation versionnée.

PlantUML
: Plus ancien et plus complet que Mermaid. Couvre tous les
  diagrammes UML, supporte le Chen historique, et permet une
  personnalisation graphique très poussée. Intégration native dans
  IntelliJ, VS Code, Confluence.

MySQL Workbench
: Outil gratuit officiel d'Oracle. Modélisation graphique en
  Crow's Foot, reverse engineering depuis une base existante,
  forward engineering vers DDL. Limite : centré sur MySQL.

pgModeler
: Équivalent de Workbench pour PostgreSQL. Gratuit (avec version
  payante pour features avancées). Très puissant pour les
  spécificités PostgreSQL (héritage, schémas, types personnalisés).

DBeaver
: Plus un client universel qu'un modeleur, mais excellent
  pour visualiser des bases existantes en Crow's Foot.

DrawSQL, Lucidchart
: Outils en ligne collaboratifs. Plus chers, mais excellents pour
  le travail en équipe en temps réel sur un même schéma.

Looping, JMerise, MoCoDo
: Outils français gratuits, spécialisés MERISE. Indispensables si
  votre client exige une livraison en formalisme MERISE strict.


#### Exemple pratique {id="exemple-pratique-2"}

Voici un exemple concret avec **DBML**, le langage textuel de
dbdiagram.io. C'est probablement le langage de modélisation le plus
proche du SQL que vous rencontrerez :

```sql
Table users {
  id int [pk, increment]
  email varchar(255) [unique, not null]
  nom varchar(100) [not null]
  date_inscription timestamp [default: `now()`]
}

Table articles {
  id int [pk, increment]
  titre varchar(200) [not null]
  contenu text
  id_auteur int [not null]
  date_publication timestamp
}

Table commentaires {
  id int [pk, increment]
  id_article int [not null]
  id_utilisateur int [not null]
  texte text [not null]
  date_ajout timestamp
}

Ref: articles.id_auteur > users.id
Ref: commentaires.id_article > articles.id
Ref: commentaires.id_utilisateur > users.id
```

Avantages décisifs de DBML :

- **Lecture immédiate** : un développeur SQL comprend ce code en 30
  secondes sans formation.
- **Versionnable** : le fichier se commit dans Git, les diffs sont
  lisibles ligne par ligne.
- **Génération automatique** : dbdiagram.io produit le diagramme
  Crow's Foot graphique, et exporte le DDL MySQL ou PostgreSQL
  prêt à exécuter.
- **Intégrable en CI/CD** : on peut générer la doc graphique à
  chaque commit.

Et voici le même schéma en Mermaid, pour comparaison directe :

```mermaid
erDiagram
    USERS ||--o{ ARTICLES : ecrit
    ARTICLES ||--o{ COMMENTAIRES : recoit
    USERS ||--o{ COMMENTAIRES : poste

    USERS {
        int id PK
        string email UK
        string nom
        timestamp date_inscription
    }
    ARTICLES {
        int id PK
        string titre
        text contenu
        int id_auteur FK
        timestamp date_publication
    }
    COMMENTAIRES {
        int id PK
        int id_article FK
        int id_utilisateur FK
        text texte
        timestamp date_ajout
    }
```

Comparaison des deux approches :

- **DBML** est plus proche du DDL, donc plus naturel pour qui pense
  « base de données ».
- **Mermaid** est plus proche du conceptuel, donc plus naturel pour
  qui pense « modèle métier ».
- **DBML** génère un DDL exécutable, Mermaid non.
- **Mermaid** s'intègre nativement à GitHub/GitLab sans outil
  externe, DBML nécessite dbdiagram.io ou un convertisseur.

<tip>
En production, beaucoup d'équipes utilisent **les deux** : Mermaid
dans la documentation du projet (versionnée avec le code), et
dbdiagram.io ou MySQL Workbench pour les sessions de modélisation
collaborative avec les parties prenantes non techniques.
</tip>

#### Exercice 2

Le code DBML suivant décrit la base d'une petite application de
gestion de favoris (bookmarks). Convertissez-le en notation Mermaid
`erDiagram`, et identifiez :

1. Quelles tables vous reconnaissez comme des **tables de jonction**
2. Quelle est la **clé primaire** de chaque table
3. Quelles **contraintes d'intégrité référentielle** sont déclarées

```sql
Table utilisateurs {
  id int [pk]
  pseudo varchar(50) [unique, not null]
  email varchar(255) [unique]
}

Table bookmarks {
  id int [pk]
  url varchar(500) [not null]
  titre varchar(200)
  id_utilisateur int [not null]
}

Table tags {
  id int [pk]
  libelle varchar(50) [unique, not null]
}

Table bookmark_tags {
  id_bookmark int
  id_tag int
  indexes {
    (id_bookmark, id_tag) [pk]
  }
}

Ref: bookmarks.id_utilisateur > utilisateurs.id
Ref: bookmark_tags.id_bookmark > bookmarks.id
Ref: bookmark_tags.id_tag > tags.id
```

##### Correction exercice 2 {collapsible="true"}

**Conversion en Mermaid `erDiagram`** :

```mermaid
erDiagram
    UTILISATEURS ||--o{ BOOKMARKS : possede
    BOOKMARKS ||--o{ BOOKMARK_TAGS : utilise
    TAGS ||--o{ BOOKMARK_TAGS : applique

    UTILISATEURS {
        int id PK
        string pseudo UK
        string email UK
    }
    BOOKMARKS {
        int id PK
        string url
        string titre
        int id_utilisateur FK
    }
    TAGS {
        int id PK
        string libelle UK
    }
    BOOKMARK_TAGS {
        int id_bookmark PK_FK
        int id_tag PK_FK
    }
```

**Analyse demandée** :

1. **Table de jonction** : `bookmark_tags` est clairement une table
   de jonction. Indices : elle ne contient que des clés étrangères
   pointant vers deux autres tables, et sa clé primaire est
   **composée** des deux. C'est la signature classique d'une
   association *plusieurs-à-plusieurs* matérialisée en relationnel.

2. **Clés primaires** :
   - `utilisateurs.id` : simple, entier
   - `bookmarks.id` : simple, entier
   - `tags.id` : simple, entier
   - `bookmark_tags` : **clé primaire composée** de
     `(id_bookmark, id_tag)`

3. **Contraintes d'intégrité référentielle** déclarées :
   - `bookmarks.id_utilisateur → utilisateurs.id` : un bookmark
     doit appartenir à un utilisateur existant
   - `bookmark_tags.id_bookmark → bookmarks.id` : un tag ne peut
     être appliqué qu'à un bookmark existant
   - `bookmark_tags.id_tag → tags.id` : seuls les tags définis
     dans la table `tags` peuvent être appliqués

**Observation pédagogique** : le diagramme Mermaid permet le
marqueur `UK` (Unique Key) pour signaler les contraintes
d'unicité non-PK comme `email`. C'est un raffinement appréciable
qui n'apparaît pas dans tous les outils.

## Exercice final

Vous travaillez pour une startup qui développe une plateforme de
covoiturage. La PM (product manager) vous transmet le schéma en
MERISE produit lors d'un atelier conception, mais l'équipe
développement est habituée à Crow's Foot et utilise dbdiagram.io
pour la documentation technique. Votre mission :

1. Convertir le MCD MERISE ci-dessous en Crow's Foot (format
   Mermaid)
2. Produire le code DBML équivalent
3. Identifier au moins une décision de modélisation qui mérite
   d'être discutée avec le métier
4. Justifier le choix de l'outil que vous recommanderiez pour la
   suite des évolutions de ce schéma

MCD de départ (MERISE) :

```mermaid
flowchart TD
    U[UTILISATEUR<br/>id_user<br/>nom<br/>telephone]
    V[VEHICULE<br/>id_vehicule<br/>marque<br/>modele<br/>places]
    T[TRAJET<br/>id_trajet<br/>villes<br/>date_heure<br/>prix]
    R[RESERVATION<br/>id_reservation<br/>statut]
    P{possede}
    PROP{propose}
    EFF{effectue}
    SUR{sur}

    U ---|0,n| P
    P ---|1,1| V
    U ---|0,n| PROP
    PROP ---|1,1| T
    V ---|1,1| SUR
    SUR ---|0,n| T
    U ---|0,n| EFF
    EFF ---|1,1| R
    R ---|1,1| SUR
    SUR ---|0,n| T
```

### Correction exercice final {collapsible="true"}

**1. Conversion en Crow's Foot Mermaid** :

```mermaid
erDiagram
    UTILISATEUR ||--o{ VEHICULE : possede
    UTILISATEUR ||--o{ TRAJET : propose
    VEHICULE ||--o{ TRAJET : assure
    UTILISATEUR ||--o{ RESERVATION : effectue
    TRAJET ||--o{ RESERVATION : concerne

    UTILISATEUR {
        int id_user PK
        string nom
        string telephone
    }
    VEHICULE {
        int id_vehicule PK
        string marque
        string modele
        int places
        int id_proprietaire FK
    }
    TRAJET {
        int id_trajet PK
        string ville_depart
        string ville_arrivee
        datetime date_heure
        decimal prix
        int id_conducteur FK
        int id_vehicule FK
    }
    RESERVATION {
        int id_reservation PK
        string statut
        int id_passager FK
        int id_trajet FK
    }
```

Conversion des cardinalités, association par association :

- `UTILISATEUR (0,n) -- possede -- (1,1) VEHICULE` devient
  `UTILISATEUR ||--o{ VEHICULE`. Le `(0,n)` côté UTILISATEUR
  bascule en `o{` du côté VEHICULE, et le `(1,1)` bascule en `||`
  du côté UTILISATEUR.
- Même logique pour `propose`, `effectue`, etc.

**2. Code DBML équivalent** :

```sql
Table utilisateurs {
  id_user int [pk, increment]
  nom varchar(100) [not null]
  telephone varchar(20)
}

Table vehicules {
  id_vehicule int [pk, increment]
  marque varchar(50)
  modele varchar(50)
  places int [not null]
  id_proprietaire int [not null]
}

Table trajets {
  id_trajet int [pk, increment]
  ville_depart varchar(100) [not null]
  ville_arrivee varchar(100) [not null]
  date_heure datetime [not null]
  prix decimal(8,2)
  id_conducteur int [not null]
  id_vehicule int [not null]
}

Table reservations {
  id_reservation int [pk, increment]
  statut varchar(20) [not null]
  id_passager int [not null]
  id_trajet int [not null]
}

Ref: vehicules.id_proprietaire > utilisateurs.id_user
Ref: trajets.id_conducteur > utilisateurs.id_user
Ref: trajets.id_vehicule > vehicules.id_vehicule
Ref: reservations.id_passager > utilisateurs.id_user
Ref: reservations.id_trajet > trajets.id_trajet
```

**3. Points à discuter avec le métier** :

Plusieurs interrogations légitimes émergent du modèle :

- **Un utilisateur peut-il être à la fois conducteur et passager ?**
  Le modèle l'autorise (deux associations distinctes vers
  UTILISATEUR), mais ce n'est pas explicité. À confirmer.

- **La cardinalité `(1,1)` côté VEHICULE pour un trajet signifie
  qu'un trajet utilise un seul véhicule.** Dans certains modèles
  de covoiturage longue distance, on peut prévoir un changement de
  véhicule en cours de route. À valider.

- **Aucune information sur la date d'inscription, le statut ou la
  vérification du permis pour l'utilisateur conducteur.** Pour une
  plateforme réelle, ces données sont juridiquement critiques.

- **Le statut de la réservation est une chaîne libre.** Mieux
  vaudrait une énumération (`en_attente`, `confirme`, `annule`,
  `effectue`) implémentée par une contrainte CHECK ou une table
  de référence.

- **Pas de prix par passager ni de gestion du nombre de places
  réservées par réservation.** Si un passager peut réserver pour
  deux personnes, le modèle est incomplet.

**4. Choix d'outil recommandé** :

Pour cette équipe startup, je recommanderais **dbdiagram.io** en
priorité, pour les raisons suivantes :

- **Aucune installation requise** : la PM, les devs et les autres
  parties prenantes ouvrent un lien et collaborent immédiatement.
- **DBML est trivial à apprendre** pour des développeurs habitués
  au SQL : pas de courbe d'apprentissage.
- **Génération automatique du DDL** : on passe directement du
  schéma à un script de création de base, avec MySQL ou PostgreSQL
  au choix.
- **Versioning Git facile** : le fichier `.dbml` se commit comme du
  code source.

En complément, je recommanderais d'**intégrer Mermaid dans la
documentation README du projet**, pour que le diagramme soit
visible directement dans GitHub/GitLab sans cliquer ailleurs. Les
deux outils sont compatibles et se complètent parfaitement : DBML
pour la modélisation source, Mermaid pour l'affichage intégré.

## Conclusion de la partie

Vous savez désormais convertir mécaniquement un schéma entre les
quatre principales notations de modélisation des données. Vous
connaissez les outils modernes qui automatisent ces conversions et
qui s'intègrent dans un workflow de développement professionnel
(Git, CI/CD, documentation versionnée).

La compétence clé que vous avez acquise n'est pas la maîtrise d'un
outil particulier — ils évoluent et seront remplacés — mais la
compréhension des concepts sous-jacents communs à toutes les
notations. Entité, association, cardinalité, identifiant : ce
vocabulaire vous permettra d'aborder n'importe quel outil de
modélisation existant ou à venir avec sérénité.

Le module se termine maintenant par un TP de synthèse qui met en
œuvre toutes les notations sur un cas réaliste, puis par une
auto-évaluation pour vérifier votre maîtrise.

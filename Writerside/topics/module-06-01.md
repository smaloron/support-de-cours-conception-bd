# Le modèle relationnel

## Introduction

Avez-vous déjà rangé une collection de cartes à collectionner ?
Chaque carte tient sur un format identique, présente les mêmes
rubriques (nom, type, valeur, illustration) et l'ensemble forme un
classeur ordonné. Si quelqu'un vous demande une carte précise, vous
la retrouvez en quelques secondes parce que la structure est
parfaitement régulière. Le modèle relationnel applique la même idée
aux données : tout se range dans des tables au format strict, et
chaque table devient un classeur consultable de manière prévisible.

Cette partie pose les bases formelles du modèle relationnel et
introduit le vocabulaire que vous utiliserez désormais dans tous vos
projets de bases de données. Sans ce socle, impossible de discuter
sereinement avec un DBA ou de lire un schéma legacy.

### Les fondements du modèle relationnel

En 1970, Edgar Frank Codd, chercheur chez IBM, publie un article qui
va bouleverser l'industrie : *A Relational Model of Data for Large
Shared Data Banks*. À l'époque, les bases de données ressemblent à
des labyrinthes de pointeurs où il faut connaître le chemin exact
pour atteindre une donnée. Codd propose une rupture : et si on
représentait tout sous forme de **tables** mathématiquement définies,
manipulables par des opérations ensemblistes simples ? L'idée est
révolutionnaire. Dix ans plus tard, le SQL devient le langage
standard de cette approche, et le modèle relationnel domine encore
aujourd'hui le paysage des SGBD.

Le modèle relationnel repose sur trois piliers. Le premier est
**structurel** : les données sont organisées en relations, qui sont
des ensembles de tuples partageant les mêmes attributs. Le deuxième
est **manipulatoire** : on n'accède pas à la donnée par un chemin,
on la décrit par une expression algébrique (ce que SQL traduit en
SELECT). Le troisième est l'**intégrité** : des règles strictes
garantissent qu'aucune donnée incohérente ne peut s'introduire dans
la base.

Concrètement, une **relation** est ce que vous appelez familièrement
une *table*. Mais attention au piège : en théorie, une relation est
un ensemble (donc sans doublons et sans ordre), alors qu'une table
SQL accepte parfois des doublons et possède un ordre d'insertion.
Cette nuance compte le jour où vos requêtes renvoient des résultats
inattendus.

```text
RELATION : EMPLOYE
+----+------------+-----------+--------+
| id | nom        | prenom    | salaire|
+----+------------+-----------+--------+
| 1  | Martin     | Sophie    | 3200   |
| 2  | Dubois     | Karim     | 2800   |
| 3  | Lefevre    | Anais     | 3500   |
+----+------------+-----------+--------+
```

```mermaid
classDiagram
    class EMPLOYE {
        +id : INT
        +nom : VARCHAR
        +prenom : VARCHAR
        +salaire : DECIMAL
    }
    note for EMPLOYE "Relation = ensemble\nde tuples partageant\nle même schéma"
```

Le vocabulaire à retenir tient en quelques mots. Un **attribut** est
une colonne (par exemple `salaire`). Son **domaine** est l'ensemble
des valeurs autorisées (par exemple les décimaux positifs). Un
**tuple** est une ligne (un employé particulier). Le **schéma**
d'une relation est la liste de ses attributs avec leurs types, alors
que l'**instance** est l'ensemble des tuples présents à un instant
donné. Le schéma est stable ; l'instance évolue à chaque INSERT.

Enfin, dans une relation, certains attributs jouent un rôle
particulier : ce sont les **clés**. Une clé candidate est un sous-
ensemble minimal d'attributs qui identifie de manière unique chaque
tuple. Parmi les clés candidates, on en élit une comme **clé
primaire**. Les autres restent des clés secondaires, qu'on
matérialise souvent par des contraintes UNIQUE.

#### Exemple pratique {id="exemple-pratique-relation"}

Soit la relation `LIVRE` d'une bibliothèque. On constate qu'un livre
peut être identifié de deux manières : par son ISBN (norme
internationale) ou par un identifiant interne `id_livre`. Les deux
sont des clés candidates. On choisit `id_livre` comme clé primaire
(simple, court, non métier) et `isbn` reste clé candidate
secondaire avec une contrainte d'unicité.

```sql
-- MySQL et PostgreSQL
-- Notation textuelle conventionnelle :
-- LIVRE (#id_livre, isbn, titre, annee_publication, nb_pages)

-- Le # marque la clé primaire
-- Le % marquera plus tard les clés étrangères
```

```mermaid
classDiagram
    class LIVRE {
        +id_livre PK
        +isbn UNIQUE
        +titre
        +annee_publication
        +nb_pages
    }
```

#### Exercice 1

Vous travaillez sur une base RH. On vous donne la table suivante en
extension :

| matricule | email                | nom    | service     |
|-----------|----------------------|--------|-------------|
| E001      | s.martin@corp.fr     | Martin | Comptabilité|
| E002      | k.dubois@corp.fr     | Dubois | Informatique|
| E003      | a.lefevre@corp.fr    | Lefevre| Comptabilité|

Identifiez toutes les clés candidates possibles. Proposez une clé
primaire en justifiant votre choix. Écrivez la relation en notation
textuelle conventionnelle.

##### Correction exercice 1 {collapsible="true"}

Pour identifier les clés candidates, on cherche les attributs (ou
combinaisons) dont les valeurs sont uniques sur l'instance et qui
le resteront sur toute instance future.

Analyse attribut par attribut :

- `matricule` : unique par construction (un matricule par
  collaborateur), c'est une clé candidate
- `email` : unique également si la politique RH l'impose, c'est
  une clé candidate
- `nom` : non unique (deux collaborateurs peuvent partager un nom),
  écarté
- `service` : non unique, écarté

On a donc **deux clés candidates** : `matricule` et `email`.

Choix de la clé primaire : on privilégie `matricule` car :

- Il est court et de longueur fixe (économie de stockage et
  d'index)
- Il ne change jamais sur la durée de vie d'un collaborateur,
  alors qu'un email peut être modifié
- Il n'expose pas de donnée personnelle dans les jointures

L'email reste clé candidate secondaire, matérialisée par un UNIQUE.

Notation textuelle :

```text
EMPLOYE (#matricule, email, nom, service)
        UNIQUE (email)
```

### Notation textuelle d'un schéma relationnel

Un MLD se documente d'abord en texte, avant tout diagramme. La
notation textuelle est universelle, indépendante des outils, et
copiable dans n'importe quel document. Elle se lit en trois temps :
le nom de la table en majuscules, la liste des attributs entre
parenthèses, et la signalisation des clés.

La convention la plus répandue est la suivante : le caractère `#`
précède la clé primaire, le caractère `%` (ou parfois `*` ou un
soulignement pointillé) précède une clé étrangère. Une clé primaire
composée se note simplement en plaçant `#` devant chaque attribut
participant.

```text
-- Une table simple
CLIENT (#id_client, nom, prenom, email, telephone)

-- Une table avec clé étrangère
COMMANDE (#id_commande, date_commande, %id_client)

-- Une table avec clé primaire composée
LIGNE_COMMANDE (#%id_commande, #%id_produit, quantite, prix_unitaire)
```

Notez dans le dernier exemple que les attributs marqués `#%` sont à
la fois clé primaire (composée) et clés étrangères. C'est un cas
classique pour les tables de jonction et les entités faibles.

```mermaid
erDiagram
    CLIENT ||--o{ COMMANDE : passe
    COMMANDE ||--|{ LIGNE_COMMANDE : contient
    PRODUIT ||--o{ LIGNE_COMMANDE : reference
    CLIENT {
        int id_client PK
        string nom
        string prenom
        string email
    }
    COMMANDE {
        int id_commande PK
        date date_commande
        int id_client FK
    }
    LIGNE_COMMANDE {
        int id_commande PK_FK
        int id_produit PK_FK
        int quantite
        decimal prix_unitaire
    }
    PRODUIT {
        int id_produit PK
        string libelle
        decimal prix
    }
```

> **Note** : certains formateurs et ouvrages utilisent des
> conventions légèrement différentes (clé primaire soulignée, clé
> étrangère en italique, etc.). L'essentiel est d'adopter une
> convention claire dans votre projet et de la documenter.

#### Exercice 2

Reprenez l'énoncé suivant : « Une formation est dispensée par un
ou plusieurs formateurs. Un formateur peut animer plusieurs
formations. Chaque participation d'un formateur à une formation est
caractérisée par une date de début, une date de fin et un nombre
d'heures effectuées. »

Produisez le schéma relationnel correspondant en notation textuelle,
en respectant les conventions vues.

##### Correction exercice 2 {collapsible="true"}

L'analyse révèle une association de type *plusieurs-à-plusieurs*
entre formations et formateurs, qui porte des propriétés (date de
début, date de fin, heures effectuées). En modèle relationnel, ce
cas se traduit par une **table de jonction**.

Trois tables sont nécessaires :

- `FORMATION` : pour stocker les formations
- `FORMATEUR` : pour stocker les formateurs
- `ANIMATION` : table de jonction porteuse des propriétés

Notation textuelle :

```text
FORMATION  (#id_formation, intitule, niveau)
FORMATEUR  (#id_formateur, nom, prenom, specialite)
ANIMATION  (#%id_formation, #%id_formateur,
            date_debut, date_fin, nb_heures)
```

La table `ANIMATION` a une clé primaire composée des deux clés
étrangères, ce qui garantit qu'un même formateur ne peut pas
animer la même formation deux fois dans la base (sauf si on
ajoute la date à la clé). Si on veut autoriser plusieurs sessions,
on ajouterait `date_debut` à la clé primaire :

```text
ANIMATION  (#%id_formation, #%id_formateur, #date_debut,
            date_fin, nb_heures)
```

C'est un choix de modélisation à valider avec le métier.

### Représentations graphiques

La notation textuelle est rigoureuse, mais une représentation
graphique facilite la lecture pour les non-spécialistes. Plusieurs
formalismes coexistent.

Le diagramme relationnel classique présente chaque table sous forme
d'un rectangle où les attributs sont listés, la clé primaire
soulignée ou marquée d'une icône de clé, et les clés étrangères
reliées par une flèche à la table cible. C'est le format produit par
MySQL Workbench ou pgModeler.

Le diagramme **Entity-Relationship en notation Crow's Foot** (pattes
de corbeau) ajoute des symboles aux extrémités des liens pour
exprimer la cardinalité. Vous le rencontrerez dans la quasi-totalité
des outils modernes. Il sera étudié en détail dans le module suivant.

Plus récemment, **Mermaid** s'est imposé comme une solution
textuelle qui produit un diagramme graphique, parfait pour intégrer
un schéma dans une documentation Markdown versionnée avec le code.

```mermaid
erDiagram
    FORMATEUR ||--o{ ANIMATION : anime
    FORMATION ||--o{ ANIMATION : est_animee_par
    FORMATEUR {
        int id_formateur PK
        string nom
        string prenom
        string specialite
    }
    FORMATION {
        int id_formation PK
        string intitule
        string niveau
    }
    ANIMATION {
        int id_formation PK_FK
        int id_formateur PK_FK
        date date_debut
        date date_fin
        int nb_heures
    }
```

## Exercice final

Vous êtes développeur dans une startup qui lance une plateforme de
location de vélos en libre-service entre particuliers. Voici les
règles métier collectées auprès du Product Owner :

- Un utilisateur peut être à la fois loueur (propriétaire de vélos)
  et locataire
- Chaque vélo appartient à un utilisateur, possède un modèle, un
  état (neuf, bon, usé) et un tarif horaire
- Une location concerne un vélo, un locataire, une date de début
  et une date de fin
- Chaque vélo se trouve dans une station (parmi 50 stations en
  ville), et peut être restitué dans une autre station
- Une station possède un nom, une adresse et une capacité maximale

Produisez le schéma relationnel complet en notation textuelle.
Indiquez toutes les clés primaires, clés étrangères et contraintes
d'unicité. Représentez ensuite le schéma sous forme d'un diagramme
Mermaid.

### Correction exercice final {collapsible="true"}

Analyse des entités identifiées :

- `UTILISATEUR` : un seul type qui peut jouer les deux rôles
- `STATION` : indépendante des autres entités
- `VELO` : lié à un utilisateur (propriétaire) et à une station de
  rattachement
- `LOCATION` : entité qui matérialise l'action de louer, avec
  station de départ et station d'arrivée

La location concerne un vélo et un locataire avec des informations
porteuses (dates, stations), donc on en fait une vraie table avec
clé primaire propre, plutôt qu'une simple jonction.

```text
UTILISATEUR (#id_utilisateur, email, nom, prenom, telephone)
            UNIQUE (email)

STATION     (#id_station, nom, adresse, capacite_max)

VELO        (#id_velo, modele, etat, tarif_horaire,
             %id_proprietaire, %id_station_rattachement)

LOCATION    (#id_location, date_debut, date_fin,
             %id_velo, %id_locataire,
             %id_station_depart, %id_station_arrivee)
```

Points d'attention :

- `id_proprietaire` et `id_locataire` pointent tous deux vers la
  table `UTILISATEUR` : un même utilisateur peut donc être les
  deux. L'unicité du couple n'est pas imposée.
- `id_station_rattachement`, `id_station_depart` et
  `id_station_arrivee` pointent tous vers `STATION`. C'est
  parfaitement légal en relationnel : une table peut être référencée
  plusieurs fois depuis une même table.
- L'email est marqué UNIQUE pour permettre l'authentification.

Diagramme Mermaid correspondant :

```mermaid
erDiagram
    UTILISATEUR ||--o{ VELO : possede
    UTILISATEUR ||--o{ LOCATION : loue
    STATION ||--o{ VELO : rattache
    STATION ||--o{ LOCATION : depart
    STATION ||--o{ LOCATION : arrivee
    VELO ||--o{ LOCATION : concerne
    UTILISATEUR {
        int id_utilisateur PK
        string email UK
        string nom
        string prenom
        string telephone
    }
    STATION {
        int id_station PK
        string nom
        string adresse
        int capacite_max
    }
    VELO {
        int id_velo PK
        string modele
        string etat
        decimal tarif_horaire
        int id_proprietaire FK
        int id_station_rattachement FK
    }
    LOCATION {
        int id_location PK
        datetime date_debut
        datetime date_fin
        int id_velo FK
        int id_locataire FK
        int id_station_depart FK
        int id_station_arrivee FK
    }
```

## Conclusion de la partie

Le modèle relationnel n'est pas qu'une commodité d'implémentation,
c'est un cadre théorique rigoureux qui apporte trois garanties :
une structure régulière (les relations), un langage de manipulation
ensembliste (l'algèbre relationnelle, traduite en SQL) et un
ensemble de règles d'intégrité (que nous verrons dans la partie
suivante).

Vous savez désormais nommer correctement les éléments d'un schéma,
distinguer une relation d'une table, identifier les clés candidates
et écrire un MLD en notation textuelle conventionnelle. C'est le
socle qui rend possible tout ce qui suit : les contraintes
d'intégrité, la normalisation, et la génération du DDL physique.

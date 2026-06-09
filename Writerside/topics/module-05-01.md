# Cadre général et conversion des entités

## Introduction

Avant de plonger dans les règles de conversion, prenons un instant pour poser le décor. Cette première partie est essentielle car elle pose le vocabulaire et les conventions que nous utiliserons tout au long du module. Sans elle, les règles suivantes ressembleraient à une suite de recettes obscures.

Pensez à un traducteur littéraire qui passe d'une langue à une autre. Avant même de toucher au texte, il doit maîtriser la grammaire des deux langues, comprendre leurs idiomes respectifs, et choisir des conventions de transcription cohérentes. La conversion d'un MCD vers un MLD demande exactement ce travail préparatoire : connaître le modèle relationnel, sa notation, et bien sûr la règle la plus fondamentale, celle qui transforme une entité en table.

Nous verrons donc trois choses dans cette partie : d'abord le vocabulaire du modèle relationnel pour parler la même langue que votre SGBD, ensuite la notation textuelle conventionnelle qui sert de standard dans la profession, et enfin la première règle de conversion, celle qui s'applique aux entités. C'est la base sur laquelle reposeront toutes les autres règles.

### Le vocabulaire du modèle relationnel

Avez-vous déjà essayé de communiquer dans une langue étrangère en utilisant des faux-amis sans vous en rendre compte ? Vous le savez, le résultat est rarement heureux. Avec les bases de données, c'est la même chose : utiliser le bon mot au bon moment évite les malentendus et témoigne de votre professionnalisme.

Le modèle relationnel, formalisé par Edgar F. Codd en 1970 dans un article fondateur, repose sur des concepts mathématiques solides empruntés à la théorie des ensembles et à la logique du premier ordre. Chaque concept porte un nom précis qu'il faut connaître. Beaucoup de débutants confondent par exemple "table" et "relation", ou utilisent "champ" et "attribut" comme synonymes parfaits. Ces approximations passent à l'oral entre collègues, mais elles trahissent un manque de rigueur dans un contexte technique formel.

Voici les termes incontournables que vous devez maîtriser :

<deflist>
<def title="Relation">
Tableau à deux dimensions représentant une collection d'objets de même nature. C'est ce que vous appellerez le plus souvent une <b>table</b> dans le langage courant. Le mot "relation" vient ici de la théorie des ensembles, et non de l'idée de lien entre tables.
</def>
<def title="Tuple">
Ligne d'une relation. Chaque tuple représente une occurrence concrète : un livre précis, un client précis, une commande précise. Dans SQL on parle plus souvent de "ligne" ou d'"enregistrement", mais le terme tuple reste le mot formellement correct.
</def>
<def title="Attribut">
Colonne d'une relation. Chaque attribut porte un nom et un type. Le synonyme courant "champ" est acceptable à l'oral mais "attribut" est préférable dans un contexte de conception.
</def>
<def title="Domaine">
Ensemble des valeurs possibles pour un attribut. Par exemple, le domaine d'un attribut age pourrait être l'ensemble des entiers de 0 à 150. En pratique, le domaine est défini par le type et les contraintes appliquées.
</def>
<def title="Schéma de relation">
Description structurelle d'une relation : son nom et la liste de ses attributs avec leurs types. C'est en quelque sorte la "définition" de la table, indépendante des données qu'elle contiendra.
</def>
<def title="Clé primaire">
Attribut ou groupe d'attributs qui identifie de manière unique chaque tuple d'une relation. Une relation possède exactement une clé primaire, notée PK (Primary Key). Elle ne peut pas être nulle.
</def>
<def title="Clé étrangère">
Attribut qui référence la clé primaire d'une autre relation, ou parfois de la même relation dans le cas d'une auto-référence. Elle matérialise un lien entre deux tables et garantit la cohérence référentielle. Notée FK (Foreign Key).
</def>
</deflist>

Ces sept termes constituent votre boîte à outils minimale. Quand vous écrirez votre documentation technique, quand vous échangerez avec un administrateur de base de données ou quand vous lirez un article spécialisé, ce vocabulaire reviendra constamment.

#### Exemple pratique {id="exemple-pratique-vocabulaire"}

Prenons une table simple représentant des livres dans une bibliothèque :

```sql
-- MySQL et PostgreSQL
CREATE TABLE book (
    isbn VARCHAR(13) PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    publication_year INT,
    page_count INT
);
```

Décortiquons cet exemple avec notre vocabulaire :

- La **relation** s'appelle book
- Son **schéma** est composé de quatre **attributs** : isbn, title, publication_year, page_count
- Chaque attribut a un **domaine** défini par son type : VARCHAR(13) pour isbn, INT pour les nombres
- La **clé primaire** est l'attribut isbn
- Chaque ligne insérée dans cette table sera un **tuple**

Si vous insérez la ligne `('9782070612758', 'Le Petit Prince', 1943, 96)`, vous créez un tuple précis. L'ensemble de tous les tuples constitue l'instance courante de la relation, ce qui se distingue de son schéma qui ne change pas avec les données.

### La notation textuelle du MLD

Comment représenter un MLD sur le papier, dans une documentation, dans un email à un collègue ? Bien sûr, vous pourriez dessiner un diagramme à chaque fois, mais ce serait laborieux. La profession a adopté une notation textuelle compacte, lisible et standardisée. C'est elle que nous allons utiliser systématiquement dans ce module.

La notation conventionnelle suit cette structure :

```text
NOM_TABLE (#cle_primaire, attribut1, attribut2, %cle_etrangere)
```

Décomposons les conventions :

- Le nom de la table est en majuscules (convention courante mais pas obligatoire)
- Les attributs sont listés entre parenthèses, séparés par des virgules
- Le symbole **#** précède la clé primaire (ou les attributs qui la composent si elle est multiple)
- Le symbole **%** précède une clé étrangère
- Quand un attribut est à la fois clé primaire et clé étrangère, on utilise les deux symboles : **#%**
- On peut indiquer la table référencée par une clé étrangère avec une flèche : `%client_id => CLIENT`

Voici un exemple complet qui rassemble plusieurs cas :

```text
CLIENT (#client_id, last_name, first_name, email)
ORDER (#order_id, order_date, %client_id => CLIENT)
PRODUCT (#product_id, name, unit_price)
ORDER_LINE (#%order_id => ORDER, #%product_id => PRODUCT, quantity)
```

Que lit-on ici ? Quatre tables. CLIENT a une clé primaire simple. ORDER a une clé primaire simple et une clé étrangère vers CLIENT. PRODUCT a une clé primaire simple. ORDER_LINE a une clé primaire composée de deux attributs, et chacun de ces attributs est aussi une clé étrangère.

Cette notation est lisible en quelques secondes par n'importe quel professionnel formé. Elle s'intègre parfaitement dans un fichier Markdown, un document Word, un commentaire de code, ou un email. Adoptez-la dès maintenant.

<note>
Différentes équipes utilisent des conventions légèrement différentes. Certains utilisent des soulignements pour les clés primaires (par exemple en soulignant le texte dans Word), d'autres préfèrent le symbole "*" pour les clés étrangères. L'important est d'être cohérent dans un même projet et d'expliciter votre convention en début de document.
</note>

#### Exercice 1

Vous trouverez ci-dessous une représentation d'un MLD très simple sous forme de diagramme. Votre mission est de le retranscrire en notation textuelle conventionnelle, avec les symboles `#` et `%` aux bons endroits.

```mermaid
erDiagram
    AUTHOR {
        int author_id PK
        string last_name
        string first_name
    }
    BOOK {
        string isbn PK
        string title
        int author_id FK
    }
    AUTHOR ||--o{ BOOK : "écrit"
```

##### Correction exercice 1 {collapsible="true"}

Voici la notation textuelle attendue :

```text
AUTHOR (#author_id, last_name, first_name)
BOOK (#isbn, title, %author_id => AUTHOR)
```

Points d'attention pour la correction :

1. La table AUTHOR est listée avant BOOK car elle est référencée par BOOK. Il est de bonne pratique de présenter les tables dans un ordre qui suit les dépendances : les tables référencées avant celles qui les référencent.

2. Le symbole `#` est bien présent devant author_id (PK de AUTHOR) et devant isbn (PK de BOOK).

3. Le symbole `%` apparaît devant author_id dans BOOK car il s'agit d'une clé étrangère pointant vers AUTHOR. La flèche `=> AUTHOR` indique explicitement la table référencée, ce qui améliore la lisibilité.

4. Notez que author_id dans BOOK n'est PAS marqué d'un `#` car ce n'est pas la clé primaire de BOOK. La clé primaire de BOOK reste isbn.

### Règle 1 : la conversion des entités

Voilà, vous avez le vocabulaire et la notation. Vous êtes prêt à appliquer votre première règle. Imaginez que vous êtes un cuisinier qui découvre une nouvelle recette : avant d'attaquer les préparations complexes, il faut maîtriser les gestes de base. La conversion des entités, c'est exactement cela : le geste fondateur sur lequel reposera tout le reste.

La règle 1 est merveilleusement simple à énoncer, et c'est d'ailleurs ce qui en fait sa beauté pédagogique.

<tip>
<b>Règle 1 - Conversion des entités</b><br/>
Chaque entité du MCD devient une table dans le MLD. L'identifiant de l'entité devient la clé primaire de la table. Chaque propriété de l'entité devient un attribut de la table.
</tip>

Trois affirmations, trois actions à mener. Reprenons-les en détail.

**Affirmation 1 : une entité devient une table.** Si votre MCD contient cinq entités, vous aurez au minimum cinq tables dans votre MLD. Le nom de la table reprend généralement celui de l'entité. La convention de nommage peut varier (singulier ou pluriel, majuscules ou minuscules) mais la cohérence à l'intérieur d'un même projet est essentielle.

**Affirmation 2 : l'identifiant devient la clé primaire.** L'attribut qui identifie chaque occurrence de l'entité dans le MCD devient l'attribut clé primaire dans la table. Si l'entité avait un identifiant composite (rare au niveau conceptuel pur, plus fréquent dans MERISE 2), la clé primaire sera composite.

**Affirmation 3 : les propriétés deviennent des attributs.** Toutes les propriétés non-identifiantes de l'entité se retrouvent comme attributs ordinaires de la table. Leur type sera précisé lors du passage au MPD, mais déjà au niveau MLD, on indique souvent leur nature pour préparer le terrain.

Visualisons cela avec un schéma qui montre la transformation :

```mermaid
classDiagram
    direction LR
    class CLIENT_MCD {
        client_id
        last_name
        first_name
        email
    }
    class CLIENT_MLD {
        #client_id
        last_name
        first_name
        email
    }
    CLIENT_MCD --> CLIENT_MLD : Règle 1
```

À gauche l'entité CLIENT du MCD, à droite la table CLIENT du MLD. Les attributs sont les mêmes, l'identifiant est devenu clé primaire, le tour est joué.

#### Exemple pratique {id="exemple-pratique-conversion-entite"}

Imaginons que notre MCD contient les trois entités suivantes (notation textuelle simplifiée) :

```text
LECTEUR : id_lecteur, nom, prenom, email, date_inscription
LIVRE : isbn, titre, annee_edition, nb_pages
EDITEUR : id_editeur, nom, ville
```

L'application stricte de la règle 1 produit le MLD suivant :

```text
LECTEUR (#id_lecteur, nom, prenom, email, date_inscription)
LIVRE (#isbn, titre, annee_edition, nb_pages)
EDITEUR (#id_editeur, nom, ville)
```

C'est tout. Tant qu'il n'y a pas d'associations à convertir, ce travail est pratiquement automatique. Notez qu'à ce stade, les trois tables sont totalement indépendantes les unes des autres. Aucun lien ne les relie. Les liens viendront avec les règles suivantes.

<warning>
Attention à ne pas inventer des attributs qui n'étaient pas dans le MCD. La règle 1 est une transcription fidèle, pas une opportunité pour ajouter des champs "au cas où". Si vous pensez qu'un attribut manque, retournez d'abord modifier le MCD : le MCD reste la référence sémantique de votre conception.
</warning>

#### Exercice 2

Soit le MCD suivant, contenant quatre entités sans aucune association (pour cet exercice, ignorez la question des liens entre elles, on se concentre sur la règle 1).

```text
PRODUIT : ref_produit, libelle, prix_unitaire, stock
FOURNISSEUR : siret, raison_sociale, telephone
CATEGORIE : code_categorie, nom_categorie
EMPLOYE : matricule, nom, prenom, date_embauche, salaire
```

Convertissez ces quatre entités en MLD en utilisant la notation textuelle conventionnelle.

##### Correction exercice 2 {collapsible="true"}

L'application directe de la règle 1 donne :

```text
PRODUIT (#ref_produit, libelle, prix_unitaire, stock)
FOURNISSEUR (#siret, raison_sociale, telephone)
CATEGORIE (#code_categorie, nom_categorie)
EMPLOYE (#matricule, nom, prenom, date_embauche, salaire)
```

Quelques observations importantes :

1. Chaque identifiant du MCD est devenu clé primaire, marqué du symbole `#`.

2. Aucun attribut n'a été ajouté ou supprimé. La règle 1 est une transcription pure et simple.

3. Le siret pour FOURNISSEUR et le matricule pour EMPLOYE sont des identifiants naturels (issus du métier ou de la réalité administrative). Ils peuvent tout à fait servir de clé primaire. Toutefois, en pratique professionnelle, vous verrez souvent un débat sur la pertinence d'utiliser un identifiant naturel ou un identifiant technique (auto-incrémenté). Nous reviendrons sur ce point dans le module sur le MPD.

4. Les types ne sont pas indiqués ici car nous sommes au niveau MLD pur. Le passage au MPD précisera les types (VARCHAR, INT, DATE, etc.).

## Exercice final

Vous êtes embauché comme développeur junior dans une petite société qui gère un site de réservation de cours de musique en ligne. Votre tuteur vous remet un MCD incomplet sous forme textuelle et vous demande de :

1. Identifier les entités et leurs propriétés
2. Produire un dictionnaire de données implicite (au moins citer les attributs reconnus)
3. Appliquer la règle 1 pour générer la première version du MLD
4. Identifier ce qui manque encore et que les règles suivantes permettront de traiter

Voici le MCD incomplet (les associations sont volontairement omises ici, elles seront vues plus tard) :

```text
Entité PROFESSEUR : id_prof, nom, prenom, specialite, tarif_horaire
Entité ELEVE : id_eleve, nom, prenom, age, niveau, email
Entité COURS : id_cours, intitule, duree_min, description
Entité SALLE : numero_salle, capacite, equipement
Entité INSTRUMENT : code_instrument, nom_instrument, famille
```

Produisez le MLD résultant, puis listez ce qui manque pour avoir une base utilisable.

### Correction exercice final {collapsible="true"}

Voici la conversion attendue par application stricte de la règle 1 :

```text
PROFESSEUR (#id_prof, nom, prenom, specialite, tarif_horaire)
ELEVE (#id_eleve, nom, prenom, age, niveau, email)
COURS (#id_cours, intitule, duree_min, description)
SALLE (#numero_salle, capacite, equipement)
INSTRUMENT (#code_instrument, nom_instrument, famille)
```

Voici une représentation graphique du MLD obtenu à ce stade :

```mermaid
erDiagram
    PROFESSEUR {
        int id_prof PK
        string nom
        string prenom
        string specialite
        decimal tarif_horaire
    }
    ELEVE {
        int id_eleve PK
        string nom
        string prenom
        int age
        string niveau
        string email
    }
    COURS {
        int id_cours PK
        string intitule
        int duree_min
        string description
    }
    SALLE {
        string numero_salle PK
        int capacite
        string equipement
    }
    INSTRUMENT {
        string code_instrument PK
        string nom_instrument
        string famille
    }
```

**Ce qui manque** pour avoir une base utilisable :

1. **Les liens entre les tables.** Un cours doit être lié à un professeur, à des élèves, à une salle, à un instrument. Sans clés étrangères, il est impossible de savoir qui enseigne quoi, qui s'inscrit où, etc. C'est le rôle des règles 2 à 6 que nous allons étudier dans la partie suivante.

2. **Les propriétés des associations.** Par exemple, quand un élève s'inscrit à un cours, on voudra probablement enregistrer la date d'inscription, le statut du paiement, etc. Ces propriétés viendront naturellement quand nous traiterons les associations.

3. **Les contraintes d'intégrité métier.** Un élève doit-il avoir au moins X années pour s'inscrire ? Un cours a-t-il un nombre maximum d'élèves ? Ces règles seront formalisées plus tard sous forme de CHECK ou de contraintes applicatives.

4. **Les types précis.** Au niveau MPD, on définira VARCHAR(50) pour les noms, DECIMAL(6,2) pour le tarif horaire, etc.

Ce que cet exercice illustre, c'est que la règle 1 produit un squelette utile mais incomplet. C'est précisément pourquoi les règles suivantes existent : pour donner corps à ce squelette en y ajoutant les liens et les nuances qui font qu'une base de données est exploitable.

## Conclusion de la partie

Cette première partie vous a permis d'acquérir les fondations indispensables pour aborder la suite. Vous connaissez désormais le vocabulaire précis du modèle relationnel : relation, tuple, attribut, domaine, schéma, clé primaire, clé étrangère. Ce vocabulaire vous accompagnera tout au long de votre carrière de développeur, et notamment dans vos échanges avec les DBA et les architectes.

Vous maîtrisez également la notation textuelle conventionnelle du MLD, avec ses symboles `#` pour les clés primaires et `%` pour les clés étrangères. C'est l'outil de communication standard de la profession francophone, compact et lisible.

Enfin, vous avez appliqué la règle 1, la plus simple mais aussi la plus fondamentale : une entité devient une table, son identifiant devient clé primaire, ses propriétés deviennent attributs. Ce travail produit un squelette qui ne demande qu'à être enrichi par les liens, c'est-à-dire par la conversion des associations. C'est précisément ce que nous allons aborder dans la partie suivante.

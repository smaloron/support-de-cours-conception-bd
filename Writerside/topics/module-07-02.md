# Génération du DDL

## Introduction

Imaginez que vous expliquez à un menuisier comment construire un
meuble. Vous lui donnez les plans (le MLD), mais vous devez aussi
préciser le type de bois, les dimensions exactes, le sens des
fibres, les pré-perçages, les ferrures à utiliser. Le DDL (Data
Definition Language) joue exactement ce rôle pour votre base : il
décrit techniquement, ligne par ligne, comment construire l'édifice.

Cette partie va vous apprendre à passer du papier au code. Vous
allez écrire un véritable script SQL qui crée des tables, déclare
des clés, met en place des contraintes et organise les relations
entre les données. À la fin, vous saurez générer un schéma complet,
fonctionnel et propre, prêt à recevoir des données réelles.

### La commande CREATE TABLE

Quelle est la toute première instruction qu'un développeur écrit
quand il pose les fondations d'une nouvelle base ? Presque toujours
un `CREATE TABLE`. C'est la brique élémentaire de la construction
d'un schéma. Apprenons à la maîtriser dans toutes ses nuances.

La syntaxe de base de `CREATE TABLE` est commune à tous les SGBD :
on déclare un nom de table, puis on liste les colonnes avec leur
type et leurs contraintes éventuelles. Mais les détails peuvent
varier sensiblement. Une bonne pratique consiste à suivre un ordre
de lecture cohérent dans la déclaration des colonnes : clé primaire
d'abord, puis attributs métier, puis clés étrangères, et enfin
contraintes de table en fin de bloc.

Reprenons notre cas de la bibliothèque. Voici une table `author`
complète, écrite avec soin :

```sql
CREATE TABLE author (
    id INT AUTO_INCREMENT PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    birth_year SMALLINT,
    nationality VARCHAR(50),
    biography TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Cette déclaration nous renseigne sur plusieurs bonnes pratiques :

- Une **clé primaire** déclarée dès la première colonne.
- Des **contraintes NOT NULL** sur les champs réellement
  obligatoires.
- Des **valeurs par défaut** pour les champs techniques.
- Une **séparation propre** entre données métier et données
  techniques.

Pour PostgreSQL, on remplace `AUTO_INCREMENT` par `SERIAL` ou
`GENERATED ALWAYS AS IDENTITY` (plus moderne, recommandé depuis
PostgreSQL 10) :

```sql
CREATE TABLE author (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    birth_year SMALLINT,
    nationality VARCHAR(50),
    biography TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Les contraintes d'intégrité

Pourquoi confier à la base la vérification des règles plutôt qu'au
code de l'application ? Parce que la base est la dernière ligne de
défense. Si demain quelqu'un connecte un script Python, un outil
d'import Excel ou une autre application sur votre base, vos règles
métier doivent encore tenir bon. Les contraintes d'intégrité sont
les gardiennes de cette cohérence.

Cinq grandes familles de contraintes vous accompagneront tout au
long de votre carrière.

`NOT NULL` interdit la valeur nulle pour une colonne. À utiliser
chaque fois que l'absence d'information n'a pas de sens métier.

`UNIQUE` garantit qu'aucune valeur ne se répète dans la colonne.
Typiquement utilisée pour un email, un ISBN, un numéro de sécurité
sociale.

`PRIMARY KEY` combine implicitement NOT NULL et UNIQUE, et désigne
la clé d'identification principale de la table.

`FOREIGN KEY` établit un lien référentiel entre deux tables : la
valeur de la colonne doit exister dans la table référencée.

`CHECK` permet d'exprimer une règle arbitraire : un âge positif, un
prix supérieur à zéro, un statut parmi une liste fermée.

```mermaid
graph LR
    A[Contraintes] --> B[NOT NULL]
    A --> C[UNIQUE]
    A --> D[PRIMARY KEY]
    A --> E[FOREIGN KEY]
    A --> F[CHECK]
    B --> G[Présence obligatoire]
    C --> H[Unicité de la valeur]
    D --> I[Identification de la ligne]
    E --> J[Cohérence inter-tables]
    F --> K[Règle métier ciblée]
```

#### Exemple pratique {id="exemple-pratique-contraintes"}

Voici une table `loan` qui rassemble plusieurs types de contraintes,
dans une version compatible MySQL et PostgreSQL :

```sql
CREATE TABLE loan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT NOT NULL,
    member_id INT NOT NULL,
    loan_date DATE NOT NULL DEFAULT (CURRENT_DATE),
    return_date DATE,
    status VARCHAR(20) NOT NULL DEFAULT 'en_cours',
    CONSTRAINT fk_loan_book
        FOREIGN KEY (book_id) REFERENCES book(id),
    CONSTRAINT fk_loan_member
        FOREIGN KEY (member_id) REFERENCES member(id),
    CONSTRAINT chk_loan_dates
        CHECK (return_date IS NULL OR return_date >= loan_date),
    CONSTRAINT chk_loan_status
        CHECK (status IN ('en_cours', 'rendu', 'retard', 'perdu'))
);
```

Cette déclaration met en oeuvre :

- Deux clés étrangères vers `book` et `member` avec des noms de
  contraintes explicites (préfixe `fk_`).
- Un CHECK temporel garantissant qu'une date de retour est
  cohérente avec la date d'emprunt.
- Un CHECK énuméré limitant les valeurs possibles du statut.

#### Exercice 1

Reprenez la table `loan` ci-dessus et ajoutez les contraintes
suivantes :

1. Un livre donné ne peut pas avoir plus d'un emprunt en cours
   simultanément (donc un UNIQUE conditionnel à creuser).
2. La date d'emprunt ne peut pas être dans le futur.
3. Un statut `rendu` doit s'accompagner obligatoirement d'une date
   de retour renseignée.

Pour chaque contrainte, indiquez si elle est exprimable simplement
en DDL ou s'il faut envisager une autre approche.

##### Correction exercice 1 {collapsible="true"}

**Contrainte 1 : unicité conditionnelle.** Un UNIQUE classique sur
`book_id` empêcherait d'avoir plusieurs emprunts dans l'historique.
Il faut un **index unique partiel** (notation PostgreSQL) :

```sql
-- PostgreSQL : index unique partiel
CREATE UNIQUE INDEX idx_loan_book_active
    ON loan (book_id)
    WHERE status = 'en_cours';
```

MySQL ne supporte pas les index partiels avant la version 8 avec
une syntaxe restreinte. La solution courante est alors de gérer
cette unicité en couche applicative, ou via un déclencheur
(trigger).

**Contrainte 2 : date d'emprunt non future.** Exprimable en CHECK :

```sql
ALTER TABLE loan
    ADD CONSTRAINT chk_loan_not_future
    CHECK (loan_date <= CURRENT_DATE);
```

Attention : certains SGBD anciens limitent l'usage de fonctions non
déterministes comme `CURRENT_DATE` dans un CHECK. Bien tester.

**Contrainte 3 : cohérence statut/date.** Exprimable en CHECK :

```sql
ALTER TABLE loan
    ADD CONSTRAINT chk_loan_returned_has_date
    CHECK (status <> 'rendu' OR return_date IS NOT NULL);
```

Lecture : si le statut est `rendu`, alors la date de retour doit
être non nulle. Sinon, peu importe.

### Les comportements référentiels

Quand vous supprimez un membre de la bibliothèque, que doit-il
advenir de ses emprunts passés ? Doit-on tout supprimer ? Refuser la
suppression ? Mettre les emprunts en orphelins ? Cette décision est
fondamentale, et elle se prend au moment du MPD via les clauses
`ON DELETE` et `ON UPDATE` des clés étrangères.

Quatre comportements principaux existent :

- **CASCADE** : la suppression (ou la mise à jour) se propage. Si
  on supprime un livre, tous ses emprunts disparaissent aussi.
- **SET NULL** : la valeur de la clé étrangère est mise à NULL. La
  ligne fille existe encore mais sans référence.
- **RESTRICT** (ou **NO ACTION** dans la plupart des cas) : la
  suppression est refusée tant qu'il existe des lignes filles.
- **SET DEFAULT** : la clé étrangère reprend sa valeur par défaut
  (peu utilisé).

```mermaid
graph TD
    A[Suppression d'un livre] --> B{Politique ?}
    B -->|CASCADE| C[Emprunts supprimés en chaîne]
    B -->|SET NULL| D[Emprunts conservés sans réf.]
    B -->|RESTRICT| E[Suppression refusée]
```

Le choix n'est pas anodin. Pour des données historiques (emprunts,
factures), RESTRICT est généralement plus sage : on préfère
archiver ou désactiver plutôt que perdre des traces. Pour des
données fortement dépendantes (lignes d'une facture par exemple),
CASCADE est naturel.

```sql
CREATE TABLE loan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT NOT NULL,
    member_id INT NOT NULL,
    loan_date DATE NOT NULL,
    CONSTRAINT fk_loan_book
        FOREIGN KEY (book_id)
        REFERENCES book(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_loan_member
        FOREIGN KEY (member_id)
        REFERENCES member(id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

Ici, on interdit la suppression d'un livre ou d'un membre tant
qu'un emprunt y fait référence (RESTRICT). Les mises à jour des
identifiants se propagent quand même (CASCADE), même si c'est rare.

### Auto-incréments, séquences et identifiants techniques

Comment garantir que chaque nouvelle ligne a un identifiant unique
sans devoir le calculer soi-même ? Trois approches dominent : les
auto-incréments, les séquences et les UUID. Chacune a ses cas
d'usage.

L'**auto-incrément** (MySQL : `AUTO_INCREMENT`, PostgreSQL :
`SERIAL` ou `GENERATED AS IDENTITY`) attribue automatiquement un
entier croissant à chaque insertion. Simple, lisible, performant.
Inconvénient : on connaît à peu près le nombre de lignes (information
parfois sensible), et la fusion de plusieurs bases devient
compliquée.

Les **séquences** (PostgreSQL, Oracle) sont des objets autonomes
qui produisent des nombres. On peut les partager entre plusieurs
tables, les configurer finement (pas, valeur initiale, cycle). En
MySQL, l'auto-incrément est rattaché à la table, ce qui est moins
souple.

Les **UUID** (Universally Unique IDentifier) sont des identifiants
sur 128 bits, générés de manière à être quasi-impossibles à
dupliquer même sur des systèmes distribués. Très utiles dans les
microservices et les architectures cloud, ils ont l'inconvénient
d'être plus volumineux et moins lisibles.

```sql
-- MySQL : auto-incrément classique
CREATE TABLE book (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);

-- PostgreSQL : IDENTITY moderne
CREATE TABLE book (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);

-- PostgreSQL : UUID natif
CREATE TABLE book (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(200) NOT NULL
);
```

> **Tip** : pour des projets purement internes et de taille
> modeste, l'auto-incrément classique reste le choix le plus
> pragmatique. Réservez les UUID aux cas où vous en avez vraiment
> besoin : distribution, sécurité, exposition publique des
> identifiants dans des URL.

## Exercice final

Vous devez concevoir le DDL complet d'une mini-application de blog
en respectant les exigences suivantes :

- Un utilisateur possède un identifiant unique, un nom, un email
  unique, un mot de passe haché, une date d'inscription.
- Un article appartient à un et un seul auteur (utilisateur), a un
  titre, un contenu long, une date de publication, un statut
  (`draft`, `published`, `archived`).
- Un commentaire est lié à un article et à un utilisateur, possède
  un contenu et une date.
- Si un utilisateur est supprimé, ses articles deviennent
  anonymes (auteur à NULL), mais ses commentaires sont supprimés.
- Si un article est supprimé, ses commentaires sont supprimés.

Rédigez le script DDL complet pour PostgreSQL en respectant les
bonnes pratiques vues dans cette partie.

### Correction exercice final {collapsible="true"}

```sql
-- Table des utilisateurs
CREATE TABLE app_user (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    registered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Table des articles
CREATE TABLE article (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    author_id INTEGER,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    published_at TIMESTAMP,
    status VARCHAR(20) NOT NULL DEFAULT 'draft',
    CONSTRAINT fk_article_author
        FOREIGN KEY (author_id)
        REFERENCES app_user(id)
        ON DELETE SET NULL,
    CONSTRAINT chk_article_status
        CHECK (status IN ('draft', 'published', 'archived'))
);

-- Table des commentaires
CREATE TABLE comment (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    article_id INTEGER NOT NULL,
    author_id INTEGER NOT NULL,
    content TEXT NOT NULL,
    posted_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_comment_article
        FOREIGN KEY (article_id)
        REFERENCES article(id)
        ON DELETE CASCADE,
    CONSTRAINT fk_comment_author
        FOREIGN KEY (author_id)
        REFERENCES app_user(id)
        ON DELETE CASCADE
);
```

Le diagramme correspondant :

```mermaid
erDiagram
    APP_USER ||--o{ ARTICLE : "écrit (SET NULL)"
    APP_USER ||--o{ COMMENT : "rédige (CASCADE)"
    ARTICLE ||--o{ COMMENT : "reçoit (CASCADE)"

    APP_USER {
        int id PK
        string name
        string email UK
        string password_hash
        timestamp registered_at
    }
    ARTICLE {
        int id PK
        int author_id FK
        string title
        text content
        timestamp published_at
        string status
    }
    COMMENT {
        int id PK
        int article_id FK
        int author_id FK
        text content
        timestamp posted_at
    }
```

Points d'attention dans la solution :

- Le nom `app_user` est préféré à `user`, mot réservé dans la
  plupart des SGBD (notamment PostgreSQL).
- `author_id` dans `article` est nullable (pas de NOT NULL) pour
  permettre le SET NULL.
- Les contraintes portent des noms explicites pour faciliter le
  débogage et les migrations futures.
- Le statut est protégé par un CHECK pour éviter toute valeur
  imprévue.

## Conclusion de la partie

Vous savez maintenant rédiger un script DDL complet, conforme aux
bonnes pratiques de l'industrie. Vous maîtrisez les contraintes
qui protègent la cohérence de vos données, les comportements
référentiels qui pilotent la propagation des suppressions, et les
différentes stratégies d'identification des lignes. Ce sont des
compétences que vous mobiliserez dans absolument tous vos projets
professionnels.

Mais une base correcte n'est pas forcément une base performante.
Dans la partie suivante, nous allons aborder le sujet sensible de
l'optimisation : index, vues et organisation physique des données.

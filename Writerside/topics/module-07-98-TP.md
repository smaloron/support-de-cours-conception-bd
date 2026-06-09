# TP : Conception et déploiement d'un MPD complet

## Introduction

### Contexte du TP

La médiathèque municipale de votre ville lance un appel à
prestataires pour moderniser son système d'information. Elle gère
actuellement ses prêts sur un tableur partagé qui montre ses
limites : doublons, oublis, perte d'historique. Vous avez gagné
l'appel d'offres avec une proposition basée sur une application web
et une base de données moderne.

Le MCD et le MLD ont déjà été validés par le client lors des
phases précédentes. Vous êtes maintenant en charge de produire le
Modèle Physique de Données complet, fonctionnel sur MySQL et sur
PostgreSQL, avec optimisation des requêtes principales et plan de
migration. Le client attend une livraison professionnelle, prête à
l'emploi.

Le schéma logique fourni est le suivant :

```
AUTHOR (#id, last_name, first_name, birth_year, nationality)
BOOK (#id, title, isbn, page_count, published_at, summary)
WRITE (#author_id => AUTHOR, #book_id => BOOK)
MEMBER (#id, last_name, first_name, email, registered_at, is_active)
LOAN (#id, book_id => BOOK, member_id => MEMBER,
      loan_date, return_date, status)
```

```mermaid
erDiagram
    AUTHOR ||--o{ WRITE : "écrit"
    BOOK ||--o{ WRITE : "est écrit par"
    BOOK ||--o{ LOAN : "est emprunté dans"
    MEMBER ||--o{ LOAN : "emprunte"
    AUTHOR {
        int id PK
        string last_name
        string first_name
        smallint birth_year
        string nationality
    }
    BOOK {
        int id PK
        string title
        string isbn UK
        smallint page_count
        date published_at
        text summary
    }
    WRITE {
        int author_id FK
        int book_id FK
    }
    MEMBER {
        int id PK
        string last_name
        string first_name
        string email UK
        date registered_at
        bool is_active
    }
    LOAN {
        int id PK
        int book_id FK
        int member_id FK
        date loan_date
        date return_date
        string status
    }
```

### Objectifs du TP

- Produire un script DDL complet pour MySQL et pour PostgreSQL
- Créer effectivement la base et valider son fonctionnement par un
  jeu de données de test
- Mettre en place les index nécessaires aux requêtes principales
- Mesurer l'impact d'un index sur une requête réelle

### Durée estimée

3 heures

### Prérequis techniques

- MySQL 8 ou MariaDB 10.6 installé localement
- PostgreSQL 14 ou supérieur installé localement
- Un client SQL (DBeaver, MySQL Workbench, pgAdmin, ou simplement
  la ligne de commande)
- Un éditeur de texte pour rédiger les scripts SQL

## Étape 1 : Rédaction du script DDL pour PostgreSQL

### 1.1 Création de la base

Commencez par créer une base dédiée avec un encodage UTF-8 et une
collation française. Voici la commande à exécuter via `psql` ou
votre client favori :

```sql
CREATE DATABASE library
    ENCODING 'UTF8'
    LC_COLLATE 'fr_FR.UTF-8'
    LC_CTYPE 'fr_FR.UTF-8'
    TEMPLATE template0;
```

Connectez-vous ensuite à cette nouvelle base avant de poursuivre.

### 1.2 Création des tables

Rédigez le script DDL complet en respectant les conventions vues en
cours. N'oubliez pas :

- Clés primaires en `GENERATED ALWAYS AS IDENTITY`
- Contraintes UNIQUE sur les colonnes qui le justifient
- Contraintes NOT NULL partout où l'absence n'a pas de sens
- Comportements `ON DELETE` adaptés à chaque relation
- Contrainte CHECK sur le statut d'emprunt
- Noms de contraintes explicites (préfixés `fk_`, `chk_`, `uq_`)

### 1.3 Test de la création

Exécutez le script et vérifiez que toutes les tables existent.
Listez les tables avec la commande méta `\dt` (psql) ou un
équivalent dans votre client graphique.

## Étape 2 : Rédaction du script DDL pour MySQL

### 2.1 Création de la base

Adaptez votre script pour MySQL. Attention aux différences vues en
cours :

- `AUTO_INCREMENT` à la place de `GENERATED AS IDENTITY`
- `SERIAL` n'existe pas en MySQL
- Choisir le moteur `InnoDB` (qui supporte les FK)
- Configurer l'encodage `utf8mb4` et la collation `utf8mb4_unicode_ci`

```sql
CREATE DATABASE library
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

### 2.2 Adaptation des types

Quelques adaptations à prévoir :

- `SMALLINT` reste valide en MySQL
- `BOOLEAN` est un alias de `TINYINT(1)`
- `TEXT` est identique
- `DECIMAL(p,s)` est identique
- Les contraintes CHECK ont longtemps été silencieusement ignorées
  avant MySQL 8.0.16. Vérifiez votre version.

### 2.3 Test de la création

Exécutez le script et confirmez que la structure est conforme à
celle obtenue sous PostgreSQL.

## Étape 3 : Insertion d'un jeu de données et tests des contraintes

### 3.1 Préparation des données de test

Préparez un jeu de données qui permette de tester chaque table et
chaque contrainte. Quelques pistes :

- Au moins 3 auteurs (par exemple Victor Hugo, J.K. Rowling, Albert
  Camus)
- Au moins 5 livres avec ISBN différents
- Quelques associations auteur/livre (table WRITE)
- 3 ou 4 membres
- Plusieurs emprunts avec différents statuts

Exemple de quelques insertions à compléter :

```sql
-- Auteurs
INSERT INTO author (last_name, first_name, birth_year, nationality)
VALUES
    ('Hugo', 'Victor', 1802, 'française'),
    ('Rowling', 'J. K.', 1965, 'britannique'),
    ('Camus', 'Albert', 1913, 'française');

-- Livres
INSERT INTO book (title, isbn, page_count, published_at)
VALUES
    ('Les Misérables', '9782070409228', 1900, '1862-04-03'),
    ('Harry Potter à l''école des sorciers',
     '9782070643028', 320, '1997-06-26'),
    ('L''Étranger', '9782070360024', 184, '1942-05-19');

-- Membres
INSERT INTO member 
    (last_name, first_name, email, registered_at, is_active)
VALUES
    ('Dupont', 'Marie', 'marie.dupont@ex.fr',
     '2024-01-15', TRUE),
    ('Martin', 'Pierre', 'pierre.martin@ex.fr',
     '2023-09-10', TRUE);
```

### 3.2 Tests des contraintes

Vérifiez le bon fonctionnement de vos contraintes par des
insertions volontairement fautives :

1. Insérer deux livres avec le même ISBN : doit échouer
2. Insérer un emprunt avec un `book_id` qui n'existe pas : doit
   échouer (intégrité référentielle)
3. Insérer un emprunt avec un statut non listé (`brouillon` par
   exemple) : doit échouer (CHECK)
4. Tenter de supprimer un livre référencé par un emprunt : doit
   échouer (RESTRICT)

Notez chaque échec et le message d'erreur retourné par le SGBD.
Ces messages vous seront utiles en débogage professionnel.

## Étape 4 : Optimisation et mesure d'impact d'un index

### 4.1 Génération d'un volume de données significatif

Pour mesurer l'impact d'un index, il faut un volume suffisant.
Ajoutez plusieurs milliers d'emprunts via une boucle.

Pour PostgreSQL :

```sql
INSERT INTO loan (book_id, member_id, loan_date, status)
SELECT
    (random() * 4 + 1)::int,
    (random() * 1 + 1)::int,
    CURRENT_DATE - (random() * 730)::int,
    CASE 
        WHEN random() < 0.7 THEN 'rendu'
        ELSE 'en_cours'
    END
FROM generate_series(1, 100000);
```

Pour MySQL, une approche par procédure stockée ou un script
externe (Python, Bash) est nécessaire, car MySQL ne propose pas
nativement un équivalent de `generate_series`. Voici une version
simple par procédure :

```sql
DELIMITER //
CREATE PROCEDURE seed_loans()
BEGIN
    DECLARE i INT DEFAULT 0;
    WHILE i < 100000 DO
        INSERT INTO loan 
            (book_id, member_id, loan_date, status)
        VALUES
            (FLOOR(1 + RAND() * 4),
             FLOOR(1 + RAND() * 2),
             CURRENT_DATE - INTERVAL FLOOR(RAND() * 730) DAY,
             IF(RAND() < 0.7, 'rendu', 'en_cours'));
        SET i = i + 1;
    END WHILE;
END //
DELIMITER ;

CALL seed_loans();
```

### 4.2 Mesure avant index

Exécutez la requête suivante et notez le temps d'exécution :

```sql
-- PostgreSQL
EXPLAIN ANALYZE
SELECT * FROM loan
WHERE member_id = 1 AND status = 'en_cours';

-- MySQL
EXPLAIN ANALYZE
SELECT * FROM loan
WHERE member_id = 1 AND status = 'en_cours';
```

Repérez la mention d'un parcours complet (`Seq Scan` en PostgreSQL,
`ALL` dans MySQL).

### 4.3 Création de l'index et nouvelle mesure

```sql
CREATE INDEX idx_loan_member_status
    ON loan (member_id, status);
```

Relancez la même requête `EXPLAIN ANALYZE`. Notez le changement de
plan : le SGBD devrait maintenant utiliser un `Index Scan`.

Comparez les temps. Sur 100 000 lignes, vous devriez observer un
gain de plusieurs ordres de grandeur sur des requêtes très
sélectives.

### 4.4 Synthèse écrite

Rédigez une courte synthèse de 10 à 15 lignes répondant aux
questions suivantes :

1. Quel temps avant l'index ? Quel temps après ?
2. Quel type de parcours a utilisé l'optimiseur dans chaque cas ?
3. Dans quels cas cet index ne serait-il pas utile ?
4. Combien d'espace disque supplémentaire occupe-t-il
   approximativement ?

## Correction du TP {collapsible="true"}

### Script DDL PostgreSQL complet

```sql
-- Création des tables principales
CREATE TABLE author (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    birth_year SMALLINT,
    nationality VARCHAR(50)
);

CREATE TABLE book (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    isbn CHAR(13) UNIQUE,
    page_count SMALLINT CHECK (page_count > 0),
    published_at DATE,
    summary TEXT
);

CREATE TABLE write (
    author_id INTEGER NOT NULL,
    book_id INTEGER NOT NULL,
    PRIMARY KEY (author_id, book_id),
    CONSTRAINT fk_write_author
        FOREIGN KEY (author_id)
        REFERENCES author(id)
        ON DELETE CASCADE,
    CONSTRAINT fk_write_book
        FOREIGN KEY (book_id)
        REFERENCES book(id)
        ON DELETE CASCADE
);

CREATE TABLE member (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    registered_at DATE NOT NULL DEFAULT CURRENT_DATE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE loan (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    book_id INTEGER NOT NULL,
    member_id INTEGER NOT NULL,
    loan_date DATE NOT NULL DEFAULT CURRENT_DATE,
    return_date DATE,
    status VARCHAR(20) NOT NULL DEFAULT 'en_cours',
    CONSTRAINT fk_loan_book
        FOREIGN KEY (book_id)
        REFERENCES book(id)
        ON DELETE RESTRICT,
    CONSTRAINT fk_loan_member
        FOREIGN KEY (member_id)
        REFERENCES member(id)
        ON DELETE RESTRICT,
    CONSTRAINT chk_loan_status
        CHECK (status IN ('en_cours', 'rendu', 'retard', 'perdu')),
    CONSTRAINT chk_loan_dates
        CHECK (return_date IS NULL OR return_date >= loan_date)
);

-- Index sur les colonnes fréquemment filtrées
CREATE INDEX idx_loan_member_status
    ON loan (member_id, status);

CREATE INDEX idx_book_published_at
    ON book (published_at);
```

### Script DDL MySQL complet

```sql
-- Table author
CREATE TABLE author (
    id INT AUTO_INCREMENT PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    birth_year SMALLINT,
    nationality VARCHAR(50)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

-- Table book
CREATE TABLE book (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    isbn CHAR(13) UNIQUE,
    page_count SMALLINT,
    published_at DATE,
    summary TEXT,
    CONSTRAINT chk_book_pages CHECK (page_count > 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

-- Table write (table de jonction)
CREATE TABLE write (
    author_id INT NOT NULL,
    book_id INT NOT NULL,
    PRIMARY KEY (author_id, book_id),
    CONSTRAINT fk_write_author
        FOREIGN KEY (author_id)
        REFERENCES author(id)
        ON DELETE CASCADE,
    CONSTRAINT fk_write_book
        FOREIGN KEY (book_id)
        REFERENCES book(id)
        ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

-- Table member
CREATE TABLE member (
    id INT AUTO_INCREMENT PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    registered_at DATE NOT NULL DEFAULT (CURRENT_DATE),
    is_active BOOLEAN NOT NULL DEFAULT TRUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

-- Table loan
CREATE TABLE loan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    book_id INT NOT NULL,
    member_id INT NOT NULL,
    loan_date DATE NOT NULL DEFAULT (CURRENT_DATE),
    return_date DATE,
    status VARCHAR(20) NOT NULL DEFAULT 'en_cours',
    CONSTRAINT fk_loan_book
        FOREIGN KEY (book_id)
        REFERENCES book(id)
        ON DELETE RESTRICT,
    CONSTRAINT fk_loan_member
        FOREIGN KEY (member_id)
        REFERENCES member(id)
        ON DELETE RESTRICT,
    CONSTRAINT chk_loan_status
        CHECK (status IN ('en_cours', 'rendu', 'retard', 'perdu')),
    CONSTRAINT chk_loan_dates
        CHECK (return_date IS NULL OR return_date >= loan_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;

-- Index pour les requêtes fréquentes
CREATE INDEX idx_loan_member_status
    ON loan (member_id, status);

CREATE INDEX idx_book_published_at
    ON book (published_at);
```

### Synthèse type sur l'impact de l'index

Sur 100 000 emprunts, la requête filtrant par `member_id` et
`status` peut typiquement passer de 80-120 millisecondes (parcours
complet) à 1-3 millisecondes avec l'index composé (parcours
d'index). L'optimiseur passe d'un `Seq Scan` à un `Index Scan` ou
`Bitmap Index Scan` selon la sélectivité.

Cet index ne serait pas utile si la requête filtrait uniquement sur
`status` sans `member_id` (l'ordre des colonnes compte) ou si la
quasi-totalité des emprunts d'un membre étaient renvoyés (faible
sélectivité). L'index occupe quelques mégaoctets sur disque, ce qui
est négligeable comparé au gain en performance lecture.

Une bonne réflexe à acquérir : avant chaque index, se demander si
les requêtes prioritaires en bénéficieront, et si l'impact sur les
écritures est acceptable.

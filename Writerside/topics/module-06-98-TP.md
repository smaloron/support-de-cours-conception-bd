# TP : Passage du MCD au MLD complet d'une bibliothèque municipale

## Introduction

### Contexte du TP

La ville de Saint-Avold modernise sa bibliothèque municipale. La
direction informatique vous confie la conception du modèle logique
de données qui servira de base à la nouvelle application de gestion.
Le service possède déjà un MCD validé avec les bibliothécaires et
les élus. À vous de le transformer en MLD propre, normalisé,
documenté, et prêt à être généré en DDL pour MySQL et PostgreSQL.

Le périmètre fonctionnel couvre :

- La gestion du catalogue (livres, exemplaires, auteurs, éditeurs,
  catégories thématiques)
- L'inscription et la gestion des adhérents (avec abonnements
  annuels)
- Le suivi des emprunts et des réservations
- L'historique des amendes pour retards
- La gestion des bibliothécaires et de leurs permanences

Le MCD source vous est fourni en notation textuelle. Votre livrable
est constitué de plusieurs documents : MLD textuel, schéma
relationnel diagrammé, DDL complet et compatible MySQL et
PostgreSQL, et note de justification des choix.

### Objectifs du TP

- Appliquer rigoureusement les règles de conversion MCD vers MLD
- Vérifier que le MLD obtenu respecte la 3FN
- Choisir les contraintes d'intégrité appropriées (PK, FK, CHECK,
  UNIQUE, NOT NULL) avec politiques ON DELETE/UPDATE adaptées
- Appliquer des conventions de nommage cohérentes et documenter
  les colonnes non triviales
- Produire un DDL doublement compatible MySQL et PostgreSQL

### Durée estimée

3 heures, idéalement en binôme avec restitution croisée.

### Prérequis techniques

- Maîtrise des modules 1 à 5 du cours (dictionnaire, DF, MCD,
  règles de conversion)
- Un outil de modélisation : dbdiagram.io, MySQL Workbench,
  pgModeler ou simple éditeur Markdown avec Mermaid
- MySQL 8 et/ou PostgreSQL 14+ installés en local (ou conteneurs
  Docker) pour valider la syntaxe
- Un éditeur de texte avec coloration SQL (VS Code, IntelliJ,
  DBeaver, etc.)

## Étape 1 : Lecture et analyse du MCD source

### 1.1 Énoncé du MCD

Voici le MCD validé par le métier (notation textuelle MERISE) :

```text
ADHERENT (id_adherent, nom, prenom, email, telephone,
          date_naissance, date_inscription)

BIBLIOTHECAIRE (id_biblio, nom, prenom, email, role)
    -- role : 'standard' ou 'admin'

LIVRE (isbn, titre, annee_publication, langue, resume)

EXEMPLAIRE (id_exemplaire, etat, date_acquisition)
    -- etat : 'neuf', 'bon', 'use', 'hors_service'
    -- Un exemplaire est un livre physique

AUTEUR (id_auteur, nom, prenom, annee_naissance,
        nationalite)

EDITEUR (id_editeur, nom, ville, pays)

CATEGORIE (id_categorie, libelle)

ABONNEMENT (id_abonnement, type, prix, duree_mois)
    -- type : 'standard', 'famille', 'jeune', 'senior'

EMPRUNT (id_emprunt, date_emprunt, date_retour_prevue,
         date_retour_effective)

RESERVATION (id_reservation, date_reservation, statut)
    -- statut : 'en_attente', 'disponible', 'annulee', 'honoree'

AMENDE (id_amende, montant, motif, date_creation,
        date_paiement)

PERMANENCE (id_permanence, date_perm, heure_debut, heure_fin)
```

Associations identifiées :

- `ADHERENT` souscrit `ABONNEMENT` (1,n - 1,1) avec date_debut et
  date_fin portées par l'association
- `LIVRE` est_écrit_par `AUTEUR` (1,n - 1,n)
- `LIVRE` est_publié_par `EDITEUR` (1,n - 1,1)
- `LIVRE` appartient_à `CATEGORIE` (0,n - 1,n)
- `EXEMPLAIRE` est_un `LIVRE` (1,n - 1,1)
- `ADHERENT` réalise `EMPRUNT` (0,n - 1,1)
- `EMPRUNT` concerne `EXEMPLAIRE` (0,n - 1,1)
- `EMPRUNT` validé_par `BIBLIOTHECAIRE` (0,n - 1,1)
- `ADHERENT` fait `RESERVATION` (0,n - 1,1)
- `RESERVATION` porte_sur `LIVRE` (0,n - 1,1)
- `EMPRUNT` génère `AMENDE` (0,1 - 1,1) si retard
- `BIBLIOTHECAIRE` assure `PERMANENCE` (1,n - 1,n)

### 1.2 Travail d'analyse

Avant de coder quoi que ce soit, répondez par écrit aux questions
suivantes (réponses à rédiger dans votre rapport) :

1. Quelles entités auront une simple table avec PK technique ?
2. Quelles associations vont engendrer une table de jonction ?
3. Pour quelles associations (x,1) ↔ (x,n) y aura-t-il migration
   de clé ?
4. Existe-t-il des entités faibles ou des identifiants relatifs ?
5. Quelles règles métier ne sont pas exprimables en DDL pur et
   devront être déléguées à l'application ?

## Étape 2 : Conversion en MLD textuel

### 2.1 Production de la notation textuelle complète

Produisez l'intégralité du MLD en notation textuelle
conventionnelle (avec `#` pour PK et `%` pour FK). Adoptez les
conventions suivantes :

- snake_case minuscule
- noms de tables au singulier en anglais
- clés primaires nommées `id_<nom_table>`
- clés étrangères nommées `id_<table_cible>` (ou avec un préfixe
  de rôle si plusieurs FK vers la même table)
- tables de jonction nommées par concaténation `<a>_<b>`

### 2.2 Vérification de la 3FN

Pour chaque table de votre MLD, vérifiez explicitement :

- 1FN : tous les attributs sont-ils atomiques ?
- 2FN : si la PK est composée, les attributs non-clés dépendent-
  ils de la totalité de la clé ?
- 3FN : aucune dépendance transitive entre non-clés ?

Documentez votre vérification dans un tableau récapitulatif.

## Étape 3 : Diagrammes et schéma graphique

### 3.1 Diagramme relationnel global

Produisez un diagramme Mermaid `erDiagram` montrant l'ensemble
des tables, leurs colonnes principales (PK, FK, attributs métier
essentiels), et toutes les relations. Limitez-vous à 800px de large
en orientation verticale.

### 3.2 Focus sur les associations complexes

Réalisez un second diagramme zoomé sur la zone EMPRUNT /
RESERVATION / EXEMPLAIRE / ADHERENT / BIBLIOTHECAIRE pour mettre
en évidence les multiples FK et leur signification.

## Étape 4 : Génération du DDL SQL

### 4.1 Script MySQL 8

Écrivez un script `schema_mysql.sql` complet contenant :

- Les `CREATE TABLE` dans l'ordre des dépendances
- Toutes les contraintes (PK, FK avec ON DELETE/UPDATE adaptés,
  UNIQUE, CHECK, NOT NULL)
- Des `COMMENT` sur les tables et sur les colonnes non triviales
- Des index supplémentaires si vous en jugez certains essentiels
  (FK indexées automatiquement, mais d'autres requêtes critiques
  peuvent nécessiter des index)

### 4.2 Script PostgreSQL 14+

Écrivez un script `schema_postgresql.sql` équivalent. Adaptez :

- `SERIAL` ou `GENERATED ALWAYS AS IDENTITY` à la place de
  `AUTO_INCREMENT`
- `TIMESTAMP` à la place de `DATETIME`
- `COMMENT ON ...` à la place des commentaires inline
- Types ENUM PostgreSQL si pertinent (ou CHECK avec IN)

### 4.3 Test d'exécution

Sur votre machine, exécutez chaque script dans le SGBD
correspondant. Aucun message d'erreur ne doit apparaître.
Insérez quelques tuples de test pour valider que les contraintes
fonctionnent (essayez d'insérer des données invalides et vérifiez
que le SGBD rejette bien).

## Étape 5 : Note de justification

Rédigez un document `decisions.md` de 1 à 2 pages expliquant :

- Le choix des PK techniques vs PK naturelles (l'ISBN du livre,
  par exemple)
- Les politiques `ON DELETE` retenues pour chaque FK et leur
  justification métier
- Les règles métier non exprimées en DDL et leur stratégie
  d'implémentation (couche applicative, trigger, etc.)
- Une éventuelle dénormalisation (par exemple : stocker un
  `nb_emprunts_en_cours` redondant sur l'adhérent ?) avec
  arguments pour/contre

## Étape 6 : Restitution

En binôme, échangez votre travail avec un autre binôme. Chacun
review le MLD de l'autre selon la grille suivante :

- Conventions de nommage cohérentes
- 3FN respectée
- Contraintes d'intégrité complètes
- Politiques ON DELETE cohérentes
- Lisibilité des diagrammes
- Qualité de la documentation

Produisez une fiche de retour de 10 lignes maximum à transmettre
à l'équipe revue. Intégrez ensuite leurs remarques dans une v2 de
votre livrable.

## Correction du TP {collapsible="true"}

Cette correction présente une solution complète. D'autres solutions
sont possibles ; l'essentiel est la cohérence et la justification.

### MLD textuel

```text
adherent (#id_adherent, last_name, first_name, email,
          phone, birth_date, registration_date)
          UNIQUE (email)

bibliothecaire (#id_bibliothecaire, last_name, first_name,
                email, role)
                UNIQUE (email)
                CHECK (role IN ('standard', 'admin'))

publisher (#id_publisher, name, city, country)
          UNIQUE (name)

category (#id_category, label)
         UNIQUE (label)

author (#id_author, last_name, first_name, birth_year,
        nationality)

book (#id_book, isbn, title, publication_year, language,
      summary, %id_publisher)
      UNIQUE (isbn)

book_author (#%id_book, #%id_author)

book_category (#%id_book, #%id_category)

copy (#id_copy, condition, acquisition_date, %id_book)
     CHECK (condition IN ('new','good','used','out_of_service'))

subscription_plan (#id_subscription_plan, plan_type, price,
                   duration_months)
                   CHECK (plan_type IN ('standard','family',
                                        'young','senior'))

subscription (#id_subscription, %id_adherent,
              %id_subscription_plan, start_date, end_date)

loan (#id_loan, loan_date, due_date, return_date,
      %id_adherent, %id_copy, %id_bibliothecaire)

reservation (#id_reservation, reservation_date, status,
             %id_adherent, %id_book)
             CHECK (status IN ('pending','available',
                               'cancelled','fulfilled'))

fine (#id_fine, amount, reason, created_at, paid_at,
      %id_loan)

shift (#id_shift, shift_date, start_time, end_time)

bibliothecaire_shift (#%id_bibliothecaire, #%id_shift)
```

### Vérifications de normalisation

| Table              | 1FN | 2FN  | 3FN | Remarque                  |
|--------------------|-----|------|-----|---------------------------|
| adherent           | OK  | n/a  | OK  | PK simple                 |
| bibliothecaire     | OK  | n/a  | OK  | PK simple                 |
| publisher          | OK  | n/a  | OK  | PK simple                 |
| category           | OK  | n/a  | OK  | PK simple                 |
| author             | OK  | n/a  | OK  | PK simple                 |
| book               | OK  | n/a  | OK  | publisher externalisé     |
| book_author        | OK  | OK   | OK  | jonction pure             |
| book_category      | OK  | OK   | OK  | jonction pure             |
| copy               | OK  | n/a  | OK  | book externalisé          |
| subscription_plan  | OK  | n/a  | OK  | PK simple                 |
| subscription       | OK  | n/a  | OK  | porteur de dates          |
| loan               | OK  | n/a  | OK  | trois FK différentes      |
| reservation        | OK  | n/a  | OK  | PK simple                 |
| fine               | OK  | n/a  | OK  | un loan max par fine      |
| shift              | OK  | n/a  | OK  | PK simple                 |
| bibliothecaire_shift| OK | OK   | OK  | jonction pure             |

### Diagramme global

```mermaid
erDiagram
    ADHERENT ||--o{ SUBSCRIPTION : "souscrit"
    SUBSCRIPTION_PLAN ||--o{ SUBSCRIPTION : "instancie"
    ADHERENT ||--o{ LOAN : "emprunte"
    ADHERENT ||--o{ RESERVATION : "reserve"
    BIBLIOTHECAIRE ||--o{ LOAN : "valide"
    BIBLIOTHECAIRE ||--o{ BIBLIOTHECAIRE_SHIFT : "couvre"
    SHIFT ||--o{ BIBLIOTHECAIRE_SHIFT : "couverte_par"
    BOOK ||--o{ COPY : "se_decline_en"
    BOOK ||--o{ RESERVATION : "concerne"
    BOOK ||--|{ BOOK_AUTHOR : "ecrit_par"
    AUTHOR ||--o{ BOOK_AUTHOR : "ecrit"
    BOOK ||--|{ BOOK_CATEGORY : "rangee_dans"
    CATEGORY ||--o{ BOOK_CATEGORY : "regroupe"
    PUBLISHER ||--o{ BOOK : "publie"
    COPY ||--o{ LOAN : "fait_objet_de"
    LOAN ||--o| FINE : "genere"
```

### DDL MySQL (extrait)

```sql
-- MySQL 8+
SET FOREIGN_KEY_CHECKS = 0;

CREATE TABLE adherent (
    id_adherent       INT NOT NULL AUTO_INCREMENT,
    last_name         VARCHAR(50) NOT NULL,
    first_name        VARCHAR(50) NOT NULL,
    email             VARCHAR(120) NOT NULL,
    phone             VARCHAR(20) NULL,
    birth_date        DATE NOT NULL,
    registration_date DATE NOT NULL,
    PRIMARY KEY (id_adherent),
    UNIQUE (email)
) COMMENT='Membres inscrits a la bibliotheque';

CREATE TABLE bibliothecaire (
    id_bibliothecaire INT NOT NULL AUTO_INCREMENT,
    last_name         VARCHAR(50) NOT NULL,
    first_name        VARCHAR(50) NOT NULL,
    email             VARCHAR(120) NOT NULL,
    role              ENUM('standard','admin') NOT NULL,
    PRIMARY KEY (id_bibliothecaire),
    UNIQUE (email)
);

CREATE TABLE publisher (
    id_publisher INT NOT NULL AUTO_INCREMENT,
    name         VARCHAR(100) NOT NULL,
    city         VARCHAR(80) NULL,
    country      VARCHAR(80) NULL,
    PRIMARY KEY (id_publisher),
    UNIQUE (name)
);

CREATE TABLE category (
    id_category INT NOT NULL AUTO_INCREMENT,
    label       VARCHAR(80) NOT NULL,
    PRIMARY KEY (id_category),
    UNIQUE (label)
);

CREATE TABLE author (
    id_author    INT NOT NULL AUTO_INCREMENT,
    last_name    VARCHAR(50) NOT NULL,
    first_name   VARCHAR(50) NOT NULL,
    birth_year   SMALLINT NULL,
    nationality  VARCHAR(50) NULL,
    PRIMARY KEY (id_author)
);

CREATE TABLE book (
    id_book          INT NOT NULL AUTO_INCREMENT,
    isbn             VARCHAR(20) NOT NULL,
    title            VARCHAR(200) NOT NULL,
    publication_year SMALLINT NOT NULL,
    language         VARCHAR(30) NOT NULL,
    summary          TEXT NULL,
    id_publisher     INT NOT NULL,
    PRIMARY KEY (id_book),
    UNIQUE (isbn),
    FOREIGN KEY (id_publisher)
        REFERENCES publisher (id_publisher)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CHECK (publication_year BETWEEN 1400 AND 2100)
);

CREATE TABLE book_author (
    id_book   INT NOT NULL,
    id_author INT NOT NULL,
    PRIMARY KEY (id_book, id_author),
    FOREIGN KEY (id_book)
        REFERENCES book (id_book)
        ON DELETE CASCADE,
    FOREIGN KEY (id_author)
        REFERENCES author (id_author)
        ON DELETE RESTRICT
);

CREATE TABLE book_category (
    id_book     INT NOT NULL,
    id_category INT NOT NULL,
    PRIMARY KEY (id_book, id_category),
    FOREIGN KEY (id_book)
        REFERENCES book (id_book)
        ON DELETE CASCADE,
    FOREIGN KEY (id_category)
        REFERENCES category (id_category)
        ON DELETE RESTRICT
);

CREATE TABLE copy (
    id_copy          INT NOT NULL AUTO_INCREMENT,
    condition_state  ENUM('new','good','used','out_of_service')
                     NOT NULL,
    acquisition_date DATE NOT NULL,
    id_book          INT NOT NULL,
    PRIMARY KEY (id_copy),
    FOREIGN KEY (id_book)
        REFERENCES book (id_book)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
) COMMENT='Exemplaires physiques (un livre = N copies)';

CREATE TABLE subscription_plan (
    id_subscription_plan INT NOT NULL AUTO_INCREMENT,
    plan_type ENUM('standard','family','young','senior')
              NOT NULL,
    price     DECIMAL(6,2) NOT NULL,
    duration_months SMALLINT NOT NULL,
    PRIMARY KEY (id_subscription_plan),
    CHECK (price >= 0),
    CHECK (duration_months > 0)
);

CREATE TABLE subscription (
    id_subscription      INT NOT NULL AUTO_INCREMENT,
    id_adherent          INT NOT NULL,
    id_subscription_plan INT NOT NULL,
    start_date           DATE NOT NULL,
    end_date             DATE NOT NULL,
    PRIMARY KEY (id_subscription),
    FOREIGN KEY (id_adherent)
        REFERENCES adherent (id_adherent)
        ON DELETE RESTRICT,
    FOREIGN KEY (id_subscription_plan)
        REFERENCES subscription_plan (id_subscription_plan)
        ON DELETE RESTRICT,
    CHECK (end_date > start_date)
);

CREATE TABLE loan (
    id_loan           INT NOT NULL AUTO_INCREMENT,
    loan_date         DATE NOT NULL,
    due_date          DATE NOT NULL,
    return_date       DATE NULL,
    id_adherent       INT NOT NULL,
    id_copy           INT NOT NULL,
    id_bibliothecaire INT NOT NULL,
    PRIMARY KEY (id_loan),
    FOREIGN KEY (id_adherent)
        REFERENCES adherent (id_adherent)
        ON DELETE RESTRICT,
    FOREIGN KEY (id_copy)
        REFERENCES copy (id_copy)
        ON DELETE RESTRICT,
    FOREIGN KEY (id_bibliothecaire)
        REFERENCES bibliothecaire (id_bibliothecaire)
        ON DELETE RESTRICT,
    CHECK (due_date > loan_date),
    CHECK (return_date IS NULL OR return_date >= loan_date)
);

CREATE TABLE reservation (
    id_reservation   INT NOT NULL AUTO_INCREMENT,
    reservation_date DATE NOT NULL,
    status ENUM('pending','available','cancelled','fulfilled')
           NOT NULL DEFAULT 'pending',
    id_adherent      INT NOT NULL,
    id_book          INT NOT NULL,
    PRIMARY KEY (id_reservation),
    FOREIGN KEY (id_adherent)
        REFERENCES adherent (id_adherent)
        ON DELETE CASCADE,
    FOREIGN KEY (id_book)
        REFERENCES book (id_book)
        ON DELETE CASCADE
);

CREATE TABLE fine (
    id_fine     INT NOT NULL AUTO_INCREMENT,
    amount      DECIMAL(6,2) NOT NULL,
    reason      VARCHAR(200) NOT NULL,
    created_at  DATETIME NOT NULL,
    paid_at     DATETIME NULL,
    id_loan     INT NOT NULL,
    PRIMARY KEY (id_fine),
    UNIQUE (id_loan),
    FOREIGN KEY (id_loan)
        REFERENCES loan (id_loan)
        ON DELETE RESTRICT,
    CHECK (amount > 0),
    CHECK (paid_at IS NULL OR paid_at >= created_at)
) COMMENT='Une amende max par emprunt en retard';

CREATE TABLE shift (
    id_shift   INT NOT NULL AUTO_INCREMENT,
    shift_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time   TIME NOT NULL,
    PRIMARY KEY (id_shift),
    CHECK (end_time > start_time)
);

CREATE TABLE bibliothecaire_shift (
    id_bibliothecaire INT NOT NULL,
    id_shift          INT NOT NULL,
    PRIMARY KEY (id_bibliothecaire, id_shift),
    FOREIGN KEY (id_bibliothecaire)
        REFERENCES bibliothecaire (id_bibliothecaire)
        ON DELETE CASCADE,
    FOREIGN KEY (id_shift)
        REFERENCES shift (id_shift)
        ON DELETE CASCADE
);

SET FOREIGN_KEY_CHECKS = 1;
```

### DDL PostgreSQL (extrait, points clés)

```sql
-- PostgreSQL 14+
CREATE TYPE bibliothecaire_role
    AS ENUM ('standard', 'admin');
CREATE TYPE copy_condition
    AS ENUM ('new', 'good', 'used', 'out_of_service');
CREATE TYPE plan_type_enum
    AS ENUM ('standard', 'family', 'young', 'senior');
CREATE TYPE reservation_status
    AS ENUM ('pending', 'available', 'cancelled', 'fulfilled');

CREATE TABLE adherent (
    id_adherent       SERIAL PRIMARY KEY,
    last_name         VARCHAR(50) NOT NULL,
    first_name        VARCHAR(50) NOT NULL,
    email             VARCHAR(120) NOT NULL UNIQUE,
    phone             VARCHAR(20) NULL,
    birth_date        DATE NOT NULL,
    registration_date DATE NOT NULL
);

COMMENT ON TABLE adherent
    IS 'Membres inscrits a la bibliotheque';

-- ... (structure identique avec adaptations PostgreSQL)
-- Remplacer ENUM('a','b') par le type créé en amont
-- Remplacer AUTO_INCREMENT par SERIAL
-- Remplacer DATETIME par TIMESTAMP
-- Utiliser COMMENT ON TABLE/COLUMN
```

### Justifications de quelques choix clés

**PK techniques partout** : même quand l'ISBN existe (pour `book`),
on préfère une PK technique `id_book` car les ISBN peuvent être
mal saisis et leur format change historiquement (ISBN-10 vs
ISBN-13). L'ISBN reste UNIQUE.

**ON DELETE RESTRICT** majoritaire : la bibliothèque est un
environnement d'historique. On préfère bloquer une suppression
involontaire et forcer l'archivage explicite. Les seules
CASCADE concernent les tables de jonction (book_author,
book_category, bibliothecaire_shift) et les réservations qui
n'ont pas de valeur historique.

**Une amende max par emprunt** : matérialisée par `UNIQUE
(id_loan)` sur `fine`. Si la règle devait évoluer (plusieurs
amendes possibles par emprunt), on supprimerait la contrainte.

**Règles métier non DDL** :

- « Un adhérent ne peut pas emprunter plus de N livres
  simultanément » : à vérifier en couche applicative ou via
  trigger
- « La date de réservation doit être antérieure à la date
  d'emprunt généré par cette réservation » : pas exprimable en
  CHECK simple
- « L'amende dépend du nombre de jours de retard » : règle de
  calcul applicative

### Conseils de relecture

Une fois votre TP terminé, demandez-vous :

- Si on me donne le DDL sans la doc, le sens des tables est-il
  clair ?
- Une suppression d'adhérent est-elle gérée proprement ou casse-t-
  elle l'historique ?
- Mon schéma résisterait-il à un audit RGPD (suppression de
  compte, anonymisation) ?
- Y a-t-il une colonne TEXT que je devrais indexer ?

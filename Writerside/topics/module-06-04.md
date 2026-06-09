# Bonnes pratiques de mise au propre

## Introduction

Vous avez déjà repris du code écrit par quelqu'un d'autre, où les
variables s'appelaient `a`, `tmp`, `x1`, `donnee_2` ? Vous savez
combien de temps on perd à deviner les intentions de l'auteur.
Imaginez maintenant la même expérience sur une base de données de
80 tables et 600 colonnes. Multiplié par cinq ans de maintenance,
trois équipes successives et deux migrations. Le coût d'une
nomenclature bâclée est colossal.

Cette partie n'apporte aucune nouvelle connaissance théorique, mais
des règles d'hygiène qui distinguent un schéma amateur d'un schéma
professionnel. Elles s'appliquent au moment où vous mettez votre
MLD au propre, juste avant de générer le DDL physique. Quelques
minutes de discipline ici vous épargneront des heures plus tard.

### Conventions de nommage

Une bonne convention de nommage est cohérente, prévisible et auto-
documentée. L'idée n'est pas qu'une convention soit objectivement
meilleure qu'une autre, mais qu'**une seule soit appliquée
partout**.

Les principes communément acceptés dans la communauté SQL sont les
suivants. D'abord, **utiliser le snake_case minuscule** plutôt que
le camelCase ou le PascalCase. Pourquoi ? Parce que la plupart des
SGBD traitent les identifiants de manière insensible à la casse par
défaut, et que les noms en snake_case restent lisibles dans tous
les contextes (`order_lines` est plus clair que `OrderLines` quand
un SGBD les renvoie en majuscules).

```sql
-- Conseillé
CREATE TABLE order_line (
    id_order_line INTEGER NOT NULL,
    id_order      INTEGER NOT NULL,
    quantity      INTEGER NOT NULL
);

-- À éviter
CREATE TABLE OrderLine (
    IdOrderLine INTEGER NOT NULL,
    IdOrder     INTEGER NOT NULL,
    Quantity    INTEGER NOT NULL
);
```

Ensuite, **nommer les tables au singulier**. Une table représente
un type d'objet, pas une collection. La table s'appelle `client`
parce qu'un tuple est un client. Cette convention facilite aussi
les noms de jointures et la cohérence avec les ORM. Les deux
écoles existent (singulier vs pluriel) ; choisissez-en une et
restez constant.

Pour les **clés primaires**, deux conventions principales coexistent.
La première utilise `id` partout (la table `client` a une PK `id`).
Avantage : très ORM-friendly. Inconvénient : ambiguïté dans les
requêtes avec jointures multiples. La seconde préfixe avec le nom
de la table (`id_client`). Avantage : clarté absolue dans les
jointures. Inconvénient : un peu plus verbeux. Cette seconde
convention est très répandue en France et dans les contextes
MERISE.

```sql
-- Convention "id_xxx" (recommandée pour les MLD MERISE)
CREATE TABLE client (
    id_client INTEGER NOT NULL,
    name      VARCHAR(50),
    PRIMARY KEY (id_client)
);

CREATE TABLE invoice (
    id_invoice INTEGER NOT NULL,
    id_client  INTEGER NOT NULL,  -- FK lisible
    PRIMARY KEY (id_invoice),
    FOREIGN KEY (id_client) REFERENCES client (id_client)
);
```

Pour les **clés étrangères**, le nom de la colonne doit refléter la
table cible. Quand on a plusieurs FK vers la même table (rôles
multiples), on préfixe avec le rôle : `id_user_creator`,
`id_user_validator`. Cette précision évite de très longues
discussions plus tard sur ce que représente exactement chaque FK.

Pour les **tables de jonction**, plusieurs conventions s'opposent.
La plus claire combine les noms des deux entités liées :
`article_tag`, `student_course`. Si l'association porte un sens
métier propre (registration, enrollment, animation), préférez ce
nom métier.

> **Tip** : tenez un mini document **conventions.md** dans le
> dépôt de votre projet, listant les conventions retenues. Cinq
> lignes suffisent. Toute personne intégrant l'équipe le lit en
> deux minutes et le respecte ensuite naturellement.

#### Exemple pratique {id="exemple-pratique-nommage"}

Voici une portion de schéma écrite avec et sans conventions, pour
illustrer la différence de lisibilité :

```sql
-- Version sans conventions cohérentes (à éviter)
CREATE TABLE Clients (
    ClientID    INTEGER NOT NULL,
    Nom         VARCHAR(50),
    Tel         VARCHAR(20),
    PRIMARY KEY (ClientID)
);

CREATE TABLE commande_table (
    commande_id INTEGER NOT NULL,
    CLIENT      INTEGER NOT NULL,
    Date_Cmd    DATE,
    Total       DECIMAL(10,2),
    PRIMARY KEY (commande_id),
    FOREIGN KEY (CLIENT) REFERENCES Clients (ClientID)
);
```

```sql
-- Version avec conventions cohérentes (MySQL et PostgreSQL)
CREATE TABLE client (
    id_client    INTEGER     NOT NULL,
    last_name    VARCHAR(50) NOT NULL,
    phone        VARCHAR(20),
    PRIMARY KEY (id_client)
);

CREATE TABLE order_header (
    id_order_header INTEGER NOT NULL,
    id_client       INTEGER NOT NULL,
    order_date      DATE    NOT NULL,
    total_amount    DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (id_order_header),
    FOREIGN KEY (id_client)
        REFERENCES client (id_client)
);
```

Notez le choix d'`order_header` plutôt qu'`order` car `ORDER` est
un mot-clé SQL réservé.

### Choix raisonné des types

Le bon type est celui qui est **le plus petit possible** tout en
restant **suffisamment large**. Un type surdimensionné gaspille de
l'espace disque et de la mémoire ; un type trop étroit explose en
production le jour où la donnée déborde.

<deflist>
  <def title="Identifiants techniques">
    INTEGER pour les volumes courants (jusqu'à 2 milliards),
    BIGINT au-delà. UUID si distribution multi-instances ou pour
    masquer les identifiants exposés en API publique.
  </def>
  <def title="Chaînes courtes connues">
    VARCHAR(n) avec n bien dimensionné. Pas de VARCHAR(255)
    systématique. Un code pays tient sur 2 caractères, un email
    sur 120 maximum (norme RFC).
  </def>
  <def title="Chaînes longues">
    TEXT pour les contenus de longueur imprévisible (descriptions,
    commentaires, contenu markdown). N'indexez TEXT que partiellement.
  </def>
  <def title="Nombres décimaux">
    DECIMAL(p,s) pour la monnaie, JAMAIS float ou double. La
    précision flottante introduit des erreurs d'arrondi
    inacceptables en comptabilité.
  </def>
  <def title="Dates">
    DATE pour une date sans heure, TIMESTAMP pour un instant
    précis avec fuseau, DATETIME pour un instant sans fuseau
    (MySQL).
  </def>
  <def title="Booléens">
    BOOLEAN sur PostgreSQL, TINYINT(1) ou BOOLEAN (alias) sur
    MySQL. Évitez les colonnes CHAR(1) avec 'O'/'N'.
  </def>
  <def title="Énumérations">
    ENUM natif sur MySQL et PostgreSQL pour les listes courtes
    fixes ; table de référence quand la liste évolue ou est
    longue.
  </def>
</deflist>

```sql
-- MySQL
CREATE TABLE article (
    id_article    INT          NOT NULL AUTO_INCREMENT,
    title         VARCHAR(200) NOT NULL,
    content       TEXT         NOT NULL,
    price_excl    DECIMAL(8,2) NOT NULL,
    is_published  BOOLEAN      NOT NULL DEFAULT FALSE,
    publish_date  DATETIME     NULL,
    PRIMARY KEY (id_article)
);
```

```sql
-- PostgreSQL
CREATE TABLE article (
    id_article    SERIAL       PRIMARY KEY,
    title         VARCHAR(200) NOT NULL,
    content       TEXT         NOT NULL,
    price_excl    DECIMAL(8,2) NOT NULL,
    is_published  BOOLEAN      NOT NULL DEFAULT FALSE,
    publish_date  TIMESTAMP    NULL
);
```

### La gestion du NULL : sens métier vs valeur par défaut

`NULL` est l'une des notions les plus mal comprises en SQL. `NULL`
ne signifie pas « vide » ni « zéro », mais **« valeur inconnue »**
ou **« non applicable »**. Cette différence sémantique a des
conséquences pratiques majeures.

Considérez une colonne `delivery_date`. Si elle vaut `NULL`, cela
signifie-t-il « pas encore livré », « livré mais date perdue », ou
« commande dématérialisée donc pas de livraison » ? Sans
documentation explicite, vous ne pouvez pas le savoir.

```mermaid
flowchart TD
    A[Une colonne peut-elle<br/>avoir une valeur<br/>inconnue ou non<br/>applicable ?] -->|Oui| B[Autoriser NULL]
    A -->|Non| C[NOT NULL]
    C --> D{Existe-t-il une valeur<br/>par défaut sensée ?}
    D -->|Oui| E[NOT NULL DEFAULT ...]
    D -->|Non| F[NOT NULL strict<br/>obligation applicative]
    B --> G[Documenter la sémantique<br/>du NULL]
```

Les règles de bon sens :

- Une colonne obligatoire métier est **NOT NULL**, point final
- Une colonne qui peut être inconnue est **NULL autorisé**,
  documenté
- Une colonne avec une valeur évidente est **NOT NULL DEFAULT ...**
- N'utilisez jamais des **valeurs sentinelles** (`-1`, `'N/A'`,
  `'0000-00-00'`) pour simuler l'absence. C'est un anti-pattern.

```sql
-- MySQL et PostgreSQL
CREATE TABLE customer (
    id_customer  INTEGER      NOT NULL,
    email        VARCHAR(120) NOT NULL,
    last_name    VARCHAR(50)  NOT NULL,
    phone        VARCHAR(20)  NULL,
    -- phone peut être inconnu
    is_active    BOOLEAN      NOT NULL DEFAULT TRUE,
    -- valeur par défaut sensée
    created_at   TIMESTAMP    NOT NULL,
    deleted_at   TIMESTAMP    NULL,
    -- NULL = non supprimé, NOT NULL = soft-deleted
    PRIMARY KEY (id_customer)
);
```

Attention aussi au comportement de `NULL` dans les requêtes :
`WHERE phone != '0123'` ne retourne PAS les lignes où `phone` est
`NULL`, parce que `NULL != '0123'` vaut `NULL`, pas `TRUE`. C'est
souvent la source de bugs subtils.

> **Warning** : sur une colonne déclarée UNIQUE qui autorise les
> NULL, le comportement varie selon le SGBD. PostgreSQL accepte
> plusieurs NULL par défaut (puisque NULL ≠ NULL). MySQL fait
> pareil. Mais Oracle et SQL Server peuvent traiter NULL comme
> unique. Si vous voulez interdire plus d'une valeur NULL,
> ajoutez un index partiel sur PostgreSQL.

### Documentation du schéma

Un schéma sans documentation est un schéma qui mourra. Voici les
pratiques minimales à intégrer dès la conception.

**Commenter les tables et colonnes** : la plupart des SGBD
permettent d'attacher un commentaire textuel à chaque objet.
C'est gratuit, ça reste dans la base, et tous les outils
graphiques l'affichent.

```sql
-- MySQL
CREATE TABLE customer (
    id_customer INTEGER NOT NULL COMMENT 'Identifiant interne',
    email       VARCHAR(120) NOT NULL COMMENT 'Email unique',
    PRIMARY KEY (id_customer)
) COMMENT='Clients ayant créé un compte';
```

```sql
-- PostgreSQL
CREATE TABLE customer (
    id_customer INTEGER NOT NULL,
    email       VARCHAR(120) NOT NULL,
    PRIMARY KEY (id_customer)
);

COMMENT ON TABLE customer
    IS 'Clients ayant créé un compte';
COMMENT ON COLUMN customer.id_customer
    IS 'Identifiant interne';
COMMENT ON COLUMN customer.email
    IS 'Email unique, sert d''identifiant de connexion';
```

**Tenir un dictionnaire de données à jour** dans le dépôt Git, soit
sous forme de tableau Markdown soit comme partie de la
documentation Writerside ou Docusaurus. Le DBML de dbdiagram.io
permet aussi de générer un diagramme à partir d'une source unique.

**Versionner le schéma** avec un outil de migrations (Flyway,
Liquibase, Doctrine Migrations, Alembic, Knex…). Chaque évolution
du schéma est un fichier numéroté, qui décrit le changement et
peut être rejoué. Sans cela, impossible de reproduire un
environnement, impossible d'avoir un historique propre.

#### Exercice 1

Reprenez ce schéma brut écrit par un stagiaire :

```sql
CREATE TABLE Article (
    artNumber  VARCHAR(255),
    Nom        VARCHAR(255),
    desc       VARCHAR(255),
    px         FLOAT,
    qty        INT,
    catID      INT,
    actif      CHAR(1),
    dt_creat   VARCHAR(20)
);
```

Réécrivez-le en appliquant les conventions et bonnes pratiques
vues : nommage cohérent, types appropriés, contraintes, NULL
maîtrisé. Cible : MySQL et PostgreSQL.

##### Correction exercice 1 {collapsible="true"}

Problèmes identifiés :

- Nom de table avec majuscule, non cohérent avec snake_case
- `artNumber` en camelCase ; clé primaire non identifiée
- `desc` est un mot réservé SQL, doit être renommé
- `VARCHAR(255)` partout : surdimensionné et imprécis
- `px FLOAT` : danger absolu pour de la monnaie
- `actif CHAR(1)` : anti-pattern, remplacer par BOOLEAN
- `dt_creat VARCHAR(20)` : une date stockée en chaîne, à proscrire
- Aucune contrainte (PK, NOT NULL, CHECK, FK)

Version réécrite :

```sql
-- MySQL
CREATE TABLE article (
    id_article    INT           NOT NULL AUTO_INCREMENT,
    article_code  VARCHAR(30)   NOT NULL,
    name          VARCHAR(120)  NOT NULL,
    description   TEXT          NULL,
    price_excl    DECIMAL(10,2) NOT NULL,
    stock_qty     INT           NOT NULL DEFAULT 0,
    id_category   INT           NOT NULL,
    is_active     BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at    DATETIME      NOT NULL,
    PRIMARY KEY (id_article),
    UNIQUE (article_code),
    CHECK (price_excl >= 0),
    CHECK (stock_qty >= 0)
) COMMENT='Catalogue des articles vendus';
```

```sql
-- PostgreSQL
CREATE TABLE article (
    id_article    SERIAL        PRIMARY KEY,
    article_code  VARCHAR(30)   NOT NULL UNIQUE,
    name          VARCHAR(120)  NOT NULL,
    description   TEXT          NULL,
    price_excl    DECIMAL(10,2) NOT NULL CHECK (price_excl >= 0),
    stock_qty     INTEGER       NOT NULL DEFAULT 0
                                 CHECK (stock_qty >= 0),
    id_category   INTEGER       NOT NULL,
    is_active     BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMP     NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE article IS 'Catalogue des articles vendus';
```

Notez l'introduction de `id_article` comme PK technique, séparée
de l'`article_code` qui est la clé métier. C'est un pattern
recommandé : la clé métier peut évoluer (changement de
nomenclature) sans casser les FK.

## Exercice final

On vous remet un MLD textuel brut produit par un consultant :

```text
Personnes (
    PERSONNEID, Nom, Prenom, EmailAddr, Tel, NULLABLE_ageEstim,
    TYPE_PERS ('client', 'fournisseur', 'employee')
)

Commandes_Realisees (
    CMD_NUM, Date_Cmd, PERSONNE, total_TTC, lignes_json,
    is_paid (CHAR(1) Y/N), refundDate
)

cat_produits (
    catID, NomCat, parentCat
)
```

Mission :

1. Listez les problèmes structurels et de nommage que vous
   détectez
2. Proposez la version réécrite du MLD en notation textuelle
   conventionnelle, en respectant les conventions et bonnes
   pratiques
3. Donnez le DDL SQL compatible MySQL ET PostgreSQL pour les trois
   tables, avec commentaires
4. Identifiez la violation de forme normale la plus grave et
   indiquez sa résolution

### Correction exercice final {collapsible="true"}

**Étape 1 — Problèmes identifiés**

Sur la table `Personnes` :

- Nom de table au pluriel et capitalisé
- Mélange de styles de nommage (UPPER, camelCase, snake_case)
- `PERSONNEID` ne suit aucune convention propre
- `NULLABLE_ageEstim` : la nullabilité ne devrait pas être dans
  le nom, elle est dans la définition de colonne
- `TYPE_PERS` enum : à valider, le pattern "type" peut cacher un
  besoin d'héritage avec table par sous-classe
- `EmailAddr` : pas d'unicité déclarée

Sur `Commandes_Realisees` :

- Pluriel et capitalisation incohérente
- Suffixe `_Realisees` redondant
- `lignes_json` : stockage JSON dans une base relationnelle, anti-
  pattern majeur (violation 1FN)
- `is_paid` en CHAR(1) avec 'Y'/'N' : à remplacer par BOOLEAN
- `total_TTC` : redondance potentielle calculable depuis les
  lignes
- `refundDate` non documentée, sens du NULL flou

Sur `cat_produits` :

- Style snake_case mal appliqué (`catID` au lieu de `id_cat`)
- `parentCat` : auto-référence non explicitée comme FK

**Étape 2 — MLD réécrit**

```text
person   (#id_person, last_name, first_name, email,
          phone, age_estimate, person_type)
          UNIQUE (email)
          CHECK (person_type IN ('client', 'supplier',
                                 'employee'))

order_header
         (#id_order_header, order_date, %id_person,
          total_incl_tax, is_paid, refund_date)

order_line
         (#%id_order_header, #line_number,
          %id_product, quantity, unit_price)

product_category
         (#id_product_category, name,
          %id_parent_category)
```

**Étape 3 — DDL MySQL et PostgreSQL**

```sql
-- MySQL
CREATE TABLE person (
    id_person    INT          NOT NULL AUTO_INCREMENT,
    last_name    VARCHAR(50)  NOT NULL,
    first_name   VARCHAR(50)  NOT NULL,
    email        VARCHAR(120) NOT NULL,
    phone        VARCHAR(20)  NULL,
    age_estimate INT          NULL,
    person_type  ENUM('client','supplier','employee') NOT NULL,
    PRIMARY KEY (id_person),
    UNIQUE (email),
    CHECK (age_estimate IS NULL OR age_estimate BETWEEN 0 AND 130)
) COMMENT='Toute personne en lien avec l''entreprise';

CREATE TABLE product_category (
    id_product_category    INT NOT NULL AUTO_INCREMENT,
    name                   VARCHAR(80) NOT NULL,
    id_parent_category     INT NULL,
    PRIMARY KEY (id_product_category),
    UNIQUE (name),
    FOREIGN KEY (id_parent_category)
        REFERENCES product_category (id_product_category)
        ON DELETE RESTRICT
) COMMENT='Catégories hiérarchiques de produits';

CREATE TABLE order_header (
    id_order_header INT          NOT NULL AUTO_INCREMENT,
    order_date      DATE         NOT NULL,
    id_person       INT          NOT NULL,
    total_incl_tax  DECIMAL(10,2) NOT NULL,
    is_paid         BOOLEAN      NOT NULL DEFAULT FALSE,
    refund_date     DATE         NULL,
    PRIMARY KEY (id_order_header),
    FOREIGN KEY (id_person)
        REFERENCES person (id_person)
        ON DELETE RESTRICT,
    CHECK (total_incl_tax >= 0),
    CHECK (refund_date IS NULL OR refund_date >= order_date)
) COMMENT='En-tête de commande client';
```

```sql
-- PostgreSQL
CREATE TYPE person_type_enum
    AS ENUM ('client', 'supplier', 'employee');

CREATE TABLE person (
    id_person     SERIAL       PRIMARY KEY,
    last_name     VARCHAR(50)  NOT NULL,
    first_name    VARCHAR(50)  NOT NULL,
    email         VARCHAR(120) NOT NULL UNIQUE,
    phone         VARCHAR(20)  NULL,
    age_estimate  INTEGER      NULL
                  CHECK (age_estimate IS NULL
                         OR age_estimate BETWEEN 0 AND 130),
    person_type   person_type_enum NOT NULL
);

COMMENT ON TABLE person
    IS 'Toute personne en lien avec l''entreprise';

CREATE TABLE product_category (
    id_product_category   SERIAL PRIMARY KEY,
    name                  VARCHAR(80) NOT NULL UNIQUE,
    id_parent_category    INTEGER NULL
                          REFERENCES product_category
                                     (id_product_category)
                          ON DELETE RESTRICT
);

COMMENT ON TABLE product_category
    IS 'Catégories hiérarchiques de produits';

CREATE TABLE order_header (
    id_order_header  SERIAL PRIMARY KEY,
    order_date       DATE NOT NULL,
    id_person        INTEGER NOT NULL
                     REFERENCES person (id_person)
                     ON DELETE RESTRICT,
    total_incl_tax   DECIMAL(10,2) NOT NULL
                     CHECK (total_incl_tax >= 0),
    is_paid          BOOLEAN NOT NULL DEFAULT FALSE,
    refund_date      DATE NULL
                     CHECK (refund_date IS NULL
                            OR refund_date >= order_date)
);

COMMENT ON TABLE order_header
    IS 'En-tête de commande client';
```

**Étape 4 — Violation de forme normale la plus grave**

La plus grave est la colonne `lignes_json` dans
`Commandes_Realisees` : elle viole la 1FN en stockant une liste
de lignes de commande dans un blob JSON. Conséquences :

- Impossibilité d'agréger sur les lignes (CA par produit)
- Pas de contraintes d'intégrité sur les lignes
- Pas d'index efficace sur les contenus
- Pas d'intégrité référentielle vers les produits

Résolution : extraire la table `order_line` comme proposé,
avec clé primaire composée `(id_order_header, line_number)` et FK
vers `product`. Le diagramme correspondant :

```mermaid
erDiagram
    PERSON ||--o{ ORDER_HEADER : passe
    ORDER_HEADER ||--|{ ORDER_LINE : contient
    PRODUCT ||--o{ ORDER_LINE : reference
    PRODUCT_CATEGORY ||--o{ PRODUCT : categorise
    PRODUCT_CATEGORY ||--o{ PRODUCT_CATEGORY : parent_de
```

## Conclusion de la partie

Les bonnes pratiques de mise au propre ne sont pas un vernis
cosmétique. Elles déterminent la qualité de vie de tous ceux qui
travailleront sur la base : développeurs, DBA, analystes,
mainteneurs successifs. Un schéma bien nommé, bien typé, bien
documenté, c'est un schéma qui parle de lui-même.

Vous savez désormais appliquer des conventions cohérentes, choisir
les types adaptés, manier le NULL avec discernement et documenter
votre travail. Combinées aux contraintes d'intégrité et à la
normalisation des parties précédentes, ces pratiques produisent
un MLD professionnel, prêt à être passé au MPD pour générer le DDL
final. C'est l'objet du TP qui suit.

# Spécialisation selon le SGBD

## Introduction

Quand vous achetez un vêtement, vous regardez la taille, mais aussi
la matière. Un pull en cachemire et un pull en acrylique peuvent
avoir la même coupe et pourtant ne pas se comporter de la même
façon au lavage ou à l'usage. Les SGBD relationnels, c'est pareil.
Ils respectent tous le standard SQL, mais chacun a sa personnalité,
ses types maison, ses petites bizarreries. Cette partie va vous
aider à reconnaître ces différences pour ne plus jamais être pris au
dépourvu face à un SGBD que vous découvrez.

Vous découvrirez les principaux SGBD du marché, vous apprendrez à
choisir le bon type de données pour chaque colonne, et vous
comprendrez pourquoi l'encodage et la collation peuvent transformer
un projet réussi en cauchemar de production.

### Panorama des SGBD relationnels

Vous arrivez en stage et on vous annonce que la base est en
PostgreSQL alors que vous n'avez utilisé que MySQL en cours. Faut-il
paniquer ? Absolument pas. La plupart des concepts sont communs,
mais quelques nuances valent la peine d'être connues pour éviter les
mauvaises surprises.

Les cinq SGBD relationnels que vous rencontrerez le plus souvent en
entreprise sont MySQL, PostgreSQL, Oracle, Microsoft SQL Server et
SQLite. Chacun cible des usages différents et possède une histoire
propre.

MySQL, racheté par Oracle en 2010 et désormais largement remplacé
par son fork libre MariaDB dans le monde open source, est apprécié
pour sa simplicité et sa rapidité sur des charges de lecture
intensives. Il équipe encore une part énorme du web, notamment via
les CMS comme WordPress.

PostgreSQL est souvent considéré comme le SGBD relationnel le plus
respectueux du standard SQL. Il propose des fonctionnalités
avancées : types JSON natifs et requêtables, types tableaux, types
géométriques, extensions comme PostGIS pour le géospatial. Il est
aujourd'hui le choix par défaut de nombreuses jeunes pousses et
projets d'entreprise.

Oracle Database domine encore les très grandes entreprises avec une
robustesse éprouvée, mais son coût de licence le réserve à des
contextes spécifiques. SQL Server, l'équivalent chez Microsoft, est
omniprésent dans les écosystèmes .NET.

SQLite enfin n'est pas un serveur mais une bibliothèque embarquée
qui stocke toute la base dans un unique fichier. Il équipe les
applications mobiles, les navigateurs, les outils de bureau, et même
certains tests automatisés grâce à sa légèreté.

```mermaid
graph TB
    A[Choix d'un SGBD] --> B{Contexte ?}
    B -->|Web grand public| C[MySQL / MariaDB]
    B -->|Application métier riche| D[PostgreSQL]
    B -->|Grande entreprise| E[Oracle]
    B -->|Écosystème Microsoft| F[SQL Server]
    B -->|Embarqué / mobile| G[SQLite]
```

Pour la suite de ce module, nous nous concentrerons sur MySQL et
PostgreSQL, les deux SGBD libres les plus utilisés en France et
ceux que vous rencontrerez le plus fréquemment.

#### Exercice 1

Pour chacune des situations suivantes, proposez un SGBD pertinent
et justifiez votre choix en deux phrases.

1. Une application mobile de prise de notes qui doit fonctionner
   sans connexion réseau
2. Un site e-commerce français en pleine croissance hébergé sur un
   serveur dédié
3. Une application web qui exploite massivement des données
   géolocalisées (cartes, itinéraires, zones)

##### Correction exercice 1 {collapsible="true"}

1. **SQLite.** Embarqué dans l'application, il ne nécessite ni
   serveur ni configuration réseau, et stocke toute la base dans un
   fichier local accessible hors-ligne.

2. **MySQL ou MariaDB.** Léger, performant en lecture, parfaitement
   intégré aux frameworks PHP largement utilisés dans le e-commerce
   (PrestaShop, WooCommerce). MariaDB serait préféré pour éviter la
   dépendance à Oracle.

3. **PostgreSQL avec l'extension PostGIS.** Les types géométriques
   natifs et les fonctions spatiales de PostGIS en font le choix de
   référence pour tout traitement géospatial sérieux.

### Les types de données réels

Combien d'octets occupe un nombre entier ? La réponse pourrait
sembler évidente, mais elle dépend en réalité du SGBD, du type
choisi, et même parfois du système d'exploitation. Comprendre les
types de données, c'est éviter de réserver un coffre-fort pour
ranger un trombone, ou pire, l'inverse.

Les types se regroupent en grandes familles. Les types numériques
distinguent les entiers (TINYINT, SMALLINT, INT, BIGINT) et les
décimaux (DECIMAL, NUMERIC pour les montants exacts ; FLOAT, DOUBLE,
REAL pour les calculs scientifiques approximatifs). Pour de l'argent
ou tout calcul où la précision absolue est cruciale, on utilise
toujours DECIMAL ou NUMERIC, jamais FLOAT.

Les types texte se déclinent en VARCHAR(n) pour les chaînes de
longueur variable plafonnée, CHAR(n) pour les chaînes de longueur
fixe (rare en pratique), et TEXT pour les contenus longs sans
limite stricte. PostgreSQL propose aussi TEXT comme type par défaut
sans pénalité de performance, tandis que MySQL conseille VARCHAR
pour les colonnes indexées.

Les types date et heure incluent DATE (jour seul), TIME (heure
seule), TIMESTAMP ou DATETIME (les deux ensemble). Attention :
TIMESTAMP a un comportement légèrement différent entre MySQL et
PostgreSQL, notamment vis-à-vis des fuseaux horaires.

Les types booléens (BOOLEAN, BOOL) existent nativement en
PostgreSQL. En MySQL, BOOLEAN est en réalité un alias pour
TINYINT(1) où 0 vaut faux et 1 vaut vrai.

Plus récemment sont apparus le type JSON (JSON ou JSONB en
PostgreSQL pour une version indexable et performante) et le type
UUID (identifiant universellement unique sur 128 bits), souvent
préféré aux entiers auto-incrémentés dans les architectures
distribuées.

```
| Catégorie    | MySQL                  | PostgreSQL              |
|--------------|------------------------|-------------------------|
| Entier court | TINYINT, SMALLINT      | SMALLINT                |
| Entier       | INT, INTEGER           | INTEGER                 |
| Entier long  | BIGINT                 | BIGINT                  |
| Décimal      | DECIMAL(p,s)           | NUMERIC(p,s)            |
| Texte court  | VARCHAR(n)             | VARCHAR(n) ou TEXT      |
| Texte long   | TEXT, LONGTEXT         | TEXT                    |
| Date         | DATE                   | DATE                    |
| Date+heure   | DATETIME, TIMESTAMP    | TIMESTAMP               |
| Booléen      | TINYINT(1)             | BOOLEAN                 |
| JSON         | JSON                   | JSON, JSONB             |
| UUID         | CHAR(36) ou BINARY(16) | UUID                    |
```

#### Exemple pratique {id="exemple-pratique-types"}

Imaginons une table `book` pour notre bibliothèque. Le même schéma
logique peut donner deux DDL légèrement différents selon le SGBD.

Version MySQL :

```sql
CREATE TABLE book (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    isbn CHAR(13) UNIQUE,
    page_count SMALLINT UNSIGNED,
    price DECIMAL(8, 2) NOT NULL,
    published_at DATE,
    is_available BOOLEAN DEFAULT TRUE,
    summary TEXT
);
```

Version PostgreSQL :

```sql
CREATE TABLE book (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    isbn CHAR(13) UNIQUE,
    page_count SMALLINT CHECK (page_count >= 0),
    price NUMERIC(8, 2) NOT NULL,
    published_at DATE,
    is_available BOOLEAN DEFAULT TRUE,
    summary TEXT
);
```

Les deux scripts décrivent strictement la même structure, mais
adaptent la syntaxe et les types au SGBD. Notez l'utilisation de
UNSIGNED en MySQL contre une contrainte CHECK en PostgreSQL, et
SERIAL contre AUTO_INCREMENT pour l'auto-incrément.

#### Exercice 2

Vous devez stocker les informations suivantes pour une table
`member` de notre bibliothèque. Proposez le type de données le plus
approprié pour MySQL et pour PostgreSQL.

1. Un identifiant unique généré automatiquement
2. Un nom de famille (jusqu'à 100 caractères)
3. Une date de naissance
4. Un montant de caution versée (en euros, deux décimales)
5. Un drapeau indiquant si le membre est actif
6. Un commentaire libre du bibliothécaire (potentiellement long)

##### Correction exercice 2 {collapsible="true"}

| Donnée       | MySQL                       | PostgreSQL                 |
|--------------|------------------------------|----------------------------|
| Identifiant  | `INT AUTO_INCREMENT`         | `SERIAL` ou `INTEGER` GEN  |
| Nom          | `VARCHAR(100) NOT NULL`      | `VARCHAR(100) NOT NULL`    |
| Date naiss.  | `DATE NOT NULL`              | `DATE NOT NULL`            |
| Caution      | `DECIMAL(8,2) NOT NULL`      | `NUMERIC(8,2) NOT NULL`    |
| Actif        | `BOOLEAN DEFAULT TRUE`       | `BOOLEAN DEFAULT TRUE`     |
| Commentaire  | `TEXT`                       | `TEXT`                     |

Quelques justifications utiles :

- DECIMAL et NUMERIC sont préférés à FLOAT pour la caution, car les
  montants monétaires exigent une précision absolue.
- VARCHAR(100) pour le nom : 100 caractères couvrent largement les
  noms les plus longs, tout en limitant le stockage.
- TEXT pour le commentaire libre : on ne sait pas à l'avance jusqu'à
  quelle longueur il pourra aller.

### Encodage et collation

Avez-vous déjà ouvert un fichier où tous les accents étaient
remplacés par des caractères bizarres comme `Ã©` ou `Ã ` ? C'est le
signe d'un problème d'encodage. En base de données, ce problème
peut transformer un site web en bouillie illisible. Voyons pourquoi
et comment l'éviter.

L'encodage définit la correspondance entre un caractère et la suite
d'octets qui le représente. UTF-8 est aujourd'hui le standard
incontournable, capable de représenter toutes les langues du monde,
emojis compris.

En MySQL, attention au piège classique : l'encodage `utf8` est en
réalité une variante tronquée qui ne gère pas tous les caractères
Unicode (notamment les emojis sur 4 octets). On utilise donc
toujours `utf8mb4` (mb4 pour « multibyte 4 »), qui est le véritable
UTF-8.

La collation, elle, définit comment les caractères sont comparés et
triés. Par exemple, doit-on considérer `é` égal à `e` lors d'une
recherche ? Le tri doit-il être sensible à la casse ? La collation
répond à ces questions. Quelques exemples courants :

- `utf8mb4_unicode_ci` : Unicode, insensible à la casse, ordre
  alphabétique international
- `utf8mb4_bin` : comparaison binaire, sensible à la casse et aux
  accents
- `fr_FR.UTF-8` en PostgreSQL : règles de tri françaises

Pour une nouvelle base, on configure encodage et collation au moment
de la création :

```sql
-- MySQL
CREATE DATABASE library
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

-- PostgreSQL
CREATE DATABASE library
    ENCODING 'UTF8'
    LC_COLLATE 'fr_FR.UTF-8'
    LC_CTYPE 'fr_FR.UTF-8'
    TEMPLATE template0;
```

> **Note** : changer l'encodage d'une base en production est une
> opération risquée et coûteuse. Mieux vaut le décider correctement
> dès le départ.

## Exercice final

Vous reprenez un projet existant, une petite application de gestion
de salle de sport. Le développeur précédent vous a laissé le schéma
suivant (en MySQL) :

```sql
CREATE TABLE membre (
    id INT,
    nom VARCHAR(50),
    prenom VARCHAR(50),
    poids FLOAT,
    date_inscription DATETIME,
    actif INT,
    notes VARCHAR(255)
);
```

Identifiez au moins cinq problèmes ou points d'amélioration dans
cette structure, puis proposez une version corrigée pour MySQL et
pour PostgreSQL.

### Correction exercice final {collapsible="true"}

Les problèmes identifiables sont nombreux :

1. **Absence de clé primaire** : `id` n'est ni clé primaire ni
   auto-incrémenté.
2. **Absence de contraintes NOT NULL** : nom et prénom devraient
   être obligatoires.
3. **Type FLOAT pour le poids** : moins propre que DECIMAL pour des
   mesures précises (en pratique acceptable, mais DECIMAL est plus
   prévisible).
4. **DATETIME pour une date d'inscription** : DATE suffit si l'heure
   exacte n'a pas de valeur métier.
5. **`actif` en INT plutôt qu'en BOOLEAN** : moins lisible, sources
   d'ambiguïtés.
6. **`notes` en VARCHAR(255)** : trop court si on veut un vrai
   espace de commentaire, TEXT serait plus adapté.
7. **Nommage en français mélangé** : `membre`, `nom`, `prenom`
   d'un côté, `actif`, `date_inscription` de l'autre, sans cohérence
   avec un éventuel code anglais.

Version corrigée pour MySQL :

```sql
CREATE TABLE member (
    id INT AUTO_INCREMENT PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    weight_kg DECIMAL(5, 2),
    registered_at DATE NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    notes TEXT
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```

Version corrigée pour PostgreSQL :

```sql
CREATE TABLE member (
    id SERIAL PRIMARY KEY,
    last_name VARCHAR(100) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    weight_kg NUMERIC(5, 2),
    registered_at DATE NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    notes TEXT
);
```

## Conclusion de la partie

Vous savez maintenant que tous les SGBD ne se ressemblent pas, et
qu'un script DDL « universel » est rarement une bonne idée. Choisir
un SGBD, c'est tenir compte du contexte d'utilisation, de l'équipe,
des contraintes de licence et de l'écosystème. Choisir les types,
c'est anticiper le volume, la précision, le tri et la recherche.
Choisir un encodage et une collation, c'est éviter des heures de
débogage cauchemardesque sur des accents mal traduits.

Toutes ces décisions, prises au moment du MPD, conditionnent la
qualité et la maintenabilité de votre base pour les années à venir.
Dans la partie suivante, nous allons mettre tout cela en pratique
en écrivant un script DDL complet et fonctionnel.

# Optimisation physique

## Introduction

Avez-vous déjà cherché un mot précis dans un dictionnaire papier ?
Vous ne lisez pas page après page : vous utilisez l'ordre
alphabétique pour aller directement à la bonne section. Un index de
base de données fait exactement la même chose pour vos données. Sans
index, le SGBD parcourt toute la table, ligne par ligne, pour
répondre à votre requête. Avec un index bien placé, il peut sauter
directement à la zone pertinente.

Cette partie traite des leviers d'optimisation physique : les
index, leur usage pertinent, les vues qui simplifient les requêtes
fréquentes, et un aperçu du partitionnement pour les très gros
volumes. À la fin, vous saurez écrire une base correcte mais aussi
une base réactive, capable de tenir la charge.

### Les index : principes et types

Pourquoi une requête qui s'exécutait en 50 millisecondes hier
prend-elle 8 secondes aujourd'hui ? Souvent, la réponse tient en un
mot : un index manquant. Comprendre les index, c'est comprendre l'un
des leviers les plus puissants pour la performance d'une base.

Un index est une structure de données auxiliaire, maintenue par le
SGBD, qui accélère la recherche. Il occupe de l'espace disque et
ralentit légèrement les écritures (insertion, mise à jour,
suppression), mais accélère considérablement les lectures
ciblées.

La structure la plus utilisée est le **B-tree** (arbre équilibré),
adapté à la majorité des cas : recherche d'égalité, intervalles,
tris. D'autres structures existent pour des usages spécifiques.

- **Hash** : recherche d'égalité ultra-rapide, mais pas
  d'intervalle. Peu courant en pratique.
- **GIN** et **GIST** (PostgreSQL) : pour les types complexes comme
  JSONB, le texte plein, le géospatial.
- **Index fonctionnel** : indexe le résultat d'une expression, pas
  directement la colonne (par exemple `LOWER(email)`).
- **Index partiel** : n'indexe qu'un sous-ensemble des lignes selon
  une condition.

```mermaid
graph TD
    A[Requête sur 1M lignes] --> B{Index sur la colonne ?}
    B -->|Non| C[Full scan : 1M lignes lues]
    B -->|Oui| D[Index scan : quelques lignes lues]
    C --> E[Plusieurs secondes]
    D --> F[Quelques millisecondes]
```

Quand créer un index ? Quelques règles simples :

- Une clé primaire est automatiquement indexée par le SGBD.
- Une contrainte UNIQUE l'est aussi.
- Les colonnes utilisées fréquemment dans des `WHERE`, `JOIN` ou
  `ORDER BY` sont de bonnes candidates.
- Une colonne à faible cardinalité (peu de valeurs distinctes,
  comme un booléen) est rarement utile à indexer seule.
- Indexer toutes les colonnes est une mauvaise idée : on alourdit
  les écritures pour rien.

#### Exemple pratique {id="exemple-pratique-index"}

Imaginons une table `loan` avec 500 000 lignes. La requête suivante
est lente :

```sql
SELECT *
FROM loan
WHERE member_id = 42
  AND status = 'en_cours';
```

Sans index, le SGBD parcourt toutes les lignes. Créons un index
composé :

```sql
-- MySQL et PostgreSQL
CREATE INDEX idx_loan_member_status
    ON loan (member_id, status);
```

L'ordre des colonnes dans un index composé est crucial. Cet index
est efficace pour les requêtes qui filtrent sur `member_id` seul ou
sur `member_id` ET `status`, mais pas pour celles qui filtrent
uniquement sur `status`.

Vérifions l'utilisation de l'index avec la commande `EXPLAIN` :

```sql
-- MySQL
EXPLAIN SELECT * FROM loan
WHERE member_id = 42 AND status = 'en_cours';

-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM loan
WHERE member_id = 42 AND status = 'en_cours';
```

`EXPLAIN` vous montre le plan d'exécution choisi par l'optimiseur :
utilise-t-il un index, fait-il un parcours complet, dans quel
ordre joint-il les tables ? C'est un outil indispensable pour
diagnostiquer une requête lente.

#### Exercice 1

Vous travaillez sur une base d'e-commerce. La table `orders`
contient plus de 2 millions de lignes. Les requêtes les plus
fréquentes sont :

1. Lister les commandes d'un client donné : 
   `WHERE customer_id = ?`
2. Lister les commandes d'un mois donné :
   `WHERE order_date BETWEEN ? AND ?`
3. Trouver une commande par sa référence :
   `WHERE reference = ?`
4. Lister les commandes en statut "expédié" :
   `WHERE status = 'shipped'`

Proposez les index à créer pour chacune de ces requêtes et
justifiez. Y a-t-il des cas où vous n'indexeriez pas ?

##### Correction exercice 1 {collapsible="true"}

1. **Index sur `customer_id`** : très utile, la cardinalité est
   bonne (de nombreux clients différents) et la requête filtre sur
   l'égalité.

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);
```

2. **Index sur `order_date`** : indispensable pour les requêtes de
   plage, le B-tree est parfaitement adapté.

```sql
CREATE INDEX idx_orders_date ON orders (order_date);
```

3. **Index UNIQUE sur `reference`** : la référence est unique par
   définition, donc un index unique est la solution naturelle.

```sql
CREATE UNIQUE INDEX idx_orders_reference ON orders (reference);
```

4. **Index sur `status`** : prudence. Un statut a généralement peu
   de valeurs distinctes (5 ou 6 statuts maximum). Si une grande
   partie des commandes sont "shipped", l'index ne servira à rien :
   le SGBD préférera un parcours complet. En revanche, si les
   commandes "shipped" représentent moins de 10 % du total, un
   index est utile. En PostgreSQL, on pourrait préférer un **index
   partiel** :

```sql
-- PostgreSQL : indexer uniquement les commandes "shipped"
CREATE INDEX idx_orders_status_shipped 
    ON orders (status) WHERE status = 'shipped';
```

Conclusion : un index n'est pas un automatisme. Il faut mesurer.

### Vues et vues matérialisées

Vous avez une requête complexe avec cinq jointures, des calculs et
des filtres, que vous écrivez vingt fois par semaine. Et si on
pouvait la cacher derrière un nom simple, comme une fonction ?
C'est exactement le rôle d'une vue.

Une **vue** est une requête sauvegardée sous un nom. Quand vous
interrogez la vue, le SGBD exécute la requête sous-jacente et vous
renvoie le résultat. La vue ne stocke pas de données : elle est
recalculée à chaque appel.

```sql
-- Vue : livres avec leur nombre d'emprunts actifs
CREATE VIEW v_book_active_loans AS
SELECT b.id,
       b.title,
       COUNT(l.id) AS active_loans
FROM book b
LEFT JOIN loan l ON l.book_id = b.id
                AND l.status = 'en_cours'
GROUP BY b.id, b.title;
```

Ensuite, l'utilisation est triviale :

```sql
SELECT * FROM v_book_active_loans WHERE active_loans > 0;
```

Les vues simplifient le code, factorisent la logique, et peuvent
aussi servir à des fins de sécurité (exposer seulement certaines
colonnes à certains utilisateurs).

Une **vue matérialisée** (disponible en PostgreSQL, Oracle, SQL
Server, mais pas en MySQL classique) va plus loin : elle stocke
physiquement le résultat de la requête, qui doit être rafraîchi
explicitement. Très utile pour des calculs lourds que l'on n'a pas
besoin de recalculer à chaque consultation.

```sql
-- PostgreSQL : vue matérialisée
CREATE MATERIALIZED VIEW mv_book_stats AS
SELECT b.id,
       b.title,
       COUNT(l.id) AS total_loans
FROM book b
LEFT JOIN loan l ON l.book_id = b.id
GROUP BY b.id, b.title;

-- Rafraîchissement (manuel ou planifié)
REFRESH MATERIALIZED VIEW mv_book_stats;
```

> **Note** : une vue matérialisée est une donnée potentiellement
> obsolète. Il faut planifier son rafraîchissement (tâche cron,
> trigger, événement applicatif) selon la fraîcheur attendue.

### Partitionnement et organisation physique

Quand une table atteint plusieurs centaines de millions de lignes,
même les meilleurs index peuvent ne plus suffire. Le
**partitionnement** consiste à découper une grande table en
plusieurs morceaux gérés séparément, tout en restant logiquement
une seule table pour les requêtes.

Deux grandes stratégies dominent :

- **Partitionnement horizontal** : les lignes sont réparties selon
  une clé (par date, par région, par tranche d'identifiant). Le
  SGBD ne parcourt que les partitions pertinentes pour une
  requête donnée.
- **Partitionnement vertical** : les colonnes sont séparées en
  groupes (colonnes chaudes accédées souvent, colonnes froides
  accédées rarement). Moins courant, plus délicat.

```mermaid
graph TB
    A[Table loan : 50M lignes] --> B[Partitionnement par année]
    B --> C[loan_2022]
    B --> D[loan_2023]
    B --> E[loan_2024]
    F[Requête WHERE date 2024] --> E
    F -.-> C
    F -.-> D
```

Le partitionnement est un outil avancé, à n'envisager qu'après
avoir épuisé les optimisations classiques (index, vues, requêtes
revues). Pour une base de moins de quelques millions de lignes par
table, il est généralement contre-productif.

#### Exercice 2

Vous devez optimiser une base qui contient une table `event` (logs
techniques d'une application) de 100 millions de lignes. Les
requêtes fréquentes sont presque toujours filtrées sur les
événements des 30 derniers jours. Proposez une stratégie
d'optimisation en deux étapes : d'abord ce que vous tenteriez en
premier, puis ce que vous envisageriez si ce n'était pas suffisant.

##### Correction exercice 2 {collapsible="true"}

**Étape 1 : optimisations classiques.**

1. Créer un index sur la colonne de date :

```sql
CREATE INDEX idx_event_date ON event (event_date);
```

2. Vérifier les requêtes avec EXPLAIN pour s'assurer que l'index
   est bien utilisé.

3. Mettre en place une politique d'archivage : déplacer les
   événements de plus d'un an dans une table d'historique séparée
   (`event_archive`). Beaucoup d'applications n'ont pas besoin de
   l'intégralité de l'historique en accès direct.

**Étape 2 : partitionnement si insuffisant.**

Si malgré l'index la table reste trop lente (insertions ralenties,
maintenance pénible, sauvegardes énormes), on peut partitionner par
intervalle de date, par exemple un partitionnement mensuel :

```sql
-- PostgreSQL : table partitionnée par mois
CREATE TABLE event (
    id BIGSERIAL,
    event_date DATE NOT NULL,
    payload TEXT,
    PRIMARY KEY (id, event_date)
) PARTITION BY RANGE (event_date);

CREATE TABLE event_2024_01 PARTITION OF event
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE event_2024_02 PARTITION OF event
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- etc.
```

Les avantages : les requêtes sur les 30 derniers jours ne
parcourent que les partitions concernées (`pruning`), la
suppression des vieilles données devient instantanée (drop de
partition), les sauvegardes peuvent être incrémentales.

## Exercice final

Vous reprenez un projet de plateforme de cours en ligne. La table
`progress` enregistre l'avancement de chaque apprenant sur chaque
leçon. Elle compte 15 millions de lignes et grossit vite. Voici sa
structure simplifiée :

```sql
CREATE TABLE progress (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    lesson_id INT NOT NULL,
    completion_rate DECIMAL(5,2) NOT NULL,
    last_seen_at TIMESTAMP NOT NULL,
    is_completed BOOLEAN NOT NULL DEFAULT FALSE
);
```

Les requêtes principales sont :

1. Récupérer toute la progression d'un utilisateur :
   `WHERE user_id = ?`
2. Récupérer la progression d'un utilisateur sur une leçon précise :
   `WHERE user_id = ? AND lesson_id = ?`
3. Lister les leçons les plus complétées :
   agrégation sur `lesson_id` avec `WHERE is_completed = TRUE`
4. Calculer le taux moyen de complétion par cours (tableau de bord
   du tableau d'administration, requête lourde, recalculée
   plusieurs fois par jour mais pas en temps réel).

Proposez une stratégie d'optimisation complète : index à créer,
vue ou vue matérialisée pertinente, et justification de chaque
choix.

### Correction exercice final {collapsible="true"}

**Index sur (user_id, lesson_id).** Cet index composé couvre à la
fois la requête 1 (filtrage sur `user_id`) et la requête 2
(filtrage sur les deux). On évite ainsi un second index sur
`user_id` seul.

```sql
CREATE INDEX idx_progress_user_lesson
    ON progress (user_id, lesson_id);
```

**Contrainte UNIQUE** : un utilisateur ne devrait avoir qu'une
seule ligne de progression par leçon. Profitons-en pour transformer
l'index en index unique, ce qui apporte de l'intégrité en plus de
la performance :

```sql
CREATE UNIQUE INDEX uq_progress_user_lesson
    ON progress (user_id, lesson_id);
```

**Index sur lesson_id pour la requête 3.** Comme on filtre aussi
sur `is_completed`, un index composé est intéressant :

```sql
CREATE INDEX idx_progress_lesson_completed
    ON progress (lesson_id, is_completed);
```

En PostgreSQL, un index partiel serait encore plus efficace si la
proportion de lignes complétées est faible :

```sql
-- PostgreSQL : index partiel
CREATE INDEX idx_progress_lesson_completed_partial
    ON progress (lesson_id)
    WHERE is_completed = TRUE;
```

**Vue matérialisée pour la requête 4.** Le calcul du taux moyen
par cours est lourd. Comme on accepte une fraîcheur de l'ordre de
la journée, une vue matérialisée est idéale :

```sql
-- PostgreSQL
CREATE MATERIALIZED VIEW mv_course_completion AS
SELECT l.course_id,
       AVG(p.completion_rate) AS avg_completion,
       COUNT(*) AS progress_count
FROM progress p
JOIN lesson l ON l.id = p.lesson_id
GROUP BY l.course_id;

-- Rafraîchissement nocturne planifié
REFRESH MATERIALIZED VIEW mv_course_completion;
```

Pour MySQL qui ne supporte pas les vues matérialisées nativement,
on simulerait par une table secondaire alimentée par un job
nocturne :

```sql
-- MySQL : table de cache rafraîchie chaque nuit
CREATE TABLE course_completion_cache (
    course_id INT PRIMARY KEY,
    avg_completion DECIMAL(5,2),
    progress_count INT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Récapitulatif de la stratégie :

| Requête | Optimisation                                      |
|---------|---------------------------------------------------|
| 1       | Index composé `(user_id, lesson_id)`              |
| 2       | Même index, l'ordre est crucial                   |
| 3       | Index composé `(lesson_id, is_completed)`         |
| 4       | Vue matérialisée rafraîchie périodiquement        |

## Conclusion de la partie

Vous savez maintenant que la performance d'une base se construit
au moment de la conception physique. Un bon index peut diviser un
temps de réponse par cent. Une vue bien pensée simplifie le code
applicatif et factorise la logique métier. Une vue matérialisée
permet de répondre instantanément à des questions complexes en
acceptant une légère obsolescence des données.

Mais une base performante doit aussi être maintenable dans la
durée. La partie suivante aborde les enjeux transverses :
sauvegarde, versionnement, migration. Autant de sujets que vous
rencontrerez quotidiennement en entreprise.

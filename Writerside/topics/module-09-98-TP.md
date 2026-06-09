# TP : modélisation comparée d'une plateforme de blog

## Contexte

Vous rejoignez l'équipe technique de **BlogSphere**, une jeune
plateforme de blog en pleine croissance. L'application doit
permettre à des auteurs de publier des articles, à des lecteurs
de commenter, de tagger les articles par thème, et de suivre
leurs auteurs préférés.

L'équipe est divisée sur le choix du SGBD : les développeurs
backend penchent pour PostgreSQL, par habitude. Le CTO, qui
revient d'une conférence sur les architectures modernes, pousse
pour MongoDB. Votre mission : modéliser le domaine dans les deux
bases, comparer les deux approches sur des requêtes réelles, et
formuler une recommandation argumentée.

Durée prévue : 3 heures. Vous travaillerez en autonomie en
suivant les étapes ci-dessous.

## Spécifications fonctionnelles

L'application BlogSphere doit gérer :

- **Auteurs** : nom, email, biographie, photo de profil, date
  d'inscription
- **Articles** : titre, contenu en Markdown, date de publication,
  date de dernière modification, statut (brouillon, publié)
- **Commentaires** : auteur du commentaire (un utilisateur de la
  plateforme), texte, date, possibilité de répondre à un autre
  commentaire (un seul niveau de profondeur suffit)
- **Tags** : un article peut avoir plusieurs tags (par exemple
  "javascript", "carrière", "tutoriel"), un tag s'applique à
  plusieurs articles
- **Abonnements** : un utilisateur peut suivre d'autres
  utilisateurs pour être notifié de leurs nouveaux articles

Les **requêtes principales** que l'application doit servir
efficacement sont :

1. Afficher un article complet avec ses commentaires (page
   article)
2. Lister tous les articles publiés sur un tag donné, triés par
   date (page tag)
3. Afficher le profil d'un auteur avec ses 10 derniers articles
   et son nombre d'abonnés (page profil)
4. Afficher le fil d'actualité d'un utilisateur : derniers
   articles des auteurs qu'il suit
5. Trouver tous les commentaires d'un utilisateur sur l'ensemble
   du site

## Étape 1 : modélisation relationnelle

### Travail demandé

Concevez le **MCD** (Modèle Conceptuel de Données) puis le **MLD**
(Modèle Logique de Données) de l'application. Écrivez ensuite les
instructions DDL `CREATE TABLE` correspondantes, valides sur
PostgreSQL et MySQL.

Respectez les conventions vues dans les modules précédents :

- Noms de tables au pluriel, en anglais
- Identifiants `id` en `BIGINT` (ou `SERIAL`/`AUTO_INCREMENT`)
- Clés étrangères suffixées par `_id`
- Contraintes explicites de nullité et d'intégrité référentielle

### Correction étape 1 {collapsible="true"}

**MCD** : six entités principales et leurs associations.

```mermaid
graph LR
    U[Users]
    A[Articles]
    C[Comments]
    T[Tags]
    U -->|ecrit 1,N| A
    U -->|poste 1,N| C
    A -->|recoit 0,N| C
    A -->|porte 0,N| T
    U -->|suit 0,N| U
    C -->|repond a 0,1| C
```

**MLD et DDL** :

```sql
CREATE TABLE users (
  id            BIGSERIAL PRIMARY KEY,
  name          VARCHAR(100) NOT NULL,
  email         VARCHAR(255) NOT NULL UNIQUE,
  bio           TEXT,
  photo_url     VARCHAR(500),
  registered_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE articles (
  id            BIGSERIAL PRIMARY KEY,
  author_id     BIGINT NOT NULL REFERENCES users(id),
  title         VARCHAR(255) NOT NULL,
  content       TEXT NOT NULL,
  published_at  TIMESTAMP,
  updated_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  status        VARCHAR(20) NOT NULL DEFAULT 'draft'
);

CREATE TABLE comments (
  id            BIGSERIAL PRIMARY KEY,
  article_id    BIGINT NOT NULL REFERENCES articles(id),
  author_id     BIGINT NOT NULL REFERENCES users(id),
  parent_id     BIGINT REFERENCES comments(id),
  content       TEXT NOT NULL,
  posted_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tags (
  id            BIGSERIAL PRIMARY KEY,
  name          VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE article_tags (
  article_id    BIGINT NOT NULL REFERENCES articles(id),
  tag_id        BIGINT NOT NULL REFERENCES tags(id),
  PRIMARY KEY (article_id, tag_id)
);

CREATE TABLE follows (
  follower_id   BIGINT NOT NULL REFERENCES users(id),
  followed_id   BIGINT NOT NULL REFERENCES users(id),
  followed_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (follower_id, followed_id),
  CHECK (follower_id <> followed_id)
);

-- Index utiles
CREATE INDEX idx_articles_author ON articles(author_id);
CREATE INDEX idx_articles_status_date
  ON articles(status, published_at DESC);
CREATE INDEX idx_comments_article ON comments(article_id);
CREATE INDEX idx_comments_author ON comments(author_id);
```

Notez les choix de modélisation :

- L'association N:N entre articles et tags devient la table
  `article_tags` avec clé primaire composite
- L'auto-référence des commentaires permet les réponses (`parent_id`
  nullable pour les commentaires racines)
- L'auto-référence des `follows` modélise les abonnements entre
  utilisateurs, avec un `CHECK` interdisant de se suivre soi-même

## Étape 2 : modélisation MongoDB

### Travail demandé

Concevez maintenant le schéma équivalent en MongoDB. Définissez
les **collections**, leurs documents types (en JSON
représentatif), et justifiez vos choix d'**embedding** ou de
**referencing** pour chaque relation.

Gardez à l'esprit les requêtes principales listées dans les
spécifications : votre modèle doit les servir efficacement.

### Correction étape 2 {collapsible="true"}

**Décisions de modélisation** :

| Relation                | Choix              | Pourquoi |
|-------------------------|--------------------|----------|
| Article et son auteur   | Référence + résumé | Auteur partagé entre articles |
| Article et commentaires | Embedding partiel  | Lus avec l'article, limité à N |
| Article et tags         | Embedding (array)  | Tags sont des chaînes, peu nombreux par article |
| Utilisateur et follows  | Référence (array d'ids) | Évolutif, lu indépendamment |
| Commentaire et réponses | Embedding 1 niveau | Profondeur limitée par spec |

**Collections proposées** :

```json
// Collection users
{
  "_id": "ObjectId('u_001')",
  "name": "Alice Martin",
  "email": "alice@blogsphere.fr",
  "bio": "Développeuse fullstack curieuse",
  "photo_url": "/photos/alice.jpg",
  "registered_at": "2025-09-15T10:00:00Z",
  "follows": [
    {
      "user_id": "ObjectId('u_002')",
      "name": "Bob Durand",
      "since": "2026-01-10T14:30:00Z"
    }
  ],
  "stats": {
    "articles_count": 12,
    "followers_count": 87
  }
}
```

```json
// Collection articles
{
  "_id": "ObjectId('a_042')",
  "author": {
    "user_id": "ObjectId('u_001')",
    "name": "Alice Martin",
    "photo_url": "/photos/alice.jpg"
  },
  "title": "Comprendre les promesses JavaScript",
  "content": "# Introduction...",
  "tags": ["javascript", "tutoriel", "asynchrone"],
  "status": "published",
  "published_at": "2026-05-10T08:00:00Z",
  "updated_at": "2026-05-12T11:20:00Z",
  "comments": [
    {
      "comment_id": "ObjectId('c_201')",
      "author": {
        "user_id": "ObjectId('u_005')",
        "name": "Carole Dupont"
      },
      "content": "Excellent article, merci !",
      "posted_at": "2026-05-10T09:30:00Z",
      "replies": [
        {
          "comment_id": "ObjectId('c_202')",
          "author": {
            "user_id": "ObjectId('u_001')",
            "name": "Alice Martin"
          },
          "content": "Avec plaisir Carole !",
          "posted_at": "2026-05-10T10:00:00Z"
        }
      ]
    }
  ],
  "comments_count": 24
}
```

**Notes importantes** :

- L'**Extended Reference** (auteur dupliqué partiellement dans
  l'article) accélère la page article : un seul `findOne` suffit
- Le `comments_count` est un **Computed Pattern** : on évite de
  compter à la volée
- Si un article dépasse 50 commentaires, on pourrait basculer sur
  une collection `comments` dédiée (Outlier Pattern). Pour
  démarrer, l'embedding est suffisant

```json
// Collection tags (optionnelle, pour métadonnées)
{
  "_id": "javascript",
  "display_name": "JavaScript",
  "description": "Langage de programmation web",
  "articles_count": 145,
  "color": "#f7df1e"
}
```

La collection `tags` est facultative car les tags vivent déjà
dans les articles comme tableau de chaînes. On ne la crée que si
on veut leur attacher des métadonnées (description, couleur,
modérateurs).

## Étape 3 : requêtes comparées

### Travail demandé

Pour chacune des trois requêtes ci-dessous, écrivez la version
**SQL** puis la version **MongoDB**, et comparez en quelques
phrases leur lisibilité et leur performance attendue.

### Requête A : article complet avec ses commentaires

<tabs>
<tab title="SQL">

```sql
-- 1. L'article et son auteur
SELECT a.id, a.title, a.content, a.published_at,
       u.id AS author_id, u.name AS author_name,
       u.photo_url
FROM articles a
JOIN users u ON u.id = a.author_id
WHERE a.id = $1;

-- 2. Les tags de l'article
SELECT t.name
FROM tags t
JOIN article_tags at ON at.tag_id = t.id
WHERE at.article_id = $1;

-- 3. Les commentaires et leurs auteurs
SELECT c.id, c.content, c.posted_at, c.parent_id,
       u.id AS author_id, u.name AS author_name
FROM comments c
JOIN users u ON u.id = c.author_id
WHERE c.article_id = $1
ORDER BY c.posted_at;
```

Trois requêtes distinctes ou une seule avec jointures multiples
et agrégations. Côté applicatif, il faut recomposer la structure
hiérarchique des commentaires (réponses).
</tab>
<tab title="MongoDB">

```javascript
db.articles.findOne({ _id: ObjectId("a_042") })
```

Une seule lecture, tout est déjà imbriqué et hiérarchisé.
L'auteur est inclus dans l'article (Extended Reference), les
commentaires aussi avec leurs réponses.
</tab>
</tabs>

**Analyse comparative requête A** :

La requête MongoDB est **drastiquement plus simple et plus
rapide** car le modèle a été conçu pour cette requête précise.
Côté SQL, on doit reconstruire la hiérarchie en mémoire. Le prix
à payer côté MongoDB : si Alice change de nom, il faut mettre à
jour tous les articles où son nom apparaît (ou accepter une
fraîcheur différée).

### Requête B : articles publiés d'un tag, triés par date

<tabs>
<tab title="SQL">

```sql
SELECT a.id, a.title, a.published_at,
       u.name AS author_name
FROM articles a
JOIN users u ON u.id = a.author_id
JOIN article_tags at ON at.article_id = a.id
JOIN tags t ON t.id = at.tag_id
WHERE t.name = 'javascript'
  AND a.status = 'published'
ORDER BY a.published_at DESC
LIMIT 20;
```

</tab>
<tab title="MongoDB">

```javascript
db.articles.find(
  {
    tags: "javascript",
    status: "published"
  },
  {
    title: 1,
    published_at: 1,
    "author.name": 1
  }
).sort({ published_at: -1 }).limit(20)
```

À condition d'avoir créé l'index : `db.articles.createIndex({
tags: 1, status: 1, published_at: -1 })`.
</tab>
</tabs>

**Analyse comparative requête B** :

Les deux requêtes sont **proches en lisibilité** sur ce cas.
MongoDB profite du tableau natif `tags` (pas de table de
jonction). SQL demande deux jointures supplémentaires. Avec les
bons index, les deux moteurs sont rapides. Avantage léger à
MongoDB pour la simplicité.

### Requête C : profil auteur avec ses 10 derniers articles et son nombre d'abonnés

<tabs>
<tab title="SQL">

```sql
-- 1. Profil utilisateur et nombre d'abonnés
SELECT u.id, u.name, u.bio, u.photo_url,
       COUNT(f.follower_id) AS followers_count
FROM users u
LEFT JOIN follows f ON f.followed_id = u.id
WHERE u.id = $1
GROUP BY u.id, u.name, u.bio, u.photo_url;

-- 2. Derniers articles
SELECT id, title, published_at
FROM articles
WHERE author_id = $1
  AND status = 'published'
ORDER BY published_at DESC
LIMIT 10;
```

</tab>
<tab title="MongoDB">

```javascript
// 1. Profil avec compteur déjà calculé
db.users.findOne(
  { _id: ObjectId("u_001") },
  {
    name: 1, bio: 1, photo_url: 1,
    "stats.followers_count": 1
  }
)

// 2. Derniers articles
db.articles.find(
  {
    "author.user_id": ObjectId("u_001"),
    status: "published"
  },
  { title: 1, published_at: 1 }
).sort({ published_at: -1 }).limit(10)
```

</tab>
</tabs>

**Analyse comparative requête C** :

SQL calcule le nombre d'abonnés à la volée via `COUNT()`. MongoDB
le **maintient à jour côté écriture** (Computed Pattern). Si la
plateforme grossit, le calcul SQL devient coûteux ; MongoDB reste
constant en lecture, au prix d'une logique applicative à chaque
nouveau suivi. Le bon choix dépend de la fréquence
lecture/écriture : ici, plus de lectures que de nouveaux suivis,
donc MongoDB gagne en pratique.

## Étape 4 : synthèse et recommandation

### Travail demandé

Rédigez une synthèse d'une page comparant les deux approches sur
cinq critères : lisibilité du modèle, performance attendue,
flexibilité d'évolution, cohérence des données, scalabilité.
Concluez par une recommandation argumentée pour BlogSphere à son
stade actuel (jeune plateforme en croissance), puis indiquez à
quelles conditions cette recommandation pourrait évoluer.

### Correction étape 4 {collapsible="true"}

**Tableau comparatif** :

| Critère              | PostgreSQL                  | MongoDB                     |
|----------------------|----------------------------|----------------------------|
| Lisibilité modèle    | MCD classique, bien connu  | Documents imbriqués clairs |
| Perf. page article   | 3 requêtes ou jointures    | 1 lecture directe          |
| Perf. liste tag      | 3 jointures + index        | 1 lecture + index          |
| Flexibilité          | Migrations nécessaires     | Champs ajoutables          |
| Cohérence            | Native (FK + transactions) | Applicative                |
| Scalabilité verticale| Très bonne                 | Bonne                      |
| Scalabilité horizontale | Complexe (sharding manuel) | Native (sharding clé) |

**Recommandation pour BlogSphere** :

Pour une **jeune plateforme**, mon choix penche vers **MongoDB**
pour les raisons suivantes :

- Les requêtes principales (page article, liste tag, profil
  auteur) sont **drastiquement simplifiées** par l'embedding
- Le **schéma flexible** facilite les itérations rapides
  caractéristiques d'une plateforme jeune
- Les besoins de cohérence forte sont **limités** (pas de
  paiements ici, pas de transactions critiques multi-tables)
- Le modèle de croissance attendu (lectures massives sur articles
  publics) correspond aux forces de MongoDB

**Conditions de remise en cause** :

Cette recommandation devrait être revue si :

- Des fonctionnalités **transactionnelles fortes** apparaissent
  (paiements, contributions financières aux auteurs)
- Les requêtes deviennent **imprévisibles** (statistiques
  analytiques, recherches multi-critères)
- Le besoin d'**intégrité référentielle stricte** se manifeste
  (par exemple impossibilité absolue d'avoir un commentaire
  orphelin)
- L'équipe technique a une **expertise plus forte** en
  relationnel et juge le coût d'apprentissage MongoDB trop élevé

**Hybride** : en cas de doute, démarrer en PostgreSQL est plus
prudent. Le relationnel pardonne plus facilement les erreurs de
modélisation initiales, alors qu'un modèle MongoDB mal pensé
demande un remodelage des collections. Une option viable est donc
de **commencer en PostgreSQL** et d'**introduire MongoDB ou Redis
spécifiquement** quand les performances ou la flexibilité
l'exigent (polyglot persistence progressif).

## Critères d'évaluation du TP

Votre rendu sera évalué sur :

- **Justesse du MCD/MLD relationnel** : entités, cardinalités,
  contraintes (4 points)
- **Qualité des collections MongoDB** : choix embedding/référence
  argumentés (4 points)
- **Correction des requêtes SQL et MongoDB** : syntaxe valide,
  résultats attendus (6 points)
- **Pertinence de l'analyse comparative** : forces et faiblesses
  identifiées (3 points)
- **Recommandation argumentée** : choix justifié, conditions
  d'évolution (3 points)

Total : 20 points.

## Pour aller plus loin

Si vous terminez en avance, voici des extensions intéressantes à
explorer :

- Mesurer empiriquement les performances des deux modèles avec un
  jeu de données injecté (5000 articles, 50000 commentaires)
- Ajouter une **fonction de recherche full-text** sur le contenu
  des articles (FTS PostgreSQL contre `$text` MongoDB)
- Réfléchir à l'**ajout de Redis** pour cacher la page d'accueil
  des 20 articles les plus lus
- Esquisser une modélisation **Neo4j** pour les recommandations
  "articles que les utilisateurs comme vous ont aussi lus"

Ces extensions montrent à quel point une vraie application
moderne combine plusieurs paradigmes : il n'y a presque jamais de
réponse unique parfaite à un problème complexe.

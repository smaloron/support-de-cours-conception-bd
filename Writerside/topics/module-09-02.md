# Modélisation orientée document

## Introduction

Avez-vous remarqué comment vous rangez vos papiers personnels ?
Vous avez probablement un classeur "logement" avec le bail, les
quittances, l'attestation d'assurance. Un autre "santé" avec la
carte vitale, les ordonnances, les comptes-rendus. Vous ne rangez
pas chaque type de document dans un meuble séparé : vous
regroupez ce qui est lié, ce qui est consulté ensemble. La
modélisation orientée document suit exactement cette logique.

Les bases comme MongoDB ne pensent pas en lignes et colonnes mais
en documents JSON imbriqués. Cette approche change profondément
la façon de concevoir un schéma. Au lieu de normaliser à
l'extrême, on cherche à regrouper les données qui seront lues
ensemble. Au lieu de partir des relations entre tables, on part
des requêtes que l'application devra exécuter. Cette partie vous
montre comment penser document, et comment choisir entre les deux
grandes stratégies : embarquer ou référencer.

### Le document comme unité fondamentale

Vous avez probablement déjà manipulé du JSON dans une réponse
d'API. Imaginez maintenant que toute votre base de données soit
faite de ce même JSON, accessible directement. C'est exactement
ce que propose MongoDB.

Un document est une structure JSON (ou BSON, sa version binaire),
regroupant tous les attributs d'une entité métier. Les documents
sont stockés dans des **collections**, l'équivalent des tables en
relationnel.

```json
{
  "_id": "ObjectId(...)",
  "title": "Le Petit Prince",
  "author": {
    "first_name": "Antoine",
    "last_name": "de Saint-Exupéry"
  },
  "year": 1943,
  "tags": ["jeunesse", "philosophie", "classique"],
  "reviews": [
    {
      "user": "alice",
      "rating": 5,
      "comment": "Un chef-d'oeuvre intemporel"
    }
  ]
}
```

Notez plusieurs propriétés frappantes par rapport au modèle
relationnel :

- Le document a une **structure imbriquée** : `author` est un
  sous-objet, `reviews` est un tableau d'objets
- Les **tableaux** sont nativement supportés, sans table de
  jonction
- L'**identifiant** `_id` est attribué automatiquement par
  MongoDB
- Le schéma est **flexible** : un autre livre peut avoir des
  champs différents

Voici une représentation conceptuelle d'une collection :

```mermaid
graph TD
    C[Collection books]
    C --> D1[Document 1<br/>Le Petit Prince]
    C --> D2[Document 2<br/>1984]
    C --> D3[Document 3<br/>Les Misérables]
    D1 --> A1[author: object]
    D1 --> T1[tags: array]
    D1 --> R1[reviews: array]
```

Ce mode de stockage présente des avantages clairs : une seule
lecture suffit pour récupérer un livre et tout ce qui le
caractérise. Pas de jointures, pas de fragmentation des données.
Mais il pose aussi des questions : que faire si la même donnée
intéresse plusieurs entités ? C'est tout l'enjeu de la prochaine
notion.

#### Exemple pratique {id="exemple-collection-mongo"}

Voyons une opération simple en MongoDB. Pour insérer le document
ci-dessus :

```javascript
db.books.insertOne({
  title: "Le Petit Prince",
  author: {
    first_name: "Antoine",
    last_name: "de Saint-Exupéry"
  },
  year: 1943,
  tags: ["jeunesse", "philosophie"]
})
```

Pour rechercher tous les livres parus avant 1950 avec le tag
"classique" :

```javascript
db.books.find({
  year: { $lt: 1950 },
  tags: "classique"
})
```

La syntaxe d'interrogation est proche du JavaScript et manipule
directement les structures imbriquées.

### Embedding vs Referencing : le choix structurant

Voici la question centrale de la modélisation document. Vous avez
deux entités liées : un auteur et ses livres, une commande et ses
lignes, un article et ses commentaires. Faut-il **tout imbriquer**
dans un seul document (embedding), ou **séparer** les documents
et utiliser des références (referencing) ?

La réponse dépend de cinq critères principaux.

```mermaid
graph TD
    Q[Embedding ou Referencing ?]
    Q --> C1[Fréquence d'accès<br/>ensemble ?]
    Q --> C2[Taille de l'enfant ?]
    Q --> C3[Cardinalité<br/>relation ?]
    Q --> C4[Évolution<br/>indépendante ?]
    Q --> C5[Mise à jour<br/>fréquente ?]
```

**Critère 1 : la fréquence d'accès conjoint**. Si on lit toujours
le parent et ses enfants ensemble, l'embedding est naturel. Un
livre et son auteur sont quasi systématiquement affichés
ensemble.

**Critère 2 : la taille des données enfants**. MongoDB limite un
document à 16 Mo. Imbriquer mille commentaires dans un article
devient problématique.

**Critère 3 : la cardinalité de la relation**. Une relation 1:1
ou 1:peu favorise l'embedding. Une relation 1:beaucoup favorise
le referencing. Une relation many:many impose généralement le
referencing.

**Critère 4 : l'évolution indépendante**. Si une entité a sa
propre vie (création, modification, suppression indépendantes),
elle mérite d'être un document à part.

**Critère 5 : la fréquence de mise à jour**. Mettre à jour un
champ imbriqué dans des milliers de documents parents devient
coûteux. Référencer permet une mise à jour en un seul point.

#### Exemple pratique {id="exemple-embedding-referencing"}

**Approche embedding**. Un article de blog avec ses commentaires
(peu nombreux, ne vivent que sur cet article) :

```json
{
  "_id": "ObjectId(article123)",
  "title": "Introduction à MongoDB",
  "body": "Texte de l'article...",
  "comments": [
    { "author": "Bob", "text": "Très clair, merci !" },
    { "author": "Alice", "text": "Et pour la sécurité ?" }
  ]
}
```

**Approche referencing**. Un utilisateur et ses commandes
(nombreuses, vie indépendante, accédées séparément) :

```json
// Collection users
{
  "_id": "ObjectId(user42)",
  "name": "Marie Dupont",
  "email": "marie@example.fr"
}

// Collection orders
{
  "_id": "ObjectId(order99)",
  "user_id": "ObjectId(user42)",
  "amount": 124.50,
  "status": "shipped"
}
```

Pour reconstituer les données, MongoDB propose l'opération
`$lookup` (équivalent d'un JOIN) :

```javascript
db.orders.aggregate([
  { $match: { status: "shipped" } },
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user"
    }
  }
])
```

<warning>
Les opérations $lookup sont coûteuses. Leur usage fréquent est
souvent le signe qu'il aurait fallu choisir l'embedding plutôt
que le referencing.
</warning>

#### Exercice 1

Pour chacun des cas suivants, dites si vous choisiriez
l'embedding ou le referencing, et justifiez en une ou deux
phrases.

1. Un produit et ses caractéristiques techniques (poids,
   dimensions, couleur)
2. Un produit et la liste des utilisateurs qui l'ont acheté
3. Un utilisateur et son adresse de livraison principale
4. Une commande et la fiche complète des produits commandés

##### Correction exercice 1 {collapsible="true"}

1. **Embedding**. Les caractéristiques techniques sont peu
   nombreuses, jamais accédées sans le produit, et n'ont pas de
   vie autonome. C'est typiquement de la donnée à imbriquer.

2. **Referencing**. La cardinalité peut être très élevée
   (milliers d'acheteurs). Les utilisateurs existent
   indépendamment du produit. Embedder ferait gonfler le
   document produit dangereusement.

3. **Embedding**. Une adresse principale est unique par
   utilisateur, lue avec l'utilisateur, simple à gérer dans le
   même document.

4. **Approche hybride : duplication contrôlée**. On embedde un
   snapshot des produits dans la commande (nom, prix au moment
   de l'achat, référence) tout en gardant l'ID produit. La
   commande reste cohérente même si le produit change ensuite,
   tout en permettant de retrouver le produit complet via son
   ID si besoin.

### Les patterns de modélisation MongoDB

Avez-vous remarqué comment les patrons de design en POO
(Singleton, Factory, Observer) émergent face à des problèmes
récurrents ? MongoDB a développé son propre catalogue de
patterns, fruit de l'expérience accumulée par la communauté.
Voici les plus utiles à connaître.

**Le pattern Bucket**. Quand vous avez beaucoup d'enregistrements
de même nature mais petits (mesures de capteur, événements de
log), les regrouper par paquets (un document par heure, par jour)
plutôt qu'un document par enregistrement réduit drastiquement le
nombre de documents.

```json
{
  "_id": "ObjectId(...)",
  "sensor_id": "S-001",
  "hour": "2026-01-15T14:00:00Z",
  "measurements": [
    { "ts": "14:00:01", "value": 23.4 },
    { "ts": "14:00:02", "value": 23.5 }
  ],
  "count": 3600,
  "avg": 23.45
}
```

**Le pattern Computed**. Plutôt que recalculer des agrégats à
chaque lecture (somme des notes d'un produit, nombre de
commentaires), on les stocke dans le document parent et on les
maintient à chaque écriture. Trade-off : un peu de cohérence
applicative contre beaucoup de performance.

**Le pattern Schema Versioning**. Comme un schéma peut évoluer,
chaque document porte un champ `schema_version`. Le code
applicatif sait alors traiter différemment les anciens et
nouveaux documents pendant la migration.

```json
{
  "_id": "ObjectId(...)",
  "schema_version": 2,
  "full_name": "Marie Dupont"
}
```

**Le pattern Outlier**. Pour gérer les cas atypiques (un livre
qui aurait 10 000 commentaires alors que la moyenne est de 5), on
marque le document parent avec un flag et on déporte les données
débordantes dans une collection séparée.

**Le pattern Extended Reference**. Au lieu de stocker une simple
référence (ID), on dénormalise quelques champs souvent lus :
l'ID **et** le nom de l'auteur, par exemple. Lecture plus rapide,
au prix d'une duplication contrôlée.

#### Exemple pratique {id="exemple-pattern-computed"}

Voici l'application du pattern Computed sur un produit :

```json
{
  "_id": "P-1234",
  "name": "Casque audio sans fil",
  "price": 89.99,
  "reviews_summary": {
    "count": 247,
    "average_rating": 4.3,
    "last_updated": "2026-01-15T10:00:00Z"
  }
}
```

Quand un nouvel avis arrive, on insère le document d'avis **et**
on met à jour `reviews_summary`. Lecture d'une fiche produit : un
seul document, aucun calcul à la volée.

### La conception orientée requêtes

Vous l'avez peut-être senti : en MongoDB, on ne modélise pas les
**données** au sens abstrait, on modélise les **accès**. C'est un
changement de mentalité radical par rapport au relationnel. En
SQL, on normalise d'abord puis on optimise les requêtes. En
NoSQL, on liste les requêtes d'abord puis on modélise pour les
servir au mieux.

La démarche se déroule en trois temps :

<procedure title="Démarche query-driven design">
<step>
<b>Lister les opérations applicatives</b>. Qu'est-ce que
l'application doit afficher, mettre à jour, rechercher ? Faites
l'inventaire exhaustif.
</step>
<step>
<b>Identifier les patterns d'accès</b>. Quelle fréquence, quelle
volumétrie, quels critères de filtre ? Quels accès sont chauds,
quels accès sont rares ?
</step>
<step>
<b>Concevoir les documents</b> pour servir chaque pattern avec
le minimum d'opérations. Accepter la duplication contrôlée
lorsqu'elle améliore significativement la performance.
</step>
</procedure>

Une même donnée métier peut donner naissance à plusieurs
collections de présentation différentes (dénormalisation
maîtrisée). Le coût est la cohérence applicative, le bénéfice est
la performance.

#### Exemple pratique {id="exemple-query-driven"}

Pour un site de cinéma, listons d'abord les requêtes :

- Afficher la fiche d'un film (titre, casting, séances)
- Lister les films à l'affiche dans une ville donnée
- Lister les séances d'un cinéma sur une journée
- Permettre la réservation d'un siège

À partir de cette liste, on peut concevoir des collections
optimisées :

- `movies` : un document par film avec casting embarqué
- `showings_by_city` : un document par ville/jour, listant les
  séances du jour avec film et cinéma dénormalisés
- `showings_by_theater` : autre vue par cinéma/jour pour le
  planning interne
- `reservations` : un document par réservation

La duplication est volontaire. Chaque collection sert une vue
métier précise, optimalement.

## Exercice final

Vous concevez la base de données d'une plateforme de podcasts en
MongoDB. L'application doit permettre :

- D'afficher la page d'un podcast avec sa description, sa liste
  d'épisodes (titres et durées) et la photo de l'animateur
- D'afficher la page d'un épisode avec son audio, sa description,
  le nombre d'écoutes et les commentaires (potentiellement
  nombreux)
- De rechercher les podcasts d'un animateur donné
- Pour chaque utilisateur, conserver la liste des podcasts qu'il
  suit et l'avancement dans chaque épisode

Proposez le schéma des collections MongoDB nécessaires. Justifiez
pour chaque relation votre choix entre embedding et referencing.
Donnez un exemple de document pour deux des collections.

### Correction exercice final {collapsible="true"}

**Analyse des accès** :

- Page podcast : un podcast + liste épisodes (légère) + animateur
- Page épisode : un épisode complet + commentaires (lourd) + réf
  au podcast
- Recherche par animateur : liste des podcasts filtrée
- Suivis utilisateur : liste de podcasts suivis + progression

**Schéma proposé** :

```mermaid
graph TD
    P[(podcasts)]
    P --> H[host embarqué<br/>id + nom + photo]
    P --> E[episodes summary<br/>id + titre + durée]
    EP[(episodes)]
    EP --> PR[podcast_id<br/>référence]
    EP --> CC[comments_count<br/>computed]
    CM[(comments)]
    CM --> EPR[episode_id<br/>référence]
    U[(users)]
    U --> F[follows<br/>podcast_id + last_episode]
    U --> PRG[progress<br/>episode_id + position]
```

**Collection podcasts** : embedding de l'animateur (extended
reference : id, nom, photo) car affiché sur chaque page de
podcast et change rarement. Embedding d'un résumé des épisodes
(id, titre, durée) pour servir la page podcast en une lecture.

**Collection episodes** : référence vers le podcast (un épisode
est un document à part car potentiellement nombreux et porteur de
contenu lourd). Champ `comments_count` calculé (pattern Computed)
pour éviter de compter les commentaires à chaque lecture.

**Collection comments** : documents séparés car nombre
potentiellement très élevé (limite 16 Mo) et accédés
indépendamment de l'épisode parfois (modération, signalement).

**Collection users** : embedding des suivis et de la progression.
Ces données sont propres à l'utilisateur, toujours lues avec son
profil, et de taille bornée.

**Exemples de documents** :

```json
// podcasts
{
  "_id": "ObjectId(pod_42)",
  "title": "Histoires de code",
  "description": "Le podcast des développeurs",
  "host": {
    "host_id": "ObjectId(h_3)",
    "name": "Léa Martin",
    "photo_url": "/photos/lea.jpg"
  },
  "episodes_summary": [
    { "ep_id": "ep_1", "title": "Git", "duration": 1840 },
    { "ep_id": "ep_2", "title": "Tests", "duration": 2100 }
  ],
  "episodes_count": 2
}
```

```json
// users
{
  "_id": "ObjectId(user_99)",
  "name": "Pierre Durand",
  "email": "pierre@example.fr",
  "follows": [
    { "podcast_id": "ObjectId(pod_42)", "since": "2026-01-10" }
  ],
  "progress": [
    {
      "episode_id": "ObjectId(ep_1)",
      "position_seconds": 920,
      "completed": false
    }
  ]
}
```

<note>
Bonne pratique d'anticipation : si un podcast finit par avoir des
centaines d'épisodes, le tableau episodes_summary deviendra
lourd. On pourrait alors appliquer le pattern Outlier ou paginer
côté application pour ne charger qu'une page d'épisodes à la
fois.
</note>

## Conclusion de la partie

Vous savez désormais penser **document** plutôt que **table**.
Vous avez vu comment l'embedding et le referencing ne sont pas
deux options interchangeables mais deux outils complémentaires, à
choisir selon des critères précis : fréquence d'accès, taille,
cardinalité, indépendance, fréquence de mise à jour. Vous
connaissez les principaux patterns MongoDB qui codifient
l'expérience accumulée par la communauté : Bucket, Computed,
Schema Versioning, Outlier, Extended Reference.

Surtout, vous avez intégré le changement de paradigme essentiel :
en NoSQL document, on conçoit en partant des requêtes, pas des
relations. Dans la partie suivante, vous découvrirez une famille
encore plus radicalement différente : les bases orientées graphe,
où les relations elles-mêmes deviennent des citoyennes de
première classe.

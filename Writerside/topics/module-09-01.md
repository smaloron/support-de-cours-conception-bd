# Pourquoi le NoSQL et les grandes familles

## Introduction

Vous avez peut-être déjà entendu parler de MongoDB, Redis ou
Cassandra dans un article technique ou lors d'un entretien. Ces
noms reviennent partout, mais derrière ces marques se cachent en
réalité des familles entières de bases de données, chacune avec
sa philosophie propre. Comprendre cette diversité est la première
étape pour devenir un concepteur capable de choisir la bonne
technologie au bon moment.

Pensez à votre frigo. Les œufs vont dans une boîte, le lait sur
une étagère, les surgelés au congélateur, les épices dans un
placard à part. Chaque aliment a sa zone optimale. Une base de
données, c'est pareil : à chaque type de données et à chaque type
de requête correspond une organisation idéale. Dans cette
première partie, vous allez comprendre pourquoi le relationnel
seul ne suffit plus aujourd'hui, et quelles sont les grandes
familles qui le complètent.

### Les limites du relationnel et la naissance du NoSQL

Avez-vous déjà ouvert un journal d'il y a cinquante ans ? Vous
verriez que le format papier n'a presque pas changé. Imaginez
maintenant qu'on demande à ce même journal de servir trois
milliards de lecteurs simultanément, en temps réel, à travers le
monde. Impossible avec une presse à imprimer classique. Voilà
exactement la situation qu'a vécue le modèle relationnel face à
l'explosion du Web 2.0.

Trois pressions majeures ont fait émerger le mouvement NoSQL.

La première est le **volume**. Les géants du Web ont rapidement
atteint des volumes de données qui ne tenaient plus sur une seule
machine, même très puissante. Or les bases relationnelles
classiques sont conçues pour la scalabilité verticale :
augmenter la puissance d'un seul serveur. Au-delà d'un certain
seuil, cela devient hors de prix. Les bases NoSQL ont été pensées
dès leur conception pour la scalabilité horizontale, c'est-à-dire
la distribution des données sur de nombreuses machines bon marché.

La deuxième est la **variété**. Toutes les données ne s'expriment
pas naturellement sous forme de tableaux. Un profil utilisateur
peut contenir des champs très variables d'une personne à l'autre.
Un graphe social se modélise mal en SQL. Des documents JSON
hétérogènes ne tiennent pas bien dans des colonnes fixes.

La troisième est la **vélocité** : la capacité à modifier le
schéma sans interrompre le service, à absorber des pics de trafic
massifs, à servir des requêtes en quelques millisecondes.

Le NoSQL n'a pas tué le SQL. Il l'a complété. La plupart des
systèmes modernes utilisent les deux, chacun pour ce qu'il fait
le mieux.

```mermaid
graph TD
    REL[Modèle relationnel<br/>années 70]
    REL --> F1[Scalabilité verticale]
    REL --> F2[Schéma rigide]
    REL --> F3[ACID strict]
    WEB[Web moderne<br/>années 2000]
    WEB --> N1[Volume massif]
    WEB --> N2[Variété de données]
    WEB --> N3[Vélocité]
    N1 --> NSQ[Émergence NoSQL]
    N2 --> NSQ
    N3 --> NSQ
```

#### Exemple pratique {id="exemple-pratique-limites-sql"}

Imaginons un site de e-commerce qui veut stocker les paniers
d'achat de ses visiteurs anonymes. Chaque panier doit être lu et
mis à jour à chaque clic, pour des dizaines de milliers de
visiteurs simultanés.

En relationnel pur, on créerait des tables `cart`, `cart_item`,
des jointures, des index, et chaque lecture déclencherait
plusieurs requêtes SQL. À grande échelle, la latence devient
problématique.

Dans Redis (clé-valeur en mémoire), on stocke simplement :

```
SET cart:user-1234 '{"items":[{"id":"P1","qty":2}]}'
GET cart:user-1234
```

Une seule opération, en mémoire, en quelques microsecondes. Le
choix technologique transforme radicalement les performances.

#### Exercice 1

Vous êtes consulté pour une application de chat en temps réel
qui doit conserver l'historique des messages des sept derniers
jours, accessible instantanément, pour plusieurs millions
d'utilisateurs. Listez trois caractéristiques techniques de
cette application qui suggèrent qu'une base relationnelle seule
ne sera pas idéale.

##### Correction exercice 1 {collapsible="true"}

Trois caractéristiques rendent le relationnel seul peu adapté :

1. **Volume élevé** : plusieurs millions d'utilisateurs
   génèrent un flux de messages massif. La scalabilité
   horizontale est nécessaire, ce que le relationnel gère
   moins naturellement.

2. **Latence faible exigée** : "instantanément" suppose des
   temps de réponse de l'ordre de quelques millisecondes. Les
   bases en mémoire (Redis) ou les bases distribuées comme
   Cassandra sont mieux taillées pour ce besoin.

3. **Écriture intensive avec données temporaires** :
   l'historique étant limité à sept jours, la donnée est
   éphémère. Une base avec expiration automatique (TTL)
   comme Redis supprime mécaniquement les vieilles données
   sans script de purge.

Une architecture polyglotte serait pertinente : Redis pour
l'accès rapide aux messages récents, et éventuellement
PostgreSQL pour l'archivage à long terme des conversations
importantes.

### Le théorème CAP et la philosophie BASE

Avez-vous déjà essayé d'organiser une réunion avec dix personnes
dispersées dans plusieurs pays ? Soit vous attendez que tout le
monde soit disponible (cohérence), soit vous commencez sans tout
le monde (disponibilité). Vous ne pouvez pas avoir les deux
parfaitement. Le théorème CAP énonce une vérité similaire pour
les bases distribuées.

Énoncé par Eric Brewer en 2000, le théorème CAP affirme qu'un
système distribué ne peut garantir simultanément que deux des
trois propriétés suivantes :

```mermaid
graph TD
    A[Théorème CAP]
    A --> C[Consistency<br/>Cohérence]
    A --> AV[Availability<br/>Disponibilité]
    A --> P[Partition tolerance<br/>Tolérance<br/>au partitionnement]
    C -.->|incompatible avec| AV
```

- **Consistency (Cohérence)** : tous les nœuds voient les mêmes
  données au même moment
- **Availability (Disponibilité)** : chaque requête reçoit une
  réponse, succès ou échec
- **Partition tolerance (Tolérance au partitionnement)** : le
  système continue de fonctionner malgré des ruptures réseau
  entre nœuds

En pratique, la tolérance au partitionnement n'est pas
optionnelle dans un système distribué : les pannes réseau
arrivent. On choisit donc entre cohérence et disponibilité.

Les bases relationnelles suivent les propriétés **ACID** :
Atomicité, Cohérence, Isolation, Durabilité. Tout est garanti,
même au prix de la disponibilité.

Les bases NoSQL adoptent souvent les propriétés **BASE** :
Basically Available, Soft state, Eventually consistent. La
cohérence n'est pas immédiate mais finit par s'établir. Cela
permet une disponibilité maximale.

```mermaid
graph LR
    A[ACID]
    A --> A1[Strict]
    A --> A2[Fiabilité]
    A --> A3[Relationnel]
    B[BASE]
    B --> B1[Souple]
    B --> B2[Disponibilité]
    B --> B3[NoSQL]
```

Ce n'est pas qu'une question technique : c'est un choix
fondamental d'architecture. Un système bancaire ne peut tolérer
qu'un même euro soit dépensé deux fois (ACID requis). Un fil
d'actualité peut tolérer qu'un like apparaisse une seconde plus
tard sur un autre serveur (BASE acceptable).

#### Exercice 2

Pour chacun des cas suivants, indiquez si une approche ACID
stricte ou une approche BASE serait plus appropriée, et
justifiez en une phrase.

1. Système de paiement en ligne
2. Compteur de vues sur une vidéo populaire
3. Réservation de places d'avion
4. Liste des "personnes qui aiment" un post sur un réseau social

##### Correction exercice 2 {collapsible="true"}

1. **Paiement en ligne** : ACID strict. Une transaction
   financière ne peut être partiellement validée. La cohérence
   immédiate est non négociable.

2. **Compteur de vues** : BASE. Un décalage de quelques
   secondes ou un comptage légèrement approximatif est sans
   conséquence. La disponibilité prime.

3. **Réservation de places d'avion** : ACID. Vendre deux fois
   la même place créerait un problème juridique et commercial
   majeur.

4. **Personnes qui aiment un post** : BASE. L'ordre exact des
   likes ou un décalage de quelques secondes n'a pas
   d'importance fonctionnelle.

### Les quatre grandes familles NoSQL

Maintenant que vous comprenez le pourquoi du NoSQL, découvrons
le comment. Quatre grandes familles couvrent l'essentiel des
besoins. Chacune répond à une logique de stockage et d'accès
spécifique.

```mermaid
graph TD
    NS[Bases NoSQL]
    NS --> D[Document]
    NS --> KV[Clé-Valeur]
    NS --> CL[Colonnes larges]
    NS --> G[Graphe]
    D --> D1[MongoDB]
    D --> D2[CouchDB]
    D --> D3[Firestore]
    KV --> KV1[Redis]
    KV --> KV2[DynamoDB]
    KV --> KV3[Memcached]
    CL --> CL1[Cassandra]
    CL --> CL2[HBase]
    CL --> CL3[ScyllaDB]
    G --> G1[Neo4j]
    G --> G2[ArangoDB]
    G --> G3[Neptune]
```

**Documents** : on stocke des objets structurés, généralement en
JSON ou BSON, regroupant toutes les informations liées à une
entité métier. C'est la famille la plus polyvalente, idéale pour
des données semi-structurées. MongoDB en est le représentant le
plus connu.

**Clé-valeur** : la base est un immense dictionnaire. À chaque
clé correspond une valeur, qui peut être n'importe quoi : une
chaîne, un nombre, un objet sérialisé. Accès en O(1), latence
ultra-faible. Idéal pour le cache, les sessions, les compteurs.
Redis est la référence.

**Colonnes larges** : organisation en familles de colonnes,
optimisée pour des écritures massives et des lectures sur des
plages de clés. Cassandra et HBase sont conçues pour des volumes
extrêmes répartis sur des centaines de serveurs.

**Graphe** : tout est nœud et relation. Modélisation et requête
orientées connexions entre entités. Performance constante quel
que soit le nombre de sauts à effectuer dans le graphe. Neo4j
domine ce segment.

Comparons-les sur les axes essentiels :

| Famille    | Modèle     | Requêtage      | Scalabilité  | Cas typique       |
|------------|------------|----------------|--------------|-------------------|
| Document   | JSON       | Riche          | Horizontale  | CMS, catalogue    |
| Clé-valeur | K vers V   | Simple         | Excellente   | Cache, sessions   |
| Colonnes   | Tabulaire  | Limité         | Massive      | Time-series, logs |
| Graphe     | Nœuds/rel  | Cypher/Gremlin | Limitée      | Recommandations   |

#### Exercice 3

Associez chaque besoin à la famille NoSQL la plus appropriée
parmi : document, clé-valeur, colonnes larges, graphe.

1. Stocker l'arbre généalogique d'utilisateurs
2. Mémoriser le panier d'achat de visiteurs anonymes
3. Cataloguer des articles de blog avec leurs commentaires
4. Enregistrer des millions de mesures de capteurs IoT par
   seconde

##### Correction exercice 3 {collapsible="true"}

1. **Arbre généalogique** : graphe. Les relations
   parent/enfant, conjoint, frère/sœur sont l'essence même du
   problème. Neo4j permettrait des requêtes comme "tous les
   cousins au troisième degré" en quelques millisecondes.

2. **Panier d'achat anonyme** : clé-valeur. Une session
   utilisateur égale une clé. Le panier complet peut être
   stocké en valeur. Redis avec expiration automatique est
   parfait.

3. **Articles de blog avec commentaires** : document. Un
   article et ses commentaires forment un agrégat naturel,
   souvent lu en une seule requête. MongoDB est tout indiqué.

4. **Mesures de capteurs IoT** : colonnes larges. Volume
   massif, écritures intensives, lectures par plages
   temporelles. Cassandra est typiquement conçue pour cela.

## Exercice final

Vous travaillez chez une startup qui développe une plateforme de
recommandation de films. L'équipe technique doit choisir ses
bases de données. Voici les besoins identifiés :

- Cataloguer 500 000 films avec leurs métadonnées riches
  (acteurs, genres, synopsis, notes par pays)
- Gérer les sessions de 2 millions d'utilisateurs avec leurs
  préférences en cours
- Stocker un graphe d'amitiés entre utilisateurs pour proposer
  "ce qu'ont aimé vos amis"
- Conserver l'historique des visionnages pour des analyses
  futures (1 milliard d'événements par mois)

Proposez une architecture polyglotte en justifiant le choix de
chaque base de données. Schématisez votre proposition.

### Correction exercice final {collapsible="true"}

Voici une architecture polyglotte cohérente avec les besoins
exprimés.

```mermaid
graph TD
    APP[Application]
    APP --> MDB[(MongoDB<br/>Catalogue films)]
    APP --> RD[(Redis<br/>Sessions)]
    APP --> N4J[(Neo4j<br/>Graphe amitiés)]
    APP --> CAS[(Cassandra<br/>Historique<br/>visionnages)]
    MDB --> M1[500K films<br/>JSON riche]
    RD --> R1[2M sessions<br/>TTL automatique]
    N4J --> N1[Amitiés<br/>recommandations]
    CAS --> C1[1Md events/mois<br/>time-series]
```

**Catalogue de films vers MongoDB (document)**. Un film est un
agrégat naturel : titre, synopsis, acteurs, genres, notes par
pays. Les attributs varient d'un film à l'autre. Une lecture
égale un document complet, sans jointures.

**Sessions utilisateur vers Redis (clé-valeur)**. Accès par
identifiant de session, lecture/écriture très fréquente, durée
de vie limitée. Redis offre des temps de réponse en
microsecondes et un TTL natif.

**Graphe d'amitiés vers Neo4j (graphe)**. Les recommandations
sociales impliquent des requêtes du type "amis d'amis qui ont
aimé X". En SQL, cela demande de nombreuses jointures
récursives. En Cypher, c'est une requête simple et rapide.

**Historique des visionnages vers Cassandra (colonnes larges)**.
Un milliard d'événements par mois suppose 400 écritures par
seconde en moyenne, beaucoup plus en pic. Cassandra absorbe
ces volumes avec une scalabilité horizontale linéaire.

<tip>
Bonne pratique transverse : prévoir un mécanisme de
synchronisation entre les bases. Par exemple, lorsqu'un
utilisateur visionne un film, l'événement va dans Cassandra et
déclenche une mise à jour de son profil dans MongoDB. Les
architectures event-driven (Kafka, RabbitMQ) servent souvent à
orchestrer ces flux.
</tip>

## Conclusion de la partie

Vous avez maintenant les fondations conceptuelles pour aborder
le monde NoSQL avec recul. Vous avez vu pourquoi le relationnel
seul ne suffisait plus pour certaines classes d'applications,
quels compromis impose le théorème CAP, et comment les quatre
grandes familles NoSQL se partagent les usages. Cette vision
d'ensemble vous permettra désormais d'évaluer un besoin et
d'orienter la discussion technique vers la bonne famille de
solutions, avant même d'écrire la moindre ligne de code.

Dans les prochaines parties, vous allez plonger concrètement
dans chacune de ces familles, en commençant par celle que vous
rencontrerez le plus souvent en pratique : les bases orientées
document.

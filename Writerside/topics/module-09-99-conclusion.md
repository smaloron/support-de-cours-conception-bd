# Conclusion et auto-évaluation

## Récapitulatif du module

Vous voilà au bout d'un voyage qui a redessiné votre carte
mentale des bases de données. Vous saviez modéliser en
relationnel ; vous savez désormais qu'il existe tout un continent
au-delà, peuplé de modèles aux logiques très différentes,
chacun excellant dans son domaine.

Reprenons ensemble ce que vous avez acquis :

- Vous savez **pourquoi le NoSQL est apparu** : volumes,
  variété et vélocité ont dépassé ce que le relationnel
  classique pouvait absorber à coût raisonnable. Vous connaissez
  le **théorème CAP** et savez que les bases NoSQL font des choix
  explicites entre consistance, disponibilité et tolérance au
  partitionnement. Vous distinguez les propriétés **ACID** et
  **BASE**, et comprenez pourquoi BASE convient à de larges
  domaines applicatifs.
- Vous identifiez les **quatre grandes familles NoSQL** :
  document, clé-valeur, colonnes larges, graphe. Vous savez
  reconnaître à quel type de problème chacune répond.
- Vous savez modéliser en **MongoDB** : penser document, choisir
  entre **embedding et referencing** selon des critères clairs
  (fréquence, taille, cardinalité, indépendance, mises à jour),
  appliquer les **patterns** Bucket, Computed, Schema
  Versioning, Outlier, Extended Reference, et concevoir en
  partant des requêtes plutôt que des entités.
- Vous savez modéliser en **Neo4j** : nœuds, relations
  orientées, propriétés, et écrire des requêtes Cypher dont la
  syntaxe imite le dessin du graphe. Vous reconnaissez les cas
  d'usage typiques (réseaux sociaux, recommandations, fraude) et
  savez convertir un MCD en modèle graphe.
- Vous connaissez les principes de **Redis** (clé-valeur,
  vitesse, TTL natif) et de **Cassandra** (partitions, écritures
  massives, design "une table par requête").
- Vous disposez d'une **grille de décision SQL/NoSQL** et
  comprenez la philosophie de **polyglot persistence** : sur un
  projet sérieux, combiner plusieurs bases est souvent la
  meilleure architecture.

Reprenez les objectifs annoncés en introduction et vérifiez
mentalement que vous les cochez tous. Si l'un d'eux reste flou,
n'hésitez pas à revenir sur la partie concernée avant de passer
à l'auto-évaluation.

## Auto-évaluation : QCM

Cinq questions à choix unique pour valider votre compréhension.
Notez vos réponses sur papier puis dépliez les corrections.

### Question 1

Une banque conçoit son système de gestion des virements
internationaux. Quelle propriété est **indispensable** ?

- A. La haute disponibilité même en cas de partition réseau
- B. Le schéma flexible pour absorber de nouveaux types de
  transactions
- C. La consistance forte et les transactions ACID
- D. La capacité de stocker des téraoctets en distribué

### Question 2

Dans MongoDB, vous modélisez une plateforme de cours en ligne. Un
**module** appartient à un seul **cours**, contient en moyenne 8
**leçons**, et est toujours consulté avec son cours parent.
Quelle stratégie est la plus adaptée ?

- A. Embedding du module et de ses leçons dans le document cours
- B. Document module séparé, référencé par le cours
- C. Document leçon séparé, référencé par le module séparé
- D. Stockage des leçons dans Redis pour la vitesse

### Question 3

Vous devez détecter des fraudes en analysant des comptes qui
partagent adresses et téléphones via des relations en chaîne.
Quelle base est la plus adaptée ?

- A. PostgreSQL avec requêtes récursives CTE
- B. MongoDB avec $lookup
- C. Cassandra avec une table par requête
- D. Neo4j avec parcours Cypher

### Question 4

Vous stockez des sessions utilisateur expirant après 30 minutes
d'inactivité pour 200 000 utilisateurs connectés. Quelle solution
est la plus naturelle ?

- A. Une table PostgreSQL avec colonne expire_at et job de
  nettoyage
- B. Redis avec EXPIRE sur chaque clé de session
- C. MongoDB avec TTL Index sur le champ date
- D. Cassandra avec TTL sur les colonnes

### Question 5

En Cassandra, quel principe **gouverne la modélisation** d'une
table ?

- A. Normalisation pour éviter la duplication
- B. Embedding maximal pour réduire les jointures
- C. Une table conçue pour servir une requête prévue
- D. Un schéma générique adaptable à toute requête future

### Corrections du QCM {collapsible="true"}

**Question 1 : réponse C**

Les virements bancaires exigent des **transactions ACID** : une
opération doit débiter d'un côté et créditer de l'autre, ou
échouer entièrement. La consistance forte est non négociable
dans ce domaine. PostgreSQL ou un équivalent relationnel s'impose.
La haute disponibilité (A) est désirable mais secondaire ; un
schéma flexible (B) n'est pas requis ; les volumes (D) ne sont
généralement pas critiques pour un seul établissement.

**Question 2 : réponse A**

Le module est **toujours lu avec son cours**, il **appartient à un
seul cours** (cardinalité 1:N stricte), il contient un **nombre
borné** de leçons. Tous les critères d'embedding sont réunis. Une
seule lecture du cours suffit à afficher tout le contenu.
Référencer (B, C) multiplierait inutilement les requêtes. Redis
(D) ne stocke pas des contenus complexes durables.

**Question 3 : réponse D**

Détection de fraudes via relations en chaîne = **parcours de
graphe** = Neo4j. Les requêtes Cypher expriment naturellement
"trouver tous les comptes reliés par X sauts à un compte
suspect". PostgreSQL avec CTE (A) est techniquement possible mais
lent et peu lisible au-delà de 3 niveaux. MongoDB (B) et Cassandra
(C) ne sont pas conçus pour les traversées profondes.

**Question 4 : réponse B**

Redis est **spécialisé** pour les données volatiles avec
expiration native. La commande `EXPIRE cle 1800` configure un TTL
de 30 minutes, renouvelable à chaque activité. La performance et
la simplicité sont imbattables pour ce cas. PostgreSQL (A) demande
un job externe lourd. MongoDB TTL Index (C) fonctionne mais avec
un délai non garanti à la seconde près et un coût de stockage
plus élevé que Redis pour ce volume. Cassandra (D) est
surdimensionnée pour des sessions volatiles.

**Question 5 : réponse C**

En Cassandra, on conçoit **une table par requête prévue**, en
choisissant la clé de partition selon le critère de recherche
principal et la clé de clustering selon l'ordre voulu. La
duplication entre tables est assumée et bénéfique. La
normalisation (A) ne s'applique pas. L'embedding (B) est un
concept document, pas Cassandra. Un schéma générique (D) est
incompatible avec le moteur de Cassandra qui exige des accès par
clé connue.

## Auto-évaluation : questions ouvertes

Trois questions de synthèse. Rédigez vos réponses en quelques
phrases sur papier avant de regarder la correction.

### Question A

Expliquez en vos propres mots la différence entre **ACID** et
**BASE**, et donnez un exemple concret où chaque approche est
préférable.

### Question B

Un développeur affirme : "MongoDB c'est juste plus simple, on peut
tout mettre dans un seul document". Que lui répondez-vous ?
Donnez au moins trois critères qui doivent pousser à séparer en
plusieurs documents (referencing).

### Question C

Qu'est-ce que la **polyglot persistence** ? Donnez un exemple
d'architecture pour une plateforme de streaming vidéo et
justifiez chaque choix de base.

### Corrections des questions ouvertes {collapsible="true"}

**Réponse A** :

**ACID** (Atomicity, Consistency, Isolation, Durability) garantit
qu'une transaction multi-opérations est soit totalement appliquée,
soit totalement annulée, sans état intermédiaire visible. C'est le
modèle des bases relationnelles classiques. **BASE** (Basically
Available, Soft state, Eventually consistent) accepte des états
intermédiaires temporaires : une donnée peut être différemment
visible selon les nœuds pendant quelques millisecondes, mais
finira par converger. C'est le modèle de nombreuses bases NoSQL
distribuées.

*Exemple ACID préférable* : un virement bancaire. On ne peut pas
tolérer un état où l'argent a été débité d'un côté mais pas
crédité de l'autre.

*Exemple BASE préférable* : un compteur de likes sur un réseau
social. Si vous voyez 1247 likes et un autre utilisateur en voit
1248 pendant 200 ms avant convergence, l'impact métier est nul,
et la performance globale est très supérieure.

**Réponse B** :

Mettre "tout dans un document" est une erreur classique. Trois
critères poussent à séparer :

1. **Cardinalité non bornée** : si un document peut contenir des
   centaines voire milliers d'éléments imbriqués, la taille
   explose et les performances s'effondrent. Exemple : embarquer
   tous les commentaires d'un article populaire.
2. **Donnée partagée et indépendante** : une entité référencée
   par plusieurs documents avec une vie propre doit être séparée.
   Exemple : un auteur dont le profil change ; le dupliquer
   partout impose une mise à jour massive à chaque modification.
3. **Fréquence de mise à jour décorrélée** : si la donnée
   imbriquée évolue beaucoup plus vite (ou plus lentement) que
   son parent, on paie un coût d'écriture inutile. Exemple : la
   localisation GPS d'un livreur change toutes les secondes ; la
   garder dans le document "livreur" forcerait une réécriture du
   document complet à chaque pulsation.

À ces trois critères s'ajoutent : les besoins de requêtes
indépendantes sur la sous-entité (alors un document séparé permet
des index dédiés) et la limite physique de 16 Mo par document
imposée par MongoDB.

**Réponse C** :

La **polyglot persistence** est la pratique consistant à utiliser
**plusieurs bases de données de natures différentes** dans une
même application, chacune affectée au sous-domaine où elle
excelle. C'est l'aveu pragmatique qu'aucun SGBD n'est optimal pour
tous les besoins d'une application moderne complexe.

*Architecture pour une plateforme de streaming vidéo* :

- **PostgreSQL** : utilisateurs, abonnements, paiements,
  facturation. Domaine transactionnel critique avec contraintes
  fortes et besoins de cohérence.
- **MongoDB** : catalogue de contenus (films, séries, épisodes)
  avec métadonnées riches et hétérogènes (casting, genres,
  bandes-annonces, sous-titres multiples). Schéma flexible et
  documents structurés naturellement.
- **Redis** : sessions utilisateur, cache des pages les plus
  consultées, classements en temps réel ("top 10 cette semaine"),
  files de notifications. Volatilité et vitesse extrême.
- **Cassandra** : historique de visionnage de chaque utilisateur,
  événements de lecture (play, pause, seek) pour analytics.
  Écritures massives et continues, lectures par utilisateur.
- **Neo4j** : moteur de recommandations basé sur les similarités
  entre utilisateurs et contenus. Traversées de graphe rapides
  pour "les abonnés qui ont aimé X ont aussi aimé Y".

Le prix à payer : 5 systèmes à maintenir, monitorer, sauvegarder,
sécuriser, et une équipe qui doit maîtriser plusieurs paradigmes.
Le bénéfice : chaque sous-domaine fonctionne dans son cadre
optimal, ce qui était impossible avec un seul SGBD.

## Pour aller plus loin

Si ce module a éveillé votre curiosité, voici des ressources pour
approfondir.

**Formations en ligne gratuites** :

- **MongoDB University** : parcours complet "M001 MongoDB Basics"
  et "M320 Data Modeling", avec exercices pratiques et
  certification
- **Neo4j GraphAcademy** : "Neo4j Fundamentals" et "Cypher
  Fundamentals", excellents pour s'approprier la syntaxe et les
  cas d'usage
- **DataStax Academy** pour Cassandra : cours gratuits avec
  environnements pratiques en ligne

**Livres de référence** :

- *Designing Data-Intensive Applications* de Martin Kleppmann.
  Considéré comme la référence sur les architectures de données
  modernes. Lecture exigeante mais transformatrice.
- *NoSQL Distilled* de Pramod Sadalage et Martin Fowler. Plus
  accessible, vue d'ensemble pédagogique des familles NoSQL.
- *Seven Databases in Seven Weeks* de Eric Redmond et Jim Wilson.
  Tour pratique de 7 SGBD différents pour élargir vos horizons.

**Pratique recommandée** :

- Installez MongoDB et Neo4j localement (ou utilisez les versions
  cloud gratuites MongoDB Atlas et Neo4j AuraDB)
- Reproduisez le TP BlogSphere de ce module avec des données
  fictives plus volumineuses
- Tentez de modéliser votre propre projet (école, perso) dans
  deux familles différentes et comparez

## Conseils pour la pratique professionnelle

Trois conseils en clôture, tirés de l'expérience des
développeurs ayant fait ce voyage avant vous.

**Premièrement, ne tombez pas dans la mode**. NoSQL n'est pas
"mieux" que SQL, et inversement. La majorité des projets en
entreprise restent légitimement sur PostgreSQL ou MySQL, pour
d'excellentes raisons : maturité, écosystème, compétences
disponibles. Choisir NoSQL doit être motivé par un besoin
identifié, pas par un effet d'annonce.

**Deuxièmement, modélisez sur papier avant de coder**. Aussi
flexible que soit MongoDB, un schéma mal pensé en début de projet
coûte cher à corriger en production. Posez-vous toujours les
mêmes questions : quelles sont les requêtes principales ? Quels
sont les patterns d'accès en lecture et en écriture ? Quels
volumes attendons-nous à 1 an, 3 ans ?

**Troisièmement, mesurez avant d'optimiser**. Les choix de
modélisation NoSQL ont un impact direct sur les performances.
Mais "MongoDB est rapide" est une affirmation creuse sans
mesures. Constituez un jeu de données représentatif, exécutez les
requêtes critiques, observez les temps réels. Vous éviterez les
mauvaises surprises au passage à l'échelle.

Bonne route dans le monde des données. Vous avez désormais une
boîte à outils plus complète, et surtout l'esprit critique pour
choisir le bon outil à chaque problème.

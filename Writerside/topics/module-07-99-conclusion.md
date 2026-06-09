# Conclusion du module 7

Vous voici arrivé au terme du module consacré au Modèle Physique de
Données. Vous avez parcouru un chemin important : du choix du SGBD
à la rédaction du DDL, en passant par les contraintes d'intégrité,
les comportements référentiels, l'optimisation par les index et
les vues, jusqu'aux questions opérationnelles de sauvegarde et de
migration.

Reprenons les objectifs initiaux et regardons où vous avez acquis
ces compétences :

- **Adapter un MLD aux spécificités d'un SGBD** : la partie 1 vous
  a appris à reconnaître les différences entre les principaux SGBD
  et à choisir le type le plus adapté à chaque contexte.
- **Choisir les types de données appropriés** : la partie 1
  également, complétée par les exercices et le TP qui ont
  systématiquement comparé MySQL et PostgreSQL.
- **Rédiger un script DDL complet** : la partie 2 a couvert toute
  la création de tables, les contraintes, les comportements
  référentiels et les identifiants techniques.
- **Mettre en place des index pertinents** : la partie 3 a détaillé
  les types d'index, leurs usages, leurs limites, et le TP vous a
  permis de mesurer concrètement leur impact.
- **Anticiper les enjeux transverses** : la partie 4 a abordé
  sauvegarde, migrations et versionnement, autant de sujets cruciaux
  pour la vie réelle d'une base.
- **Justifier vos choix techniques** : à travers les exercices et
  surtout le TP, vous avez appris à motiver chaque décision avec un
  vocabulaire professionnel.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : En MySQL, pour gérer correctement les emojis et
tous les caractères Unicode, quel encodage doit-on utiliser ?

A. utf8
B. ascii
C. utf8mb4
D. latin1

**Question 2** : Lequel des comportements référentiels suivants
empêche la suppression d'une ligne tant que des lignes filles y
font référence ?

A. CASCADE
B. SET NULL
C. SET DEFAULT
D. RESTRICT

**Question 3** : Pour stocker un montant monétaire avec une
précision absolue, quel type est le plus approprié ?

A. FLOAT
B. DECIMAL ou NUMERIC
C. DOUBLE
D. REAL

**Question 4** : Quelle est la commande qui permet d'analyser le
plan d'exécution d'une requête SQL ?

A. ANALYZE
B. EXPLAIN
C. DESCRIBE
D. PROFILE

**Question 5** : Dans le contexte des sauvegardes, que désigne le
RPO ?

A. Le temps maximum acceptable de reprise après incident
B. La quantité maximale de données pouvant être perdues
C. Le coût horaire d'une panne
D. Le rythme de purge des sauvegardes obsolètes

### Questions ouvertes

**Question 1** : Expliquez en quelques lignes pourquoi un index
sur une colonne booléenne est généralement peu efficace, et dans
quel cas particulier il peut tout de même être utile.

**Question 2** : Décrivez la différence entre une vue classique et
une vue matérialisée. Donnez un cas d'usage typique pour chacune.

**Question 3** : Vous découvrez sur un projet existant qu'aucun
outil de migration de schéma n'est utilisé et que les modifications
sont faites manuellement en production. Quels sont les trois
risques principaux que vous identifiez et quelle solution
proposez-vous ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**
L'encodage `utf8` de MySQL est historiquement limité à 3 octets par
caractère et ne gère pas les emojis ni certains caractères
asiatiques rares. Il faut utiliser `utf8mb4` (mb4 pour multibyte 4
octets) qui est le véritable UTF-8.

#### Réponse 2 : **D**
RESTRICT (ainsi que NO ACTION dans la plupart des cas) interdit la
suppression de la ligne parente tant qu'il existe des lignes
filles. CASCADE propage la suppression, SET NULL met les FK à
NULL, SET DEFAULT remet la valeur par défaut.

#### Réponse 3 : **B**
DECIMAL (synonyme NUMERIC selon le SGBD) stocke les nombres avec
une précision décimale exacte, indispensable pour les montants
monétaires. FLOAT, DOUBLE et REAL sont des types à virgule
flottante qui introduisent des erreurs d'arrondi inacceptables.

#### Réponse 4 : **B**
EXPLAIN affiche le plan d'exécution choisi par l'optimiseur.
EXPLAIN ANALYZE va plus loin en exécutant réellement la requête et
en mesurant les temps. DESCRIBE décrit la structure d'une table,
pas une requête.

#### Réponse 5 : **B**
RPO (Recovery Point Objective) est la quantité maximale de données
perdues acceptable. Le RTO est le temps de reprise. Bien
distinguer les deux est essentiel pour dimensionner une stratégie
de sauvegarde.

### Réponses aux questions ouvertes

#### Réponse 1
Un booléen n'a que deux valeurs (vrai/faux), donc la cardinalité
est très faible. L'index divise les lignes en seulement deux
groupes, ce qui n'apporte presque rien : le SGBD préfère souvent
un parcours complet. L'exception notable est l'index partiel sur
une valeur très minoritaire, par exemple les commandes en attente
représentant moins de 5 % du total. Un index partiel
`WHERE is_active = FALSE` peut alors être très utile pour cibler
rapidement les rares cas exceptionnels.

#### Réponse 2
Une vue classique est une requête nommée : elle ne stocke pas de
données et est recalculée à chaque appel. Une vue matérialisée
stocke physiquement le résultat de la requête sur disque et doit
être rafraîchie périodiquement, manuellement ou automatiquement.

Une vue classique est idéale pour factoriser une requête complexe
utilisée à plusieurs endroits du code, sans surcoût de stockage.
Une vue matérialisée convient à un calcul lourd (agrégation sur
des millions de lignes) que l'on n'a pas besoin de recalculer en
temps réel, par exemple un tableau de bord rafraîchi toutes les
nuits.

#### Réponse 3
Trois risques principaux :

1. **Perte de traçabilité** : sans outil de migration, on ne sait
   plus exactement quel changement a été appliqué quand, ni qui en
   est responsable.
2. **Désynchronisation entre environnements** : la base de
   développement diverge inéluctablement de la base de production,
   ce qui multiplie les bugs « ça marche chez moi ».
3. **Impossibilité de revenir en arrière** : sans script
   documenté, défaire une modification est extrêmement risqué et
   peut entraîner une perte de données.

Solution : introduire un outil de migration adapté à la stack
(Flyway, Liquibase, Doctrine, Alembic...), versionner les fichiers
dans Git, créer une migration baseline reflétant le schéma actuel,
et interdire toute modification manuelle ultérieure en production.

## Conclusion du module

### Ce que vous avez appris

Ce module vous a fait passer de la théorie à la pratique du
modèle physique. Vous avez appris à choisir un SGBD en fonction du
contexte, à adapter votre script DDL aux spécificités de MySQL et
de PostgreSQL, à manipuler les contraintes d'intégrité comme un
filet de sécurité plutôt que comme une contrainte gênante. Vous
avez compris pourquoi le choix des types, de l'encodage et des
collations conditionne la fiabilité de la base pour des années.

Vous avez aussi abordé un volet souvent négligé en formation
initiale : l'optimisation. Vous savez désormais qu'un index n'est
pas une formalité administrative mais un outil puissant à manier
avec discernement. Vous avez vu, mesures à l'appui, comment un
index bien placé peut diviser un temps de réponse par cent. Vous
avez découvert les vues et les vues matérialisées, deux briques
qui simplifient considérablement le code applicatif.

Enfin, vous êtes maintenant équipé pour aborder la production
réelle. Sauvegardes régulières et testées, migrations versionnées
dans Git, environnements de préproduction : ce sont autant de
réflexes professionnels qui vous distingueront en entreprise. La
base de données n'est plus pour vous un livrable que l'on pose une
fois pour toutes, mais un système vivant à entretenir, à faire
évoluer et à protéger.

### Aller plus loin

Pour approfondir, plusieurs pistes vous attendent. D'abord
l'analyse fine des performances : apprendre à lire un plan
d'exécution PostgreSQL ou MySQL en détail, comprendre les
statistiques de l'optimiseur, identifier les jointures lentes. Le
site Use The Index, Luke! est une mine d'or sur ce sujet.

Ensuite, les techniques avancées d'optimisation : le partitionnement
en profondeur, la réplication maître-esclave, le sharding,
l'analyse des verrous et des deadlocks. Ces sujets entrent dans
le périmètre du DBA mais sont précieux pour un développeur senior.

Enfin, l'écosystème NoSQL, que nous aborderons dans le prochain
module, et qui vous donnera une perspective complémentaire sur le
monde des bases de données modernes.

### Conseils pour la pratique professionnelle

En entreprise, votre meilleur allié sera la rigueur. Versionnez
tout : schéma, migrations, jeux de données de test. Documentez vos
choix techniques pour vos futurs collègues (et pour vous-même dans
six mois). Mesurez systématiquement avant d'optimiser, sinon vous
optimiserez ce qui n'en avait pas besoin.

N'ayez pas peur de relire votre travail à froid quelques jours
après l'avoir produit. Un schéma qui paraissait évident un mardi
peut révéler des incohérences le vendredi suivant. Sollicitez la
revue de vos pairs : ils verront des erreurs que vous ne pouvez
plus voir. Et surtout, restez curieux : les SGBD évoluent vite,
et un nouveau type ou une nouvelle fonctionnalité peut transformer
votre approche.

### Ressources complémentaires

- *Use The Index, Luke!* (sql-performance.com) : guide gratuit et
  exhaustif sur les index et la performance SQL.
- Documentation officielle PostgreSQL : https://www.postgresql.org/docs/
- Documentation officielle MySQL : https://dev.mysql.com/doc/
- Joseph Gabay, *Merise et UML pour la modélisation des systèmes
  d'information* (Dunod).
- Documentation Flyway pour les migrations :
  https://documentation.red-gate.com/fd/
- Articles modélisation et performance sur developpez.com.

### Mot de fin

Vous avez maintenant entre les mains les compétences essentielles
pour concevoir et maintenir une base relationnelle digne d'une
mise en production. C'est un grand pas. Continuez à pratiquer sur
des projets personnels, ne reculez pas devant la première
migration cassée, et n'oubliez jamais qu'une base bien conçue est
le socle silencieux mais essentiel d'une application réussie.
Bonne route.

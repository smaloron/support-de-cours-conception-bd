# Module 7 : Le Modèle Physique de Données (MPD)

## Introduction

Vous avez patiemment construit votre Modèle Conceptuel de Données,
vous l'avez méticuleusement traduit en Modèle Logique de Données, et
maintenant il est temps de passer à l'action. Le Modèle Physique de
Données, ou MPD, constitue l'étape ultime où la théorie rencontre la
réalité du Système de Gestion de Base de Données.

À ce stade, fini les abstractions élégantes. Il faut choisir un SGBD
précis, opter pour des types de données concrets, déclarer des
contraintes exécutables, et anticiper les questions de performance.
Une même structure logique peut donner naissance à plusieurs MPD
différents selon que vous travaillez avec MySQL, PostgreSQL, Oracle
ou SQLite. Chaque SGBD possède ses spécificités, ses points forts et
ses pièges. Maîtriser le MPD, c'est savoir adapter intelligemment
votre modèle à son environnement d'exécution.

Cette étape est aussi celle où s'introduit la notion d'optimisation.
Un schéma correct n'est pas forcément un schéma performant. Les
index, les types judicieusement choisis, l'organisation physique des
données : autant de leviers qui transformeront une base lente et
encombrante en une base réactive et maintenable.

Imaginez que vous construisez une maison. Le MCD, c'est le plan de
l'architecte qui dessine les pièces. Le MLD, c'est le plan de
structure qui précise les murs porteurs et les ouvertures. Le MPD,
c'est le cahier des charges du chantier : quel type de brique, quel
diamètre de tuyauterie, quelle norme électrique, comment isoler les
combles ? Vous ne construisez pas une maison en Provence comme une
maison en Bretagne. Les matériaux, les fondations, l'orientation
diffèrent. De la même façon, vous ne concevez pas un MPD pour MySQL
comme un MPD pour PostgreSQL.

Dans la vie professionnelle, le développeur passe une grande partie
de son temps à interagir avec le MPD. C'est lui qui écrit les
scripts de création de base, qui ajoute les index nécessaires, qui
analyse les requêtes lentes, qui pilote les migrations de schéma.
Comprendre le MPD, c'est sortir du statut de simple consommateur de
SQL pour devenir un véritable acteur de la performance et de la
fiabilité du système d'information.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Adapter un Modèle Logique de Données aux spécificités d'un SGBD
  cible, en particulier MySQL et PostgreSQL
- Choisir les types de données les plus appropriés selon le contenu
  à stocker et les contraintes du domaine métier
- Rédiger un script DDL complet et fonctionnel incluant tables,
  contraintes d'intégrité et comportements référentiels
- Mettre en place des index pertinents et évaluer leur impact sur
  les performances en lecture et en écriture
- Anticiper les enjeux transverses du cycle de vie d'une base :
  sauvegarde, versionnement de schéma et migrations
- Justifier vos choix techniques face à un interlocuteur, qu'il
  soit chef de projet, architecte ou membre de l'équipe métier

# Module 6 :  Le Modèle Logique de Données

## Introduction

Vous avez modélisé un domaine métier sous forme de MCD. Vos entités
sont clairement identifiées, vos associations posées, vos cardinalités
verrouillées. Et pourtant, si vous présentez ce diagramme à un
développeur ou à un administrateur de base de données, il vous
répondra probablement : « C'est joli, mais ce n'est pas exploitable
en l'état. » Pourquoi ? Parce que le MCD vit dans le monde des idées
et des concepts métier, alors que les bases de données vivent dans
celui des tables, des colonnes, des clés primaires et des clés
étrangères. Il manque un pont entre les deux mondes.

Ce pont, c'est le Modèle Logique de Données, ou MLD. Le MLD prend
votre belle modélisation conceptuelle et la traduit dans le
vocabulaire du modèle relationnel, sans pour autant s'engager sur un
SGBD particulier. Vous obtenez un schéma de tables précis, normalisé,
prêt à être implémenté demain sur MySQL, après-demain sur PostgreSQL,
et dans six mois sur Oracle si le client change d'avis. Mieux encore,
le MLD vous force à vérifier que votre modèle ne contient pas de
redondances cachées, de dépendances mal placées ou d'anomalies de
mise à jour qui transformeraient votre future application en
cauchemar de maintenance.

Au-delà de la simple transcription, le MLD est aussi un acte
d'ingénierie. C'est à ce moment que vous appliquez la normalisation,
que vous décidez de la stratégie d'héritage, que vous nommez vos
colonnes selon des conventions durables, et que vous documentez vos
contraintes d'intégrité. Un MLD soigné, c'est une base saine pour
des années. Un MLD bâclé, c'est une dette technique qui ne sera
jamais remboursée.

### Une analogie pour fixer les idées

Pensez à la construction d'une maison. L'architecte commence par un
croquis qui montre la disposition générale des pièces : un salon
ici, une cuisine là, trois chambres à l'étage. C'est votre MCD : la
vision globale, lisible par le client, sans détails techniques. Mais
on ne peut pas construire une maison avec ce croquis. Il faut alors
produire les plans d'exécution : dimensions exactes en centimètres,
emplacement des prises électriques, passage des canalisations,
réservations dans les murs porteurs. Ces plans sont indépendants des
fournisseurs : que vous achetiez vos prises chez Legrand ou chez
Schneider, le plan reste valide. C'est exactement le rôle du MLD.

Le Modèle Physique de Données, lui, correspondra au cahier de
chantier : marque précise des matériaux, références fournisseurs,
adaptations aux contraintes du terrain. Mais sans plans d'exécution
solides, le chantier déraille.

### Contexte professionnel

Dans la vie d'un Concepteur Développeur d'Applications, le MLD est
souvent l'artefact le plus partagé d'un projet. Les développeurs y
lisent la structure des données qu'ils vont manipuler. Les DBA
l'utilisent pour anticiper les performances. Les chefs de projet le
gardent comme référence durant tout le cycle de vie. Les outils
modernes (dbdiagram.io, Mermaid, MySQL Workbench, pgModeler) en
font un livrable directement intégré à la documentation technique et
versionné dans le dépôt Git du projet. Savoir produire un MLD propre,
normalisé et bien documenté est donc une compétence quotidienne, pas
un exercice scolaire.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Définir formellement le modèle relationnel et son vocabulaire
  (relation, attribut, tuple, schéma, clé primaire, clé étrangère)
- Représenter un MLD en notation textuelle conventionnelle et en
  diagramme relationnel
- Identifier et formaliser les contraintes d'intégrité d'un schéma
  (entité, référentielle, de domaine, utilisateur)
- Appliquer les formes normales jusqu'à la BCNF sur un schéma
  relationnel donné
- Justifier le choix de dénormaliser une table dans un contexte
  précis
- Appliquer des conventions de nommage cohérentes et documenter
  proprement un schéma de base de données
- Produire un MLD complet, normalisé et prêt à implémentation à
  partir d'un MCD fourni

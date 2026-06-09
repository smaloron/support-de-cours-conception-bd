# module 4 : Le Modèle Conceptuel de Données (MCD)

## Introduction

Avez-vous déjà observé un architecte avant le démarrage d'un chantier ?
Avant que la première pierre ne soit posée, il passe des semaines à
dessiner des plans détaillés. Il imagine les pièces, leurs dimensions,
les ouvertures, les flux de circulation. Et surtout, il fait valider ces
plans par le client, les bureaux d'études et l'administration. Pourquoi
tant d'efforts en amont ? Parce que modifier un plan sur papier coûte
quelques heures, alors que démolir un mur après construction coûte une
fortune.

En conception de bases de données, le Modèle Conceptuel de Données joue
exactement ce rôle. Il s'agit du plan d'architecte de votre future base.
Il décrit le "quoi" sans se préoccuper du "comment" technique. Quelles
informations devons-nous stocker ? Comment ces informations sont-elles
reliées entre elles ? Quelles contraintes métier devons-nous respecter ?

Le MCD est l'aboutissement du travail d'analyse mené jusqu'ici. Vous
avez constitué un dictionnaire de données, vous avez établi des
dépendances fonctionnelles, vous avez dressé une matrice. Tous ces
éléments vont maintenant prendre vie sous la forme d'un schéma graphique
clair, partageable et validable par toutes les parties prenantes du
projet.

Dans la vie professionnelle d'un développeur, le MCD est un document de
référence partagé entre l'équipe technique et le métier. Un bon MCD se
lit comme un texte : il raconte l'histoire des données de
l'organisation. Une responsable produit non technique doit pouvoir le
parcourir avec vous et y reconnaître son métier. Un développeur doit
pouvoir s'y référer pour comprendre la structure logique de la base
qu'il va manipuler. Et lors d'un audit, d'une reprise par une autre
équipe ou d'une migration, ce document devient un trésor inestimable.

Ce module est le coeur de votre formation à la modélisation. Il
représente la transition entre l'analyse pure et la conception
technique. À l'issue de ce module, vous saurez prendre un cahier des
charges, en extraire les concepts métier, et les traduire en un schéma
graphique correct, lisible et maintenable. Vous serez également capable
de défendre vos choix devant un jury, un client ou un chef de projet.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Maîtriser le formalisme graphique MERISE et reconnaître les éléments
  d'un MCD (entités, associations, cardinalités, identifiants)
- Identifier les entités pertinentes à partir d'un dictionnaire de
  données et d'une matrice de dépendances fonctionnelles
- Modéliser les associations entre entités, qu'elles soient binaires,
  ternaires, réflexives ou porteuses de propriétés
- Poser correctement les cardinalités en respectant les règles de
  gestion du métier
- Mettre en oeuvre les constructions avancées de MERISE 2 (identifiant
  relatif, héritage, contraintes inter-associations)
- Valider la qualité d'un MCD et présenter le résultat à un public
  technique comme à un public métier

# Module 2 : Le dictionnaire de données

## Introduction

Imaginez que l'on vous confie le pilotage d'un projet informatique pour
une chaîne de magasins. Le directeur parle de "clients fidèles", la
responsable marketing évoque les "membres du programme", l'équipe vente
mentionne les "porteurs de carte" et le service après-vente utilise le
terme "abonnés". Quatre expressions différentes, mais désignent-elles
vraiment la même chose ? Et si oui, sur quel terme allez-vous vous
appuyer pour nommer votre future table en base de données ? Si vous
lancez la modélisation sans répondre à ces questions, vous construisez
votre application sur du sable.

Le dictionnaire de données est l'outil qui empêche cette confusion.
Discret, parfois jugé fastidieux, il constitue pourtant la première
livraison sérieuse d'un projet de modélisation. Il recense, définit et
clarifie chaque information qui circulera dans le futur système. Sans
lui, chaque entité de votre Modèle Conceptuel de Données risque d'être
bâtie sur une compréhension floue, voire contradictoire selon les
interlocuteurs. Le dictionnaire est donc bien plus qu'une liste : c'est
un référentiel partagé qui aligne les vocabulaires métier et technique.

Considérons un parallèle simple avec la cuisine. Avant de préparer un
plat élaboré, un chef rassemble ses ingrédients sur le plan de travail,
vérifie leur fraîcheur, écarte ce qui est avarié, pèse les quantités
nécessaires. Sans cette mise en place méthodique, la cuisson devient un
chaos d'allers-retours et d'oublis. Le dictionnaire de données joue
exactement ce rôle dans un projet informatique : il aligne les
ingrédients du système avant que l'on n'allume le feu de la
modélisation conceptuelle.

Dans la vie professionnelle, un dictionnaire de données solide se
révèle rapidement indispensable. Il sert de pont entre les équipes
métier et techniques, fournit une trace écrite des décisions de
conception, facilite l'arrivée des nouveaux développeurs sur le projet,
et constitue la première brique de la documentation de la base de
données. Un bon dictionnaire raccourcit toutes les phases ultérieures
de la conception et diminue très significativement le coût des
modifications futures. À l'inverse, un dictionnaire bâclé ou inexistant
se paie cher, parfois pendant des années.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Définir précisément ce qu'est un dictionnaire de données et
  expliquer son rôle dans la démarche MERISE
- Extraire les données pertinentes d'un cahier des charges, d'un
  entretien métier ou d'un document existant
- Identifier et résoudre les synonymes, homonymes et doublons qui
  parasitent systématiquement un dictionnaire brut
- Construire un dictionnaire structuré comportant code mnémonique,
  désignation, type, taille, nature et règles de gestion
- Distinguer données élémentaires, calculées et concaténées, et
  justifier la conservation ou non de chacune
- Produire un dictionnaire épuré, prêt à servir d'entrée fiable aux
  étapes suivantes de la modélisation

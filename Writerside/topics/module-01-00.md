# Module 1 : Introduction à la modélisation des données

## Introduction

Avez-vous déjà ouvert un tableur Excel partagé entre plusieurs collègues, dans lequel chacun a ajouté ses propres colonnes, dupliqué des informations « au cas où », et inventé ses propres conventions de nommage ? Au bout de quelques mois, plus personne ne sait quelles données sont fiables, quelles formules sont à jour, ni qui doit modifier quoi. Cette dérive est universelle dès qu'une information est partagée sans cadre clair.

Imaginez maintenant la même situation, mais à l'échelle d'une entreprise entière, avec des millions de lignes, des dizaines d'utilisateurs simultanés, et des décisions financières qui s'appuient sur ces données. Sans une conception rigoureuse de la structure de stockage, le système devient ingérable, lent, coûteux à maintenir, et surtout source d'erreurs métier. Une commande peut être facturée deux fois, un client peut exister sous trois identités différentes, un stock peut afficher une valeur erronée.

C'est précisément le rôle de la modélisation des données. Avant d'écrire la moindre ligne de SQL, avant même de choisir un système de gestion de base de données, un concepteur prend le temps de comprendre le métier, d'identifier les informations à manipuler, leurs relations, leurs contraintes, et de les organiser de manière à la fois fidèle au réel et techniquement viable. Cette discipline porte un nom, possède une méthode, et constitue la première étape de tout projet sérieux impliquant le stockage de données.

Pensez à la construction d'une maison. Personne ne commence à empiler des briques sans plan. L'architecte dessine d'abord les pièces, leur agencement, les ouvertures, les contraintes structurelles. Cette phase amont représente une part minoritaire du temps total, mais une erreur ici, une cloison porteuse oubliée, une fondation mal dimensionnée, coûte des dizaines de fois plus cher à corriger une fois la maison construite que sur le plan. La modélisation des données est l'architecte de votre application. Elle dessine la structure invisible qui supportera l'ensemble du système. Une bonne modélisation rend l'application solide, évolutive, et compréhensible par les nouveaux développeurs. Une mauvaise modélisation, à l'inverse, pèse sur chaque ligne de code écrite par-dessus.

Dans votre futur métier de concepteur développeur, vous serez régulièrement confronté à des bases existantes mal conçues, à des demandes d'évolution d'un schéma, ou au démarrage d'un projet from scratch. Maîtriser la modélisation, c'est gagner en autonomie : vous comprenez ce que vous manipulez, vous anticipez les problèmes, et vous êtes capable de dialoguer aussi bien avec les équipes métier qu'avec les architectes techniques. MERISE, méthode historique française toujours enseignée et utilisée dans de nombreuses entreprises, est la fondation idéale pour acquérir ces réflexes durablement.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Expliquer pourquoi la modélisation est une étape essentielle avant tout développement
- Situer MERISE par rapport aux autres approches de modélisation comme UML ou les diagrammes Entity/Relationship
- Distinguer les trois niveaux d'abstraction conceptuel, logique et physique, et expliquer leur utilité respective
- Manipuler avec aisance le vocabulaire fondamental de la modélisation : donnée, information, entité, occurrence, propriété, identifiant
- Identifier dans un cahier des charges les éléments à modéliser
- Justifier l'investissement en analyse amont auprès d'un commanditaire ou d'une équipe projet

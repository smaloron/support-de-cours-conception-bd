# Module 3 : Dépendances fonctionnelles et matrice des DF

## Introduction

Avez-vous déjà essayé de retrouver une information dans un tableur géant où
les mêmes données apparaissent en boucle, parfois identiques, parfois
légèrement différentes ? Vous y croisez le nom d'un client orthographié de
trois façons distinctes, son adresse changée à un endroit mais pas à un
autre, une référence produit qui ne correspond plus à rien. Cette pagaille
n'arrive pas par hasard : elle naît d'une absence de modélisation
rigoureuse des liens entre les données.

Le présent module pose les fondations mathématiques de cette rigueur. Vous
allez découvrir les **dépendances fonctionnelles** (DF), véritables règles
invisibles qui régissent vos données métier. Comprendre une DF, c'est
comprendre qu'un numéro de Sécurité sociale détermine sans ambiguïté un
nom de famille, qu'une référence produit détermine un libellé et un prix,
qu'un code ISBN détermine un titre d'ouvrage. Ces dépendances ne se
devinent pas : elles s'extraient méthodiquement du métier, se notent, se
vérifient, et constituent la matière première de votre futur Modèle
Conceptuel de Données.

Pourquoi consacrer un module entier à ce sujet apparemment théorique ?
Parce que sans dépendances fonctionnelles correctement identifiées, votre
MCD sera bancal, votre base relationnelle souffrira de redondances
pénibles, et vos applications connaîtront des anomalies d'insertion, de
mise à jour et de suppression. C'est ici, dans ce module, que vous
apprenez à voir les structures cachées derrière la masse des données
brutes.

L'analogie la plus parlante est celle d'un **trousseau de clés**. Imaginez
un trousseau où chaque clé ouvre une porte précise : la clé numéro 7 ouvre
toujours, et seulement, le bureau du directeur. La clé numéro 12 ouvre
l'armoire des fournitures. Personne ne se pose la question : la
correspondance est univoque. Une dépendance fonctionnelle, c'est
exactement cela : une clé (la source) qui ouvre une porte (le but), de
manière déterministe. Si je vous donne le numéro d'immatriculation d'une
voiture, vous pouvez sans hésiter remonter à son propriétaire, sa marque,
sa date de première mise en circulation. Le numéro d'immatriculation est
la clé, les autres informations sont les portes qu'elle ouvre.

Dans la pratique professionnelle, vous serez confrontés à des
dictionnaires de données comportant des dizaines, voire des centaines
d'attributs. Sans méthode systématique pour repérer les dépendances
fonctionnelles, vous tâtonnerez. Avec la **matrice des DF** et le
**graphe des DF**, vous disposerez de deux outils visuels puissants qui
transforment cette tâche complexe en démarche structurée. Les chefs de
projet et les architectes de données utilisent ces outils tous les jours,
et un développeur capable de produire un graphe de DF clair est
immédiatement repéré comme quelqu'un qui maîtrise la modélisation en
profondeur.

Ce module marque donc une transition importante : vous quittez le terrain
du recensement brut (Module 2) pour entrer dans celui de l'analyse
structurelle. C'est aussi le moment où la modélisation prend une dimension
presque mathématique, grâce aux **axiomes d'Armstrong** qui formalisent
les règles de raisonnement sur les DF. N'ayez aucune appréhension : ces
axiomes sont d'une logique limpide, et leur application devient vite
intuitive avec la pratique.

## Objectifs du module

Au terme de ce module vous serez capable de :

- **Identifier** une dépendance fonctionnelle entre deux attributs ou
  groupes d'attributs à partir d'un dictionnaire de données ou d'un
  énoncé métier
- **Classer** les dépendances fonctionnelles selon leur typologie
  (élémentaire, directe, transitive, composée, multivaluée) et expliquer
  la portée de chaque catégorie
- **Appliquer** les axiomes d'Armstrong pour démontrer ou déduire de
  nouvelles dépendances fonctionnelles et calculer la fermeture d'un
  ensemble d'attributs
- **Construire** une matrice des dépendances fonctionnelles complète et
  correctement orientée à partir d'un cas métier réel
- **Produire** un graphe des dépendances fonctionnelles (GDF) lisible et
  exploitable pour la suite de la modélisation
- **Détecter** les entités candidates et les premières associations à
  partir de l'analyse des DF, en préparation du MCD

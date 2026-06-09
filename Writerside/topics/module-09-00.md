# Module 9 : Bases NoSQL et modélisation

## Introduction

Avez-vous déjà essayé de ranger tous vos outils dans une seule
boîte ? Un marteau, un tournevis, une perceuse, du fil électrique,
des vis de toutes tailles. Au bout d'un moment, vous comprenez
qu'aucune organisation unique ne convient à tout. Les bases de
données suivent exactement la même logique.

Pendant des décennies, le modèle relationnel a régné en maître. Et
pour de très bonnes raisons : sa rigueur mathématique, son langage
SQL universel et ses garanties ACID en font un outil remarquable
pour la grande majorité des applications de gestion. Mais au début
des années 2000, des acteurs comme Google, Amazon ou Facebook ont
rencontré des problèmes nouveaux : des volumes de données mesurés
en téraoctets puis en pétaoctets, des millions d'utilisateurs
simultanés, des schémas qui devaient évoluer en permanence sans
interruption de service.

Le modèle relationnel, conçu dans les années 1970 pour des
machines centralisées, montrait ses limites. Non pas parce qu'il
était mauvais, mais parce qu'il avait été pensé pour un autre
monde. C'est ainsi qu'est né le mouvement NoSQL, dont le nom
trompeur ne signifie pas "contre SQL" mais "Not Only SQL" : pas
seulement SQL. Une famille de bases de données complémentaire,
chacune optimisée pour un type d'usage particulier.

Imaginez une grande ville. Vous y trouvez une bibliothèque
municipale très organisée (le relationnel), un réseau social où
chacun connaît chacun (le graphe), un service de livraison express
qui ne stocke que des colis indexés par numéro (le clé-valeur),
des classeurs de dossiers personnels regroupant tout ce qui
concerne une personne (le document), et de gigantesques entrepôts
spécialisés dans certaines marchandises (les colonnes larges).
Chaque organisation est optimale pour son usage, aucune ne
remplace les autres. Le but de ce module n'est pas de vous faire
abandonner le relationnel, mais de vous montrer comment l'enrichir
intelligemment.

En tant que futur Concepteur Développeur d'Applications, vous
rencontrerez ces technologies très tôt dans votre vie
professionnelle. Une boutique en ligne peut très bien stocker son
catalogue produits dans MongoDB, gérer ses sessions utilisateur
dans Redis, et conserver ses données comptables dans PostgreSQL.
On parle alors de polyglot persistence. Savoir choisir, justifier
et modéliser pour chaque famille de base devient une compétence
clé. Ce module va vous donner les repères pour faire ces choix en
connaissance de cause, et pour modéliser efficacement dans chaque
paradigme.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Expliquer les motivations historiques et techniques de
  l'apparition des bases NoSQL ainsi que les compromis qu'elles
  impliquent (théorème CAP, ACID vs BASE)
- Identifier les quatre grandes familles NoSQL (document,
  clé-valeur, colonnes larges, graphe) et leurs cas d'usage
  privilégiés
- Modéliser des données dans une approche orientée document avec
  MongoDB, en maîtrisant les arbitrages embedding/referencing et
  les principaux patterns
- Concevoir un schéma orienté graphe avec Neo4j et lire les
  requêtes Cypher associées
- Justifier le choix entre SQL et NoSQL pour un projet donné, à
  partir de critères techniques et métier explicites
- Mettre en pratique une modélisation polyglotte sur un cas réel,
  en combinant plusieurs bases de données dans une même
  architecture

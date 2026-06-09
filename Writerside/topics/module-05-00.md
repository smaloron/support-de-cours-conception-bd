# Module 5 : Du modèle conceptuel au modèle logique : les règles de conversion

## Introduction

Vous avez désormais entre les mains un Modèle Conceptuel de Données (MCD) qui reflète fidèlement le besoin métier. Bravo, c'est une étape majeure. Mais ce schéma, aussi élégant soit-il, ne se transforme pas tout seul en base de données fonctionnelle. Il faut le traduire dans un langage que comprennent les Systèmes de Gestion de Base de Données relationnels : le modèle relationnel. C'est précisément l'objet de ce module : franchir le pont entre la conception et l'implémentation.

Pourquoi cette étape est-elle si cruciale ? Parce qu'elle conditionne la solidité de toute l'application qui sera bâtie au-dessus. Un Modèle Logique de Données (MLD) mal construit, ce sont des requêtes complexes à n'en plus finir, des incohérences qui s'installent dans les données, des performances qui s'effondrent à mesure que le volume augmente. À l'inverse, un MLD correctement dérivé d'un bon MCD vous offre une base saine, normalisée, performante et évolutive.

La conversion MCD vers MLD obéit à un ensemble de règles précises et reproductibles. Bonne nouvelle : ces règles sont peu nombreuses, et une fois maîtrisées, elles s'appliquent presque mécaniquement. Moins bonne nouvelle : il existe quelques cas particuliers qui demandent un véritable choix de conception, et c'est là que votre expertise fera la différence. Notre objectif est de vous rendre autonome face à toutes les situations que vous rencontrerez en entreprise.

Imaginez que vous êtes architecte. Vous avez dessiné une maison sur le papier en réfléchissant aux usages : ici la cuisine, là le salon, en haut les chambres. Mais le maçon ne peut pas construire avec ce dessin artistique. Il lui faut un plan technique avec des cotes précises, des matériaux spécifiés, des emplacements de prises électriques au millimètre. Le passage du MCD au MLD, c'est exactement cela : traduire une vision conceptuelle en spécifications techniques exploitables, sans rien perdre du sens initial. Le maçon, c'est-à-dire votre SGBD, pourra alors construire la maison, c'est-à-dire votre base de données, en respectant fidèlement votre intention.

Sur le plan professionnel, cette compétence est centrale dans le métier de Concepteur Développeur d'Applications. Lors de vos missions, vous aurez à analyser des MCD existants, à les faire évoluer, à les implémenter dans différents SGBD. Les recruteurs et les chefs de projet vous évalueront sur votre capacité à raisonner clairement à ce niveau intermédiaire, qui est aussi le langage commun entre développeurs, administrateurs de bases de données et architectes logiciels.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Identifier et appliquer les règles fondamentales de conversion d'un MCD vers un MLD relationnel
- Distinguer les différents cas d'associations (un à plusieurs, plusieurs à plusieurs, un à un, n-aires, réflexives) et appliquer la règle adaptée à chacun
- Choisir entre plusieurs stratégies de conversion lorsque le contexte le permet, notamment pour les associations un à un et l'héritage
- Traduire des constructions avancées : associations porteuses de propriétés, identifiants relatifs, spécialisation MERISE 2
- Produire une notation textuelle propre, lisible et conforme aux conventions professionnelles
- Justifier vos choix de conversion auprès d'interlocuteurs techniques et métier

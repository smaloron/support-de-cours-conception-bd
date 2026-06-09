# Conclusion du module 5

Vous voici au terme du module 5. Pour rappel, l'objectif central était de vous donner les clés pour traduire un Modèle Conceptuel de Données en un Modèle Logique de Données relationnel, prêt à être implémenté dans n'importe quel SGBD. Vous avez parcouru un chemin substantiel, depuis le vocabulaire de base du modèle relationnel jusqu'à la gestion des cas avancés comme l'héritage MERISE 2 ou les entités à identifiant relatif.

La partie 1 vous a doté du vocabulaire et de la notation nécessaires : relation, tuple, attribut, clé primaire, clé étrangère, et la notation textuelle conventionnelle avec ses symboles `#` et `%`. Vous y avez aussi appliqué la règle 1, fondatrice, qui transforme chaque entité en table. Cette compétence répond directement à l'objectif "Produire une notation textuelle propre du modèle logique" annoncé en début de module.

La partie 2 vous a fait découvrir les trois règles qui couvrent la majorité des cas en pratique professionnelle : la règle 2 pour les associations un à plusieurs avec sa migration de clé étrangère, la règle 3 pour les associations plusieurs à plusieurs avec sa table de jonction, et la règle 4 pour les associations un à un avec ses trois stratégies de conversion. Vous savez maintenant "Distinguer les différents cas d'associations et appliquer la règle adaptée à chacun".

La partie 3 a élargi votre arsenal avec quatre règles complémentaires : la règle 5 pour les associations ternaires et n-aires, la règle 6 pour les associations réflexives, la règle 7 et ses trois stratégies pour la spécialisation MERISE 2, et la règle 8 pour les entités faibles à identifiant relatif. C'est ce qui vous permet aujourd'hui de "Traduire des constructions avancées" sans hésitation.

Le TP de la bibliothèque municipale a synthétisé l'ensemble dans un cas réaliste et substantiel, vous donnant une expérience concrète directement transposable en entreprise. Vous avez justifié vos choix à chaque étape, ce qui répond à l'objectif "Justifier vos choix de conversion auprès d'interlocuteurs techniques et métier".

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Dans une association binaire un à plusieurs entre A (1,n) et B (1,1), où migre la clé étrangère ?

A. Dans la table A car elle a la cardinalité maximale la plus élevée
B. Dans la table B car sa cardinalité maximale est égale à 1
C. Dans une nouvelle table de jonction
D. Dans les deux tables symétriquement

**Question 2** : Quelle est la clé primaire d'une table de jonction issue d'une association N:N entre ETUDIANT et COURS ?

A. Un identifiant technique auto-incrémenté obligatoirement
B. La clé primaire de ETUDIANT uniquement
C. La concaténation des clés primaires de ETUDIANT et COURS
D. La clé primaire de COURS uniquement

**Question 3** : Quelle stratégie d'héritage est la plus adaptée quand on souhaite référencer une instance parente quelconque depuis d'autres tables, indépendamment de sa sous-classe concrète ?

A. Single Table Inheritance
B. Table per Concrete Class
C. Table per Subclass
D. Aucune, il faut éviter l'héritage en relationnel

**Question 4** : Pour une association réflexive (0,1) - (0,n) modélisant une hiérarchie d'employés, comment résoudre la conversion ?

A. Création d'une table de jonction avec deux FK vers EMPLOYE
B. Ajout d'une colonne FK dans la table EMPLOYE pointant vers EMPLOYE
C. Création d'une seconde table HIERARCHIE identique à EMPLOYE
D. Impossible à modéliser sans une seconde entité

**Question 5** : Une entité faible LIGNE_FACTURE liée à FACTURE par un identifiant relatif. Quelle est la clé primaire de la table LIGNE_FACTURE ?

A. Uniquement num_ligne
B. Uniquement num_facture (clé étrangère vers FACTURE)
C. La combinaison (num_facture, num_ligne)
D. Un identifiant technique auto-incrémenté id_ligne

### Questions ouvertes

**Question 1** : Expliquez en quoi la règle 2 (association 1:N) traduit en pratique le principe de la première forme normale.

**Question 2** : Pour une association un à un entre EMPLOYE et BADGE_ACCES, vous avez trois stratégies possibles. Donnez un cas concret où chacune des trois stratégies est la plus pertinente.

**Question 3** : Dans le cas d'une association ternaire entre LIVREUR, ENTREPOT et CLIENT pour modéliser des livraisons, expliquez pourquoi il peut être nécessaire d'ajouter un identifiant technique à la table résultante au lieu de se contenter de la clé primaire composée issue de la règle 5.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

La clé étrangère migre toujours du côté dont la cardinalité maximale est 1. C'est dans la table B que l'on peut stocker l'identifiant unique du A associé, dans une seule colonne. La table A, ayant une cardinalité (1,n), ne pourrait pas stocker plusieurs identifiants de B dans une seule case sans violer la 1FN.

#### Réponse 2 : **C**

La règle 3 prévoit que la clé primaire de la table de jonction est composée de la concaténation des clés primaires des deux entités liées. L'option A (identifiant technique) est une variante possible mais pas la règle standard. Les options B et D sont incomplètes.

#### Réponse 3 : **C**

La stratégie Table per Subclass conserve une table parente avec un identifiant commun (id_personne par exemple), ce qui permet à d'autres tables de référencer une instance "personne" quelconque. La stratégie 1 garde un identifiant unique mais une seule table avec beaucoup de colonnes NULL. La stratégie 2 perd cet identifiant commun. La stratégie D est fausse, l'héritage est tout à fait gérable en relationnel.

#### Réponse 4 : **B**

La règle 6 cas 1 prévoit l'ajout d'une colonne FK dans la table EMPLOYE pointant vers sa propre clé primaire. Cette colonne est généralement renommée (matricule_superieur par exemple) pour éviter la confusion avec la clé primaire. L'option A serait correcte pour une réflexive (x,n) - (x,n), pas (x,1) - (x,n). Les options C et D sont fausses.

#### Réponse 5 : **C**

La règle 8 sur les entités faibles impose une clé primaire composée incluant la clé de l'entité forte et l'identifiant relatif de l'entité faible. Cela traduit fidèlement la dépendance d'identité au modèle relationnel.

### Réponses aux questions ouvertes

#### Réponse 1

La règle 2 traduit le principe de la 1FN en interdisant tout attribut multi-valué dans une table. Quand A a une cardinalité (1,n) vers B, la table A ne peut pas stocker une liste de références à B dans une seule colonne sans violer l'atomicité. La règle force donc à stocker la référence dans la table côté (1,1), où elle est unique. Ainsi, chaque cellule contient une valeur atomique, et la cohérence est garantie par la contrainte de clé étrangère.

#### Réponse 2

**Fusion (stratégie 1)** : pertinente quand EMPLOYE et BADGE_ACCES sont en réalité deux facettes d'un même objet métier inséparable. Par exemple si BADGE_ACCES ne contient que numero_badge_physique et date_creation, et qu'il existe toujours en même temps que l'employé. La fusion réduit le nombre de tables et évite une jointure.

**Migration de clé (stratégie 2)** : pertinente quand on veut garder les deux tables séparées (par exemple pour des raisons de permissions différentes, ou parce que BADGE_ACCES a beaucoup d'attributs spécifiques) tout en garantissant la cardinalité 1:1. C'est le cas le plus fréquent en pratique professionnelle.

**Conservation symétrique (stratégie 3)** : pertinente quand les deux entités existent indépendamment dans le métier et qu'on souhaite pouvoir interroger BADGE_ACCES ou EMPLOYE en partant indifféremment de l'un ou de l'autre. Plus rare et délicate à maintenir.

#### Réponse 3

La clé primaire composée issue de la règle 5 suppose qu'un livreur ne livre jamais deux fois le même client depuis le même entrepôt. Or, en réalité, un livreur peut effectuer plusieurs livraisons au même client depuis le même entrepôt à des dates différentes (livraison hebdomadaire par exemple). La clé composée échoue à identifier de manière unique chaque livraison.

Deux solutions :

```sql
-- Solution 1 : inclure la date dans la PK
CREATE TABLE livraison (
    id_livreur INT,
    code_entrepot VARCHAR(10),
    id_client INT,
    date_livraison TIMESTAMP,
    PRIMARY KEY (id_livreur, code_entrepot, id_client, date_livraison)
);

-- Solution 2 : utiliser un identifiant technique (plus courant)
CREATE TABLE livraison (
    id_livraison INT PRIMARY KEY,
    id_livreur INT NOT NULL,
    code_entrepot VARCHAR(10) NOT NULL,
    id_client INT NOT NULL,
    date_livraison TIMESTAMP NOT NULL
);
```

La solution 2 est préférée en pratique car les clés primaires lourdes (4 colonnes ou plus) compliquent les FK dans d'autres tables et alourdissent les index.

## Conclusion du module

### Ce que vous avez appris

Au fil de ce module, vous avez acquis une compétence transversale qui structurera votre quotidien de développeur CDA : la capacité à traduire fidèlement et rigoureusement un MCD vers un MLD relationnel.

Vous savez désormais reconnaître les huit cas de figure qui se présentent en conversion : conversion d'entités, associations 1:N, associations N:N, associations 1:1, associations ternaires et n-aires, associations réflexives, hiérarchies de spécialisation, entités faibles. Pour chaque cas, vous disposez d'une règle précise, illustrée par des exemples concrets et appliquée dans un TP de synthèse.

Vous avez intégré le vocabulaire et la notation conventionnels qui font la lingua franca de la profession francophone : `#` pour les clés primaires, `%` pour les clés étrangères, structure textuelle compacte et lisible. Vous saurez communiquer efficacement avec d'autres développeurs, des DBA, des architectes et même des chefs de projet techniques.

Vous avez appris à justifier vos choix : la conversion MCD vers MLD n'est pas un exercice mécanique. Plusieurs cas (associations 1:1, héritage) offrent plusieurs stratégies, et c'est votre rôle de développeur d'évaluer le contexte pour choisir la meilleure. C'est précisément ce travail de discernement qui distingue un développeur senior d'un junior.

### Aller plus loin

Plusieurs pistes d'approfondissement s'offrent à vous maintenant. D'abord, explorez les outils de modélisation comme JMerise, Looping, MoCoDo, ou dbdiagram.io : ils automatisent une partie de la conversion mais vous gagnerez à comprendre ce qu'ils font sous le capot, et vous serez capable de repérer leurs erreurs ou leurs choix discutables.

Approfondissez ensuite la notation Crow's Foot (pattes de corbeau), utilisée dans la plupart des outils modernes. Vous découvrirez aussi UML pour la donnée, qui adopte une perspective légèrement différente mais cohérente avec MERISE.

Enfin, intéressez-vous aux ORM modernes (Doctrine, Hibernate, Sequelize) : ils implémentent concrètement les stratégies d'héritage que vous avez vues, et vous serez plus à l'aise pour les configurer si vous comprenez les choix sous-jacents.

### Conseils pour la pratique professionnelle

En entreprise, prenez systématiquement le temps de documenter votre MLD avant de passer au DDL. Un MLD textuel propre, classé par tables sans FK puis avec FK, économise des heures de relecture à toute l'équipe et facilite les revues de code.

Discutez vos choix de conversion avec vos collègues, particulièrement pour les cas qui offrent plusieurs stratégies (associations 1:1, héritage). Ce n'est pas un signe de faiblesse mais de professionnalisme. Une bonne décision est toujours une décision partagée et justifiée.

Apprenez à reconnaître les "code smells" de modélisation : trop de colonnes NULL (indice d'héritage mal géré), tables avec une seule colonne FK et rien d'autre (souvent dispensable), clés primaires composées de quatre colonnes ou plus (souvent reformulables avec un id technique). Le sens critique se développe avec la pratique.

### Ressources complémentaires

- Nanci & Espinasse, *Ingénierie des systèmes d'information : Merise deuxième génération* — la référence francophone sur MERISE 2
- Gabay, *Merise et UML pour la modélisation des systèmes d'information* — pour le pont avec UML
- Documentation officielle PostgreSQL, chapitre "Constraints" — pour les contraintes d'intégrité avancées
- Site developpez.com, rubrique "Modélisation" — articles francophones de qualité
- Outils en ligne : dbdiagram.io, drawSQL, JMerise (à essayer en parallèle de votre travail manuel)
- Site sql-performance.com (Use The Index, Luke!) — pour comprendre l'impact des choix de modélisation sur les performances

### Mot de fin

Bravo d'avoir mené ce module jusqu'au bout. Vous tenez désormais une compétence solide qui vous servira tout au long de votre carrière : la conversion MCD vers MLD est l'un des fondements du métier de Concepteur Développeur d'Applications. Chaque projet professionnel mobilisera, à un moment ou un autre, ce savoir-faire. Continuez à pratiquer sur des cas variés, à confronter vos choix à ceux d'autres développeurs, et à lire des MLD existants pour aiguiser votre sens critique. La maîtrise est au bout du chemin. À bientôt pour le module suivant.

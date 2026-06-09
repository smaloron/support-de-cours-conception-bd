# Module 6 : Conclusion du module 6

Au début de ce module, vous aviez un MCD : un schéma sémantique
parfaitement adapté à la communication avec le métier, mais
impossible à exécuter sur un SGBD. Vous repartez maintenant avec
les compétences nécessaires pour produire un MLD complet : un
schéma relationnel rigoureux, normalisé, documenté, et directement
implémentable sur MySQL ou PostgreSQL.

Vous avez parcouru quatre territoires successifs. Le **modèle
relationnel** vous a donné le vocabulaire et la notation propres au
relationnel : relation, attribut, tuple, schéma, clé primaire, clé
étrangère. La partie sur les **contraintes d'intégrité** vous a
permis de transformer un schéma passif en un système qui se défend
lui-même contre les données incohérentes : intégrité d'entité,
référentielle, de domaine, et règles utilisateur. La partie sur la
**normalisation** vous a doté d'une discipline structurelle pour
éliminer les redondances et anomalies avant qu'elles ne deviennent
des bugs. Enfin, les **bonnes pratiques** de nommage, typage et
documentation ont rendu votre travail exploitable par d'autres et
maintenable dans la durée.

Le TP final a consolidé tout cela sur un cas réaliste : la gestion
d'une bibliothèque municipale. Vous avez appliqué les règles de
conversion MCD→MLD, vérifié la normalisation jusqu'en 3FN, choisi
des politiques `ON DELETE` cohérentes, produit un DDL compatible
MySQL et PostgreSQL, et justifié vos choix.

Reprenons les objectifs du module et pointons les parties qui les
servent :

- *Définir formellement le modèle relationnel et son vocabulaire* :
  partie 1 (Le modèle relationnel)
- *Représenter un MLD en notation textuelle et en diagramme* :
  partie 1, exercices et exercice final
- *Identifier et formaliser les contraintes d'intégrité* :
  partie 2 (Les contraintes d'intégrité)
- *Appliquer les formes normales jusqu'à la BCNF* : partie 3 (La
  normalisation)
- *Justifier une dénormalisation* : partie 3, dernière section
- *Appliquer des conventions de nommage et documenter* : partie 4
  (Bonnes pratiques)
- *Produire un MLD complet à partir d'un MCD* : TP final

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle propriété fait qu'une relation est en
deuxième forme normale (2FN) ?

A. Tous les attributs sont atomiques
B. Aucune dépendance transitive entre non-clés
C. Tout attribut non-clé dépend de l'intégralité de la clé
   primaire
D. Tout déterminant est une clé candidate

**Question 2** : Vous avez une table `commande (id_commande, ...,
id_client)` avec FK vers `client`. Vous voulez que la suppression
d'un client soit interdite tant qu'il a au moins une commande.
Quelle politique appliquez-vous ?

A. ON DELETE RESTRICT
B. ON DELETE CASCADE
C. ON DELETE SET NULL
D. ON DELETE NO PROPAGATION

**Question 3** : Pourquoi est-il déconseillé de stocker un montant
monétaire dans une colonne `FLOAT` ou `DOUBLE` ?

A. Parce que les flottants sont limités à 4 décimales
B. Parce que MySQL n'accepte que des entiers pour la monnaie
C. Parce que les flottants ne sont pas indexables
D. Parce que les flottants introduisent des erreurs d'arrondi
   inacceptables en comptabilité

**Question 4** : Quel est le risque principal d'une dénormalisation
non maîtrisée ?

A. Une explosion de la taille du schéma sur le disque
B. La réintroduction des anomalies de mise à jour, insertion ou
   suppression
C. Une incompatibilité avec les ORM modernes
D. Une perte de l'intégrité référentielle

**Question 5** : Dans un MLD textuel conventionnel, que signifie
le symbole `#%` devant un attribut ?

A. L'attribut est à la fois clé primaire et clé étrangère
B. L'attribut est obligatoire et indexé
C. L'attribut est calculé à partir d'autres colonnes
D. L'attribut est crypté en stockage

### Questions ouvertes

**Question 1** : Expliquez ce qu'est l'intégrité référentielle et
donnez un exemple concret d'incohérence qu'elle empêche.

**Question 2** : Vous concevez une table `employe` où chaque
employé a un manager qui est lui-même un employé. Comment
modélisez-vous cette auto-référence ? Donnez la notation textuelle
et la clause `FOREIGN KEY` correspondante.

**Question 3** : Une équipe vous demande d'ajouter une colonne
`total_articles` sur la table `commande` pour éviter d'avoir à
agréger les lignes de commande. Quelles questions posez-vous
avant d'accepter cette dénormalisation ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**
La 2FN exige que tout attribut non-clé dépende de la totalité de
la clé primaire, ce qui n'a de sens que pour les clés composées.
L'option A définit la 1FN, B définit la 3FN, D définit la BCNF.

#### Réponse 2 : **A**
RESTRICT bloque la suppression tant qu'il existe des tuples
référençant. CASCADE supprimerait les commandes en chaîne. SET
NULL n'est pas applicable si la FK est NOT NULL. L'option D
n'existe pas en SQL standard.

#### Réponse 3 : **D**
Les types flottants (FLOAT, DOUBLE) suivent la norme IEEE 754 qui
introduit des erreurs d'arrondi binaires inacceptables sur des
montants. Il faut utiliser DECIMAL(p,s) avec une précision fixe.

#### Réponse 4 : **B**
Toute redondance non maîtrisée recrée les anomalies que la
normalisation avait éliminées : mise à jour partielle,
incohérence entre la copie et la source. C'est pourquoi toute
dénormalisation doit être documentée et automatisée (trigger,
job de synchronisation).

#### Réponse 5 : **A**
La convention française classique utilise `#` pour clé primaire
et `%` pour clé étrangère. La combinaison `#%` signifie que
l'attribut joue les deux rôles, cas typique des tables de
jonction et des entités faibles.

### Réponses aux questions ouvertes

#### Réponse 1
L'intégrité référentielle est la règle qui garantit que toute
valeur de clé étrangère pointe sur une clé primaire existante
dans la table cible (ou vaut NULL si autorisé). Elle empêche les
*lignes orphelines*. Exemple concret : sans intégrité
référentielle, on pourrait insérer une commande dont `id_client`
vaut 999 alors qu'aucun client n'a cet identifiant. Au moment
d'afficher la commande avec le nom du client, la jointure
renverrait NULL et l'application présenterait des informations
incohérentes.

#### Réponse 2
On crée une auto-référence : la table `employe` possède une
colonne `id_manager` qui pointe sur `id_employe` de la même
table. Cette colonne est nullable pour permettre les employés
sans manager (le PDG, par exemple).

```text
employe (#id_employe, last_name, first_name, %id_manager)
```

```sql
-- MySQL et PostgreSQL
CREATE TABLE employe (
    id_employe INTEGER NOT NULL,
    last_name  VARCHAR(50) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    id_manager INTEGER NULL,
    PRIMARY KEY (id_employe),
    FOREIGN KEY (id_manager)
        REFERENCES employe (id_employe)
        ON DELETE SET NULL
);
```

#### Réponse 3
Avant d'accepter, je poserais les questions suivantes. D'abord,
quel est le problème **mesuré** ? Existe-t-il un benchmark
montrant que l'agrégation est trop lente ? Combien de lignes par
commande en moyenne ? Combien de commandes affichées par seconde ?
Ensuite, quel est le ratio lecture/écriture ? Si on lit beaucoup
plus qu'on n'écrit, la dénormalisation est plus défendable.
Comment garantira-t-on la cohérence : trigger SQL ou logique
applicative ? Que se passe-t-il si la synchronisation échoue ?
Enfin, a-t-on essayé des solutions intermédiaires moins
intrusives comme un index ou une vue matérialisée ?

## Conclusion du module

### Ce que vous avez appris

Vous savez désormais transformer une vision conceptuelle en un
schéma relationnel professionnel et exploitable. Vous maîtrisez la
notation textuelle du MLD, le formalisme des diagrammes
relationnels, et leur génération sous Mermaid ou via des outils
dédiés. Vous savez choisir une clé primaire, déclarer des clés
étrangères avec des politiques `ON DELETE` adaptées, exprimer des
contraintes CHECK, UNIQUE et NOT NULL, et reconnaître les cas
particuliers (auto-référence, héritage, clés composées).

Sur le plan théorique, vous avez intégré la logique des trois
premières formes normales, savez ce qu'est la BCNF, et connaissez
l'existence des 4FN et 5FN. Vous savez aussi quand sortir du dogme
de la normalisation et dénormaliser en connaissance de cause, avec
des arguments mesurés.

Sur le plan des bonnes pratiques, vous appliquez des conventions
de nommage cohérentes, choisissez les types adaptés (sans
gaspillage et sans risque de débordement), maniez le NULL avec
discernement, et documentez votre schéma pour ceux qui le liront
après vous.

Tout cela, vous l'avez consolidé à travers des exercices ciblés et
un TP complet sur un cas métier réaliste. Ces compétences sont au
cœur du quotidien d'un Concepteur Développeur d'Applications.

### Aller plus loin

Pour approfondir, plusieurs pistes s'offrent à vous. **Lire des
schémas existants** : prenez le temps d'explorer la base d'une
application open source (Magento, Odoo, GitLab) et essayez de
deviner les choix de modélisation. C'est l'un des meilleurs
exercices pour développer son œil.

**Apprendre les SGBD à fond** : chaque SGBD a ses spécificités
(stockage MyISAM vs InnoDB en MySQL, MVCC en PostgreSQL,
partitionnement, recherche full-text). Lire la documentation
officielle de PostgreSQL et MySQL est un investissement à long
terme.

**Découvrir le monde NoSQL** : le module suivant vous initiera à
ces alternatives. Comprendre quand quitter le relationnel est une
compétence clé en architecture moderne.

### Conseils pour la pratique professionnelle

Sur un vrai projet, prenez l'habitude de **versionner votre
schéma** dès le premier jour avec un outil de migrations. Toute
évolution doit être un fichier numéroté, jamais une modification
manuelle de la base de production. Cette discipline vous évitera
des situations cauchemardesques au moment des déploiements et des
rollbacks.

Adoptez aussi le réflexe de **revoir vos schémas en équipe**, même
sur des petits projets. Un binôme attrape les incohérences que
l'auteur ne voit plus. Documentez les décisions structurantes
(choix d'héritage, dénormalisations, politiques ON DELETE) dans un
fichier `ARCHITECTURE.md` à la racine du dépôt. Six mois plus tard,
vous vous remercierez.

Enfin, méfiez-vous du **piège du « ça suffira »**. Une colonne
VARCHAR(255) prise par paresse, un NULL accepté par défaut, une
contrainte CHECK oubliée : ces petits compromis deviennent de
grosses dettes techniques. Les vingt minutes que vous gagnez
aujourd'hui se paieront en dizaines d'heures plus tard.

### Ressources complémentaires

Ouvrages :

- *An Introduction to Database Systems* — C.J. Date : le manuel de
  référence sur le modèle relationnel
- *SQL Performance Explained* — Markus Winand : tout sur l'index et
  les performances, lecture indispensable
- *Refactoring Databases* — Scott Ambler et Pramod Sadalage :
  comment faire évoluer un schéma en équipe agile
- *Database Design for Mere Mortals* — Michael Hernandez : pour
  consolider les bases de manière pédagogique

Ressources en ligne :

- Documentation officielle PostgreSQL :
  https://www.postgresql.org/docs/
- Documentation officielle MySQL :
  https://dev.mysql.com/doc/
- Use The Index, Luke! : https://use-the-index-luke.com/
- DB Fiddle pour tester des schémas en ligne :
  https://www.db-fiddle.com/

Outils gratuits :

- dbdiagram.io : modélisation collaborative en DBML
- DBeaver : client SQL universel, gratuit, multi-SGBD
- MySQL Workbench : outil officiel MySQL avec génération de
  schémas
- pgAdmin / DataGrip : pour PostgreSQL
- Flyway et Liquibase : outils de migration de schéma open source

### Mot de fin

Vous touchez là à l'un des fondements de votre futur métier. Un
développeur qui sait modéliser proprement ses données conçoit des
applications plus stables, plus rapides, plus évolutives. Quel que
soit le langage que vous utiliserez demain (PHP, Java, Python,
JavaScript, Go), la qualité de votre base de données sera la
fondation sur laquelle tout reposera. Continuez à pratiquer,
relisez les schémas d'autrui avec curiosité, et n'hésitez jamais à
challenger une modélisation qui vous semble bancale. Bonne suite
dans votre apprentissage, et à très vite pour le passage au modèle
physique et l'optimisation.

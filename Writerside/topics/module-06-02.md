# Les contraintes d'intégrité

## Introduction

Imaginez une bibliothèque municipale où n'importe qui pourrait
glisser un livre sur n'importe quelle étagère, où le registre des
emprunteurs accepterait des cartes sans nom, et où un livre rendu
pourrait disparaître sans qu'on sache jamais qui le détenait. En
quelques semaines, l'établissement serait dans le chaos. Une base de
données fonctionne exactement pareil : sans règles strictes pour
contrôler ce qui peut entrer et comment les données sont reliées,
les incohérences s'accumulent jusqu'à rendre l'application
inutilisable.

Les contraintes d'intégrité sont les règles que vous déclarez au
SGBD pour qu'il refuse automatiquement toute donnée incohérente.
Elles transforment votre base d'un simple entrepôt en un système
qui se défend lui-même. Cette partie vous présente les quatre
grandes familles de contraintes que tout MLD digne de ce nom doit
expliciter.

### L'intégrité d'entité

Pourquoi insiste-t-on autant sur la clé primaire ? Parce qu'elle
est la garantie qu'on peut retrouver, modifier et supprimer un
tuple sans risque de confusion. L'intégrité d'entité est la règle
fondamentale qui rend cette garantie effective : la clé primaire
d'une relation doit être unique et non nulle pour chaque tuple.

Cette double exigence semble triviale, mais elle a des conséquences
profondes. L'unicité interdit qu'on insère deux clients avec le même
identifiant. La non-nullité interdit qu'on insère un client sans
identifiant du tout, ce qui le rendrait inadressable depuis les
autres tables. Une clé primaire à `NULL` n'a aucun sens : `NULL`
signifie « valeur inconnue » et on ne peut pas comparer deux
inconnues.

```sql
-- MySQL et PostgreSQL
CREATE TABLE client (
    id_client    INTEGER     NOT NULL,
    nom          VARCHAR(50) NOT NULL,
    prenom       VARCHAR(50) NOT NULL,
    PRIMARY KEY (id_client)
);
```

Quand la clé primaire est composée (cas fréquent des tables de
jonction), la règle s'applique à chaque composant : aucun ne peut
être nul, et la combinaison doit être unique.

```sql
-- MySQL et PostgreSQL
CREATE TABLE ligne_commande (
    id_commande  INTEGER NOT NULL,
    id_produit   INTEGER NOT NULL,
    quantite     INTEGER NOT NULL,
    PRIMARY KEY (id_commande, id_produit)
);
```

```mermaid
flowchart TD
    A[INSERT d'un tuple] --> B{PK déjà présente ?}
    B -->|Oui| C[Rejet : violation unicité]
    B -->|Non| D{PK contient NULL ?}
    D -->|Oui| E[Rejet : violation non-nullité]
    D -->|Non| F[Acceptation]
```

> **Tip** : préférez systématiquement des clés primaires
> **techniques** (entier auto-incrémenté ou UUID) plutôt que des
> clés métier. Un email peut changer, un numéro de sécurité sociale
> peut être saisi avec une faute, mais un identifiant technique
> reste stable toute la vie de l'application.

#### Exemple pratique {id="exemple-pratique-entite"}

Voici une création de table avec deux types de clé primaire
technique, en présentant les deux dialectes :

```sql
-- MySQL : auto-incrément intégré
CREATE TABLE utilisateur (
    id_utilisateur INT NOT NULL AUTO_INCREMENT,
    email          VARCHAR(120) NOT NULL,
    nom            VARCHAR(50)  NOT NULL,
    PRIMARY KEY (id_utilisateur)
);
```

```sql
-- PostgreSQL : type SERIAL (ou GENERATED)
CREATE TABLE utilisateur (
    id_utilisateur SERIAL       PRIMARY KEY,
    email          VARCHAR(120) NOT NULL,
    nom            VARCHAR(50)  NOT NULL
);
```

Notez que PostgreSQL accepte aussi `INTEGER GENERATED ALWAYS AS
IDENTITY`, recommandé depuis la version 10. Les deux SGBD permettent
également l'usage d'UUID pour les bases distribuées.

### L'intégrité référentielle

Si une commande référence un client qui n'existe pas, vous avez ce
qu'on appelle une *ligne orpheline* : techniquement présente, mais
sémantiquement inutilisable. Quand vous voudrez afficher la commande
avec le nom du client, votre jointure renverra du `NULL` et votre
interface affichera des espaces vides au mieux, plantera au pire.

L'intégrité référentielle est la règle qui interdit cela : toute
valeur de clé étrangère doit soit pointer sur une clé primaire
existante dans la table cible, soit valoir `NULL` si la colonne le
permet.

```sql
-- MySQL et PostgreSQL
CREATE TABLE commande (
    id_commande   INTEGER NOT NULL,
    date_commande DATE    NOT NULL,
    id_client     INTEGER NOT NULL,
    PRIMARY KEY (id_commande),
    FOREIGN KEY (id_client)
        REFERENCES client (id_client)
);
```

La déclaration `FOREIGN KEY ... REFERENCES` indique au SGBD : « cette
colonne doit toujours contenir une valeur qui existe déjà dans la
colonne référencée ». Si quelqu'un tente d'insérer une commande
avec `id_client = 999` alors qu'aucun client n'a cet identifiant,
le SGBD rejette l'opération.

Mais que faire quand on supprime ou modifie un tuple référencé ?
Quatre comportements sont possibles, à déclarer explicitement.

<deflist>
  <def title="CASCADE">
    La suppression ou modification se propage automatiquement aux
    tuples qui référencent. Supprimer un client supprimera toutes
    ses commandes. À utiliser avec prudence : très puissant, très
    destructeur.
  </def>
  <def title="SET NULL">
    La clé étrangère est remise à NULL chez les tuples qui
    référençaient. Suppose que la colonne FK accepte NULL.
    Pratique pour conserver l'historique tout en coupant le lien.
  </def>
  <def title="RESTRICT">
    Le SGBD refuse l'opération tant qu'il existe des tuples qui
    référencent. C'est le comportement le plus sûr, et souvent le
    plus souhaitable en production.
  </def>
  <def title="NO ACTION">
    Identique à RESTRICT dans la pratique sur la plupart des SGBD,
    mais avec une vérification différée à la fin de la transaction.
    Utile dans certains cas de mises à jour cycliques.
  </def>
</deflist>

```sql
-- MySQL et PostgreSQL
CREATE TABLE commande (
    id_commande   INTEGER NOT NULL,
    date_commande DATE    NOT NULL,
    id_client     INTEGER NOT NULL,
    PRIMARY KEY (id_commande),
    FOREIGN KEY (id_client)
        REFERENCES client (id_client)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

Dans cet exemple, on protège les commandes contre la suppression
d'un client (RESTRICT), mais on accepte que la mise à jour de
l'identifiant se propage (CASCADE), au cas improbable où le client
changerait d'identifiant.

```mermaid
flowchart TD
    A[Suppression d'un client] --> B{Politique ON DELETE ?}
    B -->|CASCADE| C[Suppression de toutes les commandes liées]
    B -->|SET NULL| D[Mise à NULL des FK dans commandes]
    B -->|RESTRICT| E[Rejet de la suppression]
    B -->|NO ACTION| F[Vérification en fin de transaction]
```

#### Exercice 1

Vous concevez le schéma d'un système de gestion de cours en ligne.
On vous donne les tables suivantes :

```text
ETUDIANT  (#id_etudiant, nom, prenom, email)
COURS     (#id_cours, intitule, duree_heures)
INSCRIPT  (#id_inscript, %id_etudiant, %id_cours,
           date_inscription)
```

Pour chacune des deux clés étrangères de la table `INSCRIPT`,
proposez la politique `ON DELETE` la plus adaptée. Justifiez en
2-3 phrases chaque choix.

##### Correction exercice 1 {collapsible="true"}

Analyse pour `id_etudiant` :

Quand un étudiant supprime son compte, plusieurs scénarios sont
possibles selon la politique métier. Si on souhaite respecter le
RGPD et effacer toute trace, on choisit **CASCADE** : la
suppression de l'étudiant supprime toutes ses inscriptions. Si on
veut conserver les statistiques anonymisées, on opte pour
**SET NULL** en rendant la colonne `id_etudiant` nullable. En
contexte académique avec exigence d'historique, on choisit
**RESTRICT** : impossible de supprimer un étudiant qui a des
inscriptions, il faut d'abord les archiver.

Choix recommandé pour ce cas : **RESTRICT**, car les inscriptions
représentent un fait pédagogique qu'on ne veut pas perdre
silencieusement.

Analyse pour `id_cours` :

Un cours est en général conservé longtemps, et sa suppression doit
être une décision exceptionnelle. Si un cours est supprimé alors
que des étudiants y sont inscrits, deux logiques s'affrontent :
soit on considère que l'inscription perd son sens (CASCADE), soit
on refuse la suppression tant que des inscriptions existent
(RESTRICT).

Choix recommandé : **RESTRICT** également. Forcer le concepteur à
gérer explicitement les inscriptions avant suppression évite
beaucoup de pertes accidentelles.

Schéma final :

```sql
-- MySQL et PostgreSQL
CREATE TABLE inscript (
    id_inscript      INTEGER NOT NULL,
    id_etudiant      INTEGER NOT NULL,
    id_cours         INTEGER NOT NULL,
    date_inscription DATE    NOT NULL,
    PRIMARY KEY (id_inscript),
    FOREIGN KEY (id_etudiant)
        REFERENCES etudiant (id_etudiant)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    FOREIGN KEY (id_cours)
        REFERENCES cours (id_cours)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);
```

### L'intégrité de domaine

Que signifie un salaire de -5000 € ? Une date de naissance au
14/35/1980 ? Un email écrit « bonjour » ? Rien, et pourtant rien
n'empêche techniquement ces valeurs d'être stockées si on ne les
contraint pas. L'intégrité de domaine est la règle qui force chaque
attribut à n'accepter que des valeurs sémantiquement valides pour
son rôle.

Cette intégrité se déclare à plusieurs niveaux. Le premier est le
**type de données** : choisir `DATE` empêche d'enregistrer « 35/13/
1980 ». Choisir `INTEGER` interdit « bonjour ». Le deuxième niveau
est la **contrainte CHECK**, qui impose une expression booléenne
sur la valeur. Le troisième est la liste de valeurs autorisées via
un type énuméré ou une table de référence.

```sql
-- MySQL et PostgreSQL
CREATE TABLE produit (
    id_produit  INTEGER       NOT NULL,
    libelle     VARCHAR(100)  NOT NULL,
    prix_ht     DECIMAL(10,2) NOT NULL,
    quantite    INTEGER       NOT NULL,
    statut      VARCHAR(20)   NOT NULL,
    PRIMARY KEY (id_produit),
    CHECK (prix_ht >= 0),
    CHECK (quantite >= 0),
    CHECK (statut IN ('actif', 'inactif', 'archive'))
);
```

> **Warning** : MySQL n'a appliqué effectivement les contraintes
> CHECK qu'à partir de la version 8.0.16. Sur des versions
> antérieures, elles étaient parsées mais ignorées. Vérifiez votre
> version avant de compter dessus.

Sur PostgreSQL, on peut aussi définir des **types ENUM** ou des
**domaines** réutilisables :

```sql
-- PostgreSQL uniquement
CREATE TYPE statut_produit AS ENUM ('actif', 'inactif', 'archive');

CREATE DOMAIN prix_positif AS DECIMAL(10,2)
    CHECK (VALUE >= 0);

CREATE TABLE produit (
    id_produit  INTEGER       NOT NULL,
    libelle     VARCHAR(100)  NOT NULL,
    prix_ht     prix_positif  NOT NULL,
    statut      statut_produit NOT NULL,
    PRIMARY KEY (id_produit)
);
```

L'équivalent MySQL utilise simplement `ENUM` directement dans la
définition de la colonne :

```sql
-- MySQL uniquement
CREATE TABLE produit (
    id_produit INT NOT NULL AUTO_INCREMENT,
    libelle    VARCHAR(100) NOT NULL,
    prix_ht    DECIMAL(10,2) NOT NULL CHECK (prix_ht >= 0),
    statut     ENUM('actif', 'inactif', 'archive') NOT NULL,
    PRIMARY KEY (id_produit)
);
```

### Les contraintes utilisateur

Au-delà des trois piliers précédents, certaines règles métier ne
correspondent à aucune catégorie standard. Elles s'expriment souvent
en langage naturel : « un employé ne peut être manager que de son
propre service », « un produit en promotion ne peut pas avoir un
prix supérieur à son prix de base », « un médecin ne peut pas
prescrire à lui-même ». On les regroupe sous le terme de
**contraintes utilisateur**.

Trois grandes catégories servent à les implémenter en SQL.

**UNIQUE** garantit l'unicité d'une valeur ou d'une combinaison sans
en faire la clé primaire. Indispensable pour les clés candidates
secondaires (email, numéro fiscal, code-barres).

```sql
-- MySQL et PostgreSQL
CREATE TABLE utilisateur (
    id_utilisateur INTEGER      NOT NULL,
    email          VARCHAR(120) NOT NULL,
    pseudo         VARCHAR(50)  NOT NULL,
    PRIMARY KEY (id_utilisateur),
    UNIQUE (email),
    UNIQUE (pseudo)
);
```

**NOT NULL** rend une colonne obligatoire. C'est une contrainte
simple mais d'une importance capitale : oubliez-la sur une colonne
métier essentielle et vous découvrirez des incohérences pendant des
années.

**CHECK** peut exprimer des règles complexes portant sur plusieurs
colonnes du même tuple :

```sql
-- MySQL (>= 8.0.16) et PostgreSQL
CREATE TABLE promotion (
    id_promotion INTEGER       NOT NULL,
    date_debut   DATE          NOT NULL,
    date_fin     DATE          NOT NULL,
    taux_remise  DECIMAL(5,2)  NOT NULL,
    PRIMARY KEY (id_promotion),
    CHECK (date_fin >= date_debut),
    CHECK (taux_remise BETWEEN 0 AND 100)
);
```

Pour des règles qui croisent plusieurs tables (par exemple « la date
de location doit être postérieure à la date d'achat du vélo »), les
CHECK simples ne suffisent plus : il faut recourir à des
**triggers** ou gérer la règle dans la couche applicative. C'est un
sujet avancé qui dépasse le cadre du MLD.

#### Exercice 2

Vous travaillez sur la table `RESERVATION` d'un hôtel. Voici les
règles métier à appliquer :

- La date de départ doit être strictement postérieure à la date
  d'arrivée
- Le nombre d'adultes doit être au moins de 1
- Le nombre d'enfants doit être positif ou nul
- Le statut doit être l'un des valeurs : `en_attente`,
  `confirmee`, `annulee`, `terminee`
- L'email du client réservant est obligatoire et unique

Écrivez la création de table compatible MySQL 8 ET PostgreSQL,
intégrant toutes ces contraintes.

##### Correction exercice 2 {collapsible="true"}

```sql
-- MySQL 8+ et PostgreSQL
CREATE TABLE reservation (
    id_reservation INTEGER      NOT NULL,
    email_client   VARCHAR(120) NOT NULL,
    date_arrivee   DATE         NOT NULL,
    date_depart    DATE         NOT NULL,
    nb_adultes     INTEGER      NOT NULL,
    nb_enfants     INTEGER      NOT NULL,
    statut         VARCHAR(20)  NOT NULL,
    PRIMARY KEY (id_reservation),
    UNIQUE (email_client),
    CHECK (date_depart > date_arrivee),
    CHECK (nb_adultes >= 1),
    CHECK (nb_enfants >= 0),
    CHECK (statut IN ('en_attente', 'confirmee',
                      'annulee', 'terminee'))
);
```

Points pédagogiques importants :

L'unicité sur `email_client` est discutable en pratique : un même
client peut faire plusieurs réservations. La règle telle qu'énoncée
crée un problème métier. Dans un vrai schéma, on créerait une table
`CLIENT` séparée avec email unique, et la table `RESERVATION`
référencerait `id_client`. Cet exercice illustre justement
l'importance de challenger les règles formulées par le métier
avant de les implémenter.

La contrainte sur le statut peut aussi se faire avec un ENUM en
MySQL ou un TYPE ENUM en PostgreSQL pour plus de lisibilité.

## Exercice final

Vous concevez le schéma d'une plateforme de covoiturage. Voici les
règles à matérialiser sous forme de contraintes d'intégrité :

- Tout utilisateur a un email obligatoire et unique
- Un trajet est défini par une ville de départ, une ville
  d'arrivée, une date et heure de départ, et un nombre de places
  proposées
- La date de départ ne peut pas être dans le passé au moment de la
  création
- Le nombre de places proposées doit être entre 1 et 8
- Une réservation lie un utilisateur à un trajet avec un nombre de
  places réservées entre 1 et 4
- Un utilisateur ne peut pas réserver son propre trajet (cette
  règle peut nécessiter un trigger, signalez-le)
- Le prix d'un trajet est positif ou nul

Produisez le schéma SQL complet, identique pour MySQL 8 et
PostgreSQL si possible, avec toutes les contraintes que vous savez
exprimer en DDL. Pour celles qui nécessitent une implémentation
applicative ou un trigger, indiquez-le en commentaire.

### Correction exercice final {collapsible="true"}

```sql
-- MySQL 8+ et PostgreSQL
CREATE TABLE utilisateur (
    id_utilisateur INTEGER      NOT NULL,
    email          VARCHAR(120) NOT NULL,
    nom            VARCHAR(50)  NOT NULL,
    prenom         VARCHAR(50)  NOT NULL,
    PRIMARY KEY (id_utilisateur),
    UNIQUE (email)
);

CREATE TABLE trajet (
    id_trajet         INTEGER       NOT NULL,
    ville_depart      VARCHAR(80)   NOT NULL,
    ville_arrivee     VARCHAR(80)   NOT NULL,
    date_heure_depart TIMESTAMP     NOT NULL,
    nb_places_offert  INTEGER       NOT NULL,
    prix              DECIMAL(8,2)  NOT NULL,
    id_conducteur     INTEGER       NOT NULL,
    PRIMARY KEY (id_trajet),
    FOREIGN KEY (id_conducteur)
        REFERENCES utilisateur (id_utilisateur)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CHECK (nb_places_offert BETWEEN 1 AND 8),
    CHECK (prix >= 0),
    CHECK (ville_depart <> ville_arrivee)
    -- La règle "date_heure_depart > NOW()" ne peut pas être un CHECK
    -- car NOW() n'est pas déterministe. Elle doit être validée
    -- en couche applicative ou via un trigger BEFORE INSERT.
);

CREATE TABLE reservation (
    id_reservation INTEGER NOT NULL,
    id_trajet      INTEGER NOT NULL,
    id_passager    INTEGER NOT NULL,
    nb_places      INTEGER NOT NULL,
    PRIMARY KEY (id_reservation),
    FOREIGN KEY (id_trajet)
        REFERENCES trajet (id_trajet)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    FOREIGN KEY (id_passager)
        REFERENCES utilisateur (id_utilisateur)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CHECK (nb_places BETWEEN 1 AND 4)
    -- La règle "id_passager <> trajet.id_conducteur" ne peut pas
    -- être un CHECK simple car elle implique deux tables.
    -- Implémentation possible : trigger BEFORE INSERT/UPDATE sur
    -- reservation qui vérifie via une jointure avec trajet,
    -- ou validation côté application.
);
```

Notez le `ON DELETE CASCADE` sur la FK `id_trajet` de
`reservation` : si un trajet est annulé/supprimé, ses réservations
n'ont plus aucun sens. À l'inverse, la suppression d'un utilisateur
qui a des réservations est bloquée par RESTRICT pour préserver
l'historique.

## Conclusion de la partie

Les contraintes d'intégrité ne sont pas un luxe optionnel : elles
sont la première ligne de défense contre la corruption des données.
Un schéma sans contraintes laisse passer des incohérences qui se
transformeront tôt ou tard en bugs métier difficiles à reproduire.
Mieux vaut une insertion refusée tout de suite par le SGBD qu'un
état incohérent découvert six mois plus tard dans un reporting.

Vous savez maintenant identifier les quatre familles de contraintes,
les écrire en DDL pour MySQL et PostgreSQL, et choisir les
politiques `ON DELETE` adaptées. La partie suivante aborde la
**normalisation**, qui complète ces règles statiques par une
discipline structurelle visant à éliminer les redondances avant
même qu'elles ne deviennent un problème.

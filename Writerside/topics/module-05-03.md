# Cas avancés de conversion

## Introduction

Vous maîtrisez désormais les trois règles fondamentales qui couvrent la majorité des associations binaires. Mais la réalité des projets professionnels présente parfois des configurations plus complexes : une association entre trois entités, une entité qui se référence elle-même, une hiérarchie de spécialisation, ou encore des entités dont l'identité dépend d'une autre. Ces cas sortent du registre habituel et demandent un traitement spécifique.

Imaginez que vous avez appris les règles de base d'un jeu d'échecs. Vous savez comment chaque pièce se déplace, vous gagnez vos premières parties. Mais un jour, vous découvrez le roque, la prise en passant, la promotion du pion. Ces règles spéciales ne contredisent pas les règles de base : elles les complètent pour traiter des situations particulières. C'est exactement ce qui vous attend dans cette partie : enrichir votre arsenal avec quatre règles complémentaires qui font la différence entre un développeur qui se débrouille et un développeur qui maîtrise vraiment la modélisation.

Nous verrons successivement comment gérer les associations ternaires et n-aires, les associations réflexives, les hiérarchies de spécialisation issues de MERISE 2, et enfin les entités faibles à identifiant relatif. Chaque cas est illustré par un exemple concret tiré de la pratique.

### Règle 5 : associations ternaires et n-aires

Connaissez-vous le concept d'enseignement ? Quand un professeur donne un cours à un groupe d'élèves dans une salle particulière, vous avez en réalité un lien entre trois entités à la fois : le professeur, le cours et la salle. Cette information ne peut pas être décomposée en trois associations binaires sans perdre une partie du sens. C'est ce qu'on appelle une association ternaire.

Le passage à des associations à 3, 4 ou n entités est une situation que vous rencontrerez moins fréquemment que les binaires, mais quand elle se présente, il faut savoir la traiter correctement.

<tip>
<b>Règle 5 - Associations ternaires et n-aires</b><br/>
Création systématique d'une nouvelle table d'association. Sa clé primaire est composée des n clés primaires des entités liées. Les propriétés portées par l'association deviennent des attributs de cette nouvelle table.
</tip>

Cette règle est en réalité une généralisation de la règle 3 : la table de jonction passe de 2 clés étrangères à n clés étrangères.

Visualisons une association ternaire classique :

```mermaid
classDiagram
    direction TB
    class PROFESSEUR {
        id_prof
        nom
    }
    class MATIERE {
        id_matiere
        intitule
    }
    class CLASSE {
        id_classe
        niveau
    }
    class enseigner {
        nb_heures
    }
    PROFESSEUR "0,n" -- "0,n" enseigner
    MATIERE "0,n" -- "0,n" enseigner
    CLASSE "0,n" -- "0,n" enseigner
```

L'association ternaire "enseigner" lie un professeur, une matière et une classe, avec une propriété nb_heures (le volume horaire annuel).

Application de la règle 5 :

```text
PROFESSEUR (#id_prof, nom)
MATIERE (#id_matiere, intitule)
CLASSE (#id_classe, niveau)
ENSEIGNEMENT (#%id_prof => PROFESSEUR,
              #%id_matiere => MATIERE,
              #%id_classe => CLASSE,
              nb_heures)
```

La clé primaire de ENSEIGNEMENT est composée des trois identifiants. Chaque ligne représente un enseignement unique : tel professeur enseigne telle matière à telle classe.

#### Exemple pratique {id="exemple-pratique-ternaire"}

DDL associé à ce cas :

```sql
-- MySQL et PostgreSQL
CREATE TABLE professeur (
    id_prof INT PRIMARY KEY,
    nom VARCHAR(80) NOT NULL
);

CREATE TABLE matiere (
    id_matiere INT PRIMARY KEY,
    intitule VARCHAR(100) NOT NULL
);

CREATE TABLE classe (
    id_classe INT PRIMARY KEY,
    niveau VARCHAR(20) NOT NULL
);

CREATE TABLE enseignement (
    id_prof INT NOT NULL,
    id_matiere INT NOT NULL,
    id_classe INT NOT NULL,
    nb_heures INT NOT NULL,
    PRIMARY KEY (id_prof, id_matiere, id_classe),
    CONSTRAINT fk_ens_prof
        FOREIGN KEY (id_prof) REFERENCES professeur(id_prof),
    CONSTRAINT fk_ens_matiere
        FOREIGN KEY (id_matiere) REFERENCES matiere(id_matiere),
    CONSTRAINT fk_ens_classe
        FOREIGN KEY (id_classe) REFERENCES classe(id_classe)
);
```

<warning>
<b>Attention : ne pas confondre association ternaire et trois associations binaires.</b><br/>
Si vous décomposez l'enseignement en trois liens (prof-matiere, prof-classe, matiere-classe), vous savez que le prof X enseigne la matière Y, que le prof X intervient dans la classe Z, et que la matière Y est dispensée à la classe Z. Mais vous ne savez pas si X enseigne Y précisément à Z. L'information est perdue. C'est pourquoi l'association ternaire est indispensable quand le triplet a un sens propre.
</warning>

Une bonne question à se poser avant de valider une association ternaire : est-ce que la combinaison des trois informations a un sens qui ne se déduit pas des combinaisons deux à deux ? Si oui, ternaire. Si non, ce sont probablement trois binaires.

#### Exercice 6

Une entreprise de livraison veut tracer ses livraisons. Une livraison est effectuée par un livreur, depuis un entrepôt de départ, vers un client donné, à une date donnée. Chacun de ces éléments peut intervenir dans plusieurs livraisons.

```mermaid
classDiagram
    direction TB
    class LIVREUR {
        id_livreur
        nom
        permis
    }
    class ENTREPOT {
        code_entrepot
        adresse
    }
    class CLIENT {
        id_client
        nom_client
    }
    class livraison {
        date_livraison
        poids_kg
    }
    LIVREUR "0,n" -- "0,n" livraison
    ENTREPOT "0,n" -- "0,n" livraison
    CLIENT "0,n" -- "0,n" livraison
```

Produisez le MLD en notation textuelle. Y a-t-il une difficulté particulière dans la clé primaire de la table de livraison ? Argumentez.

##### Correction exercice 6 {collapsible="true"}

MLD obtenu par application directe de la règle 5 :

```text
LIVREUR (#id_livreur, nom, permis)
ENTREPOT (#code_entrepot, adresse)
CLIENT (#id_client, nom_client)
LIVRAISON (#%id_livreur => LIVREUR,
           #%code_entrepot => ENTREPOT,
           #%id_client => CLIENT,
           date_livraison, poids_kg)
```

**Difficulté identifiée** : la clé primaire de LIVRAISON est composée des trois identifiants. Or, le même livreur peut très bien faire deux livraisons depuis le même entrepôt vers le même client (à des dates différentes). Dans ce cas, la clé primaire telle quelle ne suffit pas à identifier de manière unique une livraison.

**Solutions possibles** :

1. **Inclure la date dans la clé primaire** :

```text
LIVRAISON (#%id_livreur, #%code_entrepot,
           #%id_client, #date_livraison, poids_kg)
```

Mais cela suppose qu'un même livreur ne fait pas deux livraisons à la même date pour le même client depuis le même entrepôt. Pas toujours réaliste.

2. **Introduire un identifiant technique** (solution la plus pragmatique) :

```text
LIVRAISON (#id_livraison,
           %id_livreur => LIVREUR,
           %code_entrepot => ENTREPOT,
           %id_client => CLIENT,
           date_livraison, poids_kg)
```

Cette deuxième solution est généralement préférée en pratique car elle évite les clés primaires trop lourdes et permet d'avoir plusieurs livraisons identiques sur les trois dimensions sans difficulté. C'est un cas où l'on s'écarte de la stricte application de la règle 5 pour des raisons pragmatiques.

### Règle 6 : associations réflexives

Avez-vous déjà vu un organigramme d'entreprise ? Chaque employé peut avoir un supérieur hiérarchique, qui est lui-même un employé. Voilà un cas où une entité se référence elle-même. C'est ce qu'on appelle une **association réflexive**, et elle se traite de manière similaire aux associations binaires classiques, avec une particularité d'écriture.

<tip>
<b>Règle 6 - Associations réflexives</b><br/>
La même que les règles 2 et 3, mais appliquée à une seule entité.
<br/>Si cardinalité (x,1) d'un côté : une clé étrangère est ajoutée à la table, référençant sa propre clé primaire. Cette colonne est généralement renommée pour clarifier son rôle.
<br/>Si cardinalité (x,n) des deux côtés : une table de jonction est créée, avec deux clés étrangères pointant toutes deux vers la même table mère, et des noms de colonnes différenciés.
</tip>

#### Cas 1 : réflexive (x,1) ↔ (x,n)

Exemple classique : la hiérarchie. Chaque employé a au plus un supérieur, mais peut avoir plusieurs subordonnés.

```mermaid
classDiagram
    direction LR
    class EMPLOYE {
        matricule
        nom
        salaire
    }
    EMPLOYE "0,n" -- "0,1" EMPLOYE : "supervise"
```

Application de la règle :

```text
EMPLOYE (#matricule, nom, salaire,
         %matricule_superieur => EMPLOYE)
```

Notez le renommage de la clé étrangère en matricule_superieur pour éviter le conflit avec la clé primaire matricule et clarifier la sémantique.

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE employe (
    matricule VARCHAR(10) PRIMARY KEY,
    nom VARCHAR(80) NOT NULL,
    salaire DECIMAL(10,2),
    matricule_superieur VARCHAR(10),
    CONSTRAINT fk_employe_superieur
        FOREIGN KEY (matricule_superieur)
        REFERENCES employe(matricule)
);
```

La colonne matricule_superieur peut être NULL (le directeur général n'a pas de supérieur), ce qui correspond à la cardinalité minimale (0,1).

#### Cas 2 : réflexive (x,n) ↔ (x,n)

Exemple typique : l'amitié dans un réseau social. Chaque utilisateur peut être ami avec plusieurs utilisateurs, et chacun de ces amis peut lui-même avoir plusieurs amis.

```mermaid
classDiagram
    direction LR
    class UTILISATEUR {
        id_utilisateur
        pseudo
    }
    UTILISATEUR "0,n" -- "0,n" UTILISATEUR : "ami_avec"
```

Application de la règle : création d'une table de jonction.

```text
UTILISATEUR (#id_utilisateur, pseudo)
AMITIE (#%id_utilisateur_1 => UTILISATEUR,
        #%id_utilisateur_2 => UTILISATEUR,
        date_amitie)
```

Les deux colonnes pointent vers UTILISATEUR, mais portent des noms différents pour les distinguer.

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE utilisateur (
    id_utilisateur INT PRIMARY KEY,
    pseudo VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE amitie (
    id_utilisateur_1 INT NOT NULL,
    id_utilisateur_2 INT NOT NULL,
    date_amitie DATE NOT NULL,
    PRIMARY KEY (id_utilisateur_1, id_utilisateur_2),
    CONSTRAINT fk_amitie_user1
        FOREIGN KEY (id_utilisateur_1)
        REFERENCES utilisateur(id_utilisateur),
    CONSTRAINT fk_amitie_user2
        FOREIGN KEY (id_utilisateur_2)
        REFERENCES utilisateur(id_utilisateur),
    CONSTRAINT chk_amitie_no_self
        CHECK (id_utilisateur_1 <> id_utilisateur_2)
);
```

La contrainte CHECK empêche un utilisateur d'être ami avec lui-même (cas absurde métier).

<note>
<b>Symétrie de l'association réflexive</b> : selon le contexte, l'association "ami_avec" peut être symétrique (si A est ami de B, alors B est ami de A). Dans ce cas, il faut décider si l'on stocke une seule ligne ou deux pour chaque amitié. Stocker une seule ligne économise de l'espace mais complique les requêtes (il faut vérifier les deux colonnes). Stocker deux lignes (A,B) et (B,A) double le volume mais simplifie les requêtes. À l'inverse, une association comme "suit" sur Twitter n'est pas symétrique : seul l'utilisateur 1 suit l'utilisateur 2.
</note>

#### Exercice 7

Sur une plateforme de réseau social professionnel, les utilisateurs peuvent suivre d'autres utilisateurs. Cette action n'est pas réciproque : si A suit B, B ne suit pas forcément A. Chaque suivi est enregistré avec sa date.

Modélisez cette situation : produisez le MLD et le DDL associé.

##### Correction exercice 7 {collapsible="true"}

Il s'agit d'une association réflexive (x,n) ↔ (x,n), non symétrique. La règle 6 cas 2 s'applique.

MCD initial :

```mermaid
classDiagram
    direction LR
    class UTILISATEUR {
        id_utilisateur
        pseudo
        email
    }
    UTILISATEUR "0,n" -- "0,n" UTILISATEUR : "suit"
```

MLD :

```text
UTILISATEUR (#id_utilisateur, pseudo, email)
SUIVI (#%id_suiveur => UTILISATEUR,
       #%id_suivi => UTILISATEUR,
       date_debut_suivi)
```

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE utilisateur (
    id_utilisateur INT PRIMARY KEY,
    pseudo VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE suivi (
    id_suiveur INT NOT NULL,
    id_suivi INT NOT NULL,
    date_debut_suivi DATE NOT NULL,
    PRIMARY KEY (id_suiveur, id_suivi),
    CONSTRAINT fk_suivi_suiveur
        FOREIGN KEY (id_suiveur)
        REFERENCES utilisateur(id_utilisateur),
    CONSTRAINT fk_suivi_suivi
        FOREIGN KEY (id_suivi)
        REFERENCES utilisateur(id_utilisateur),
    CONSTRAINT chk_no_self_follow
        CHECK (id_suiveur <> id_suivi)
);
```

Les noms id_suiveur et id_suivi indiquent clairement le rôle de chaque colonne dans la relation orientée. Cette nomenclature est essentielle dans une association non symétrique.

### Règle 7 : spécialisation et héritage

Imaginez que vous modélisez une école qui gère à la fois ses élèves et ses professeurs. Tous deux sont des personnes ayant des informations communes (nom, prénom, date de naissance), mais aussi des informations spécifiques (la classe pour l'élève, la spécialité pour le professeur). Comment modéliser cette structure d'héritage en relationnel, sachant que le modèle relationnel ne connaît pas nativement le concept d'héritage ?

C'est l'un des cas les plus intéressants car il offre trois stratégies, chacune avec ses forces et ses faiblesses.

<tip>
<b>Règle 7 - Spécialisation/Héritage</b><br/>
Trois stratégies au choix :
<br/>1. <b>Single Table Inheritance</b> : une seule table contenant les colonnes de toutes les sous-classes, avec une colonne discriminante.
<br/>2. <b>Table per Subclass</b> : une table par sous-classe, plus une table mère, avec jointure par la clé primaire.
<br/>3. <b>Table per Concrete Class</b> : une table par sous-classe seulement, avec duplication des colonnes communes.
</tip>

Considérons le MCD suivant en MERISE 2 :

```mermaid
classDiagram
    direction TB
    class PERSONNE {
        id_personne
        nom
        prenom
        date_naissance
    }
    class ELEVE {
        classe
        niveau
    }
    class PROFESSEUR {
        specialite
        anciennete
    }
    PERSONNE <|-- ELEVE
    PERSONNE <|-- PROFESSEUR
```

#### Stratégie 1 : Single Table Inheritance

Une seule table regroupe tout, avec une colonne type qui indique de quelle sous-classe il s'agit.

```text
PERSONNE (#id_personne, nom, prenom, date_naissance, type_personne,
          classe, niveau, specialite, anciennete)
```

```sql
-- MySQL et PostgreSQL
CREATE TABLE personne (
    id_personne INT PRIMARY KEY,
    nom VARCHAR(80) NOT NULL,
    prenom VARCHAR(80) NOT NULL,
    date_naissance DATE,
    type_personne VARCHAR(20) NOT NULL,
    classe VARCHAR(20),
    niveau VARCHAR(20),
    specialite VARCHAR(80),
    anciennete INT,
    CONSTRAINT chk_type_personne
        CHECK (type_personne IN ('ELEVE', 'PROFESSEUR'))
);
```

**Avantages** : simplicité maximale, pas de jointures pour récupérer toutes les informations. Performant en lecture.

**Inconvénients** : beaucoup de colonnes NULL (un élève n'a pas de spécialité, un professeur n'a pas de classe). Difficile d'imposer des contraintes par sous-classe (par exemple "un professeur doit avoir une ancienneté").

#### Stratégie 2 : Table per Subclass

La table mère contient les attributs communs. Chaque sous-classe a sa propre table avec ses attributs spécifiques, et sa clé primaire est aussi clé étrangère vers la table mère.

```text
PERSONNE (#id_personne, nom, prenom, date_naissance)
ELEVE (#%id_personne => PERSONNE, classe, niveau)
PROFESSEUR (#%id_personne => PERSONNE, specialite, anciennete)
```

```sql
-- MySQL et PostgreSQL
CREATE TABLE personne (
    id_personne INT PRIMARY KEY,
    nom VARCHAR(80) NOT NULL,
    prenom VARCHAR(80) NOT NULL,
    date_naissance DATE
);

CREATE TABLE eleve (
    id_personne INT PRIMARY KEY,
    classe VARCHAR(20) NOT NULL,
    niveau VARCHAR(20),
    CONSTRAINT fk_eleve_personne
        FOREIGN KEY (id_personne)
        REFERENCES personne(id_personne)
);

CREATE TABLE professeur (
    id_personne INT PRIMARY KEY,
    specialite VARCHAR(80) NOT NULL,
    anciennete INT,
    CONSTRAINT fk_professeur_personne
        FOREIGN KEY (id_personne)
        REFERENCES personne(id_personne)
);
```

**Avantages** : pas de colonnes NULL inutiles, contraintes faciles à imposer par sous-classe, schéma propre et fidèle au MCD.

**Inconvénients** : jointures nécessaires pour obtenir toutes les informations d'une personne avec ses spécifiques. Logique applicative un peu plus complexe.

#### Stratégie 3 : Table per Concrete Class

Pas de table mère : chaque sous-classe a sa propre table autonome, contenant à la fois les attributs communs (dupliqués) et ses attributs spécifiques.

```text
ELEVE (#id_eleve, nom, prenom, date_naissance, classe, niveau)
PROFESSEUR (#id_prof, nom, prenom, date_naissance, specialite, anciennete)
```

**Avantages** : zéro jointure, totalement autonome, simple à comprendre.

**Inconvénients** : duplication des colonnes communes (toute modification du schéma doit être faite plusieurs fois), pas d'identifiant commun pour référencer une "personne" indépendamment de sa nature. Difficile par exemple de gérer une table CONTACT_URGENT qui pointerait sur une personne quelconque.

#### Critères de choix

[deflist]
[def title="Performance en lecture"]
Stratégie 1 (zéro jointure) > Stratégie 3 > Stratégie 2.
[/def]
[def title="Économie d'espace"]
Stratégie 2 (rien de superflu) > Stratégie 3 > Stratégie 1.
[/def]
[def title="Évolution future"]
Stratégie 2 est la plus souple : ajouter une nouvelle sous-classe n'impacte pas l'existant.
[/def]
[def title="Référencement externe d'une instance"]
Stratégie 2 est la seule à offrir un identifiant commun (id_personne) référençable depuis l'extérieur.
[/def]
[def title="Taux de remplissage"]
Si les sous-classes ont peu d'attributs communs et beaucoup de spécifiques, stratégie 1 produit trop de NULL. Préférer stratégie 2 ou 3.
[/def]
[/deflist]

En pratique, la stratégie 2 est souvent un bon compromis et c'est généralement celle privilégiée par les ORM modernes (Doctrine, Hibernate). La stratégie 1 reste fréquente pour les cas simples avec peu d'attributs spécifiques.

#### Exercice 8

Une plateforme de paiement gère plusieurs moyens de paiement : carte bancaire et virement SEPA. Tous deux ont en commun un identifiant, un montant et une date de transaction. Une carte bancaire a en plus un numéro de carte tronqué et un code d'autorisation. Un virement SEPA a un IBAN émetteur et un libellé d'opération.

Choisissez la stratégie d'héritage la plus appropriée et justifiez. Produisez le MLD.

##### Correction exercice 8 {collapsible="true"}

**Analyse** : les attributs communs (id, montant, date) sont peu nombreux par rapport aux attributs spécifiques. Toutefois, dans un système de paiement, il est probable que l'on veuille lister toutes les transactions indépendamment de leur type, ou les référencer depuis d'autres tables (par exemple une table COMMANDE pointant vers une PAYMENT quelconque). C'est un argument fort en faveur de la stratégie 2.

**Stratégie choisie : Table per Subclass (stratégie 2).**

MLD :

```text
PAIEMENT (#id_paiement, montant, date_transaction)
PAIEMENT_CARTE (#%id_paiement => PAIEMENT,
                num_carte_tronque, code_autorisation)
PAIEMENT_SEPA (#%id_paiement => PAIEMENT,
               iban_emetteur, libelle_operation)
```

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE paiement (
    id_paiement INT PRIMARY KEY,
    montant DECIMAL(10,2) NOT NULL,
    date_transaction TIMESTAMP NOT NULL
);

CREATE TABLE paiement_carte (
    id_paiement INT PRIMARY KEY,
    num_carte_tronque VARCHAR(20) NOT NULL,
    code_autorisation VARCHAR(20) NOT NULL,
    CONSTRAINT fk_paiement_carte
        FOREIGN KEY (id_paiement)
        REFERENCES paiement(id_paiement)
);

CREATE TABLE paiement_sepa (
    id_paiement INT PRIMARY KEY,
    iban_emetteur VARCHAR(34) NOT NULL,
    libelle_operation VARCHAR(140),
    CONSTRAINT fk_paiement_sepa
        FOREIGN KEY (id_paiement)
        REFERENCES paiement(id_paiement)
);
```

**Avantage clé** : une table COMMANDE peut référencer un id_paiement sans avoir à savoir s'il s'agit d'une carte ou d'un virement. Cette polymorphie est essentielle dans un système de paiement.

### Règle 8 : entités faibles et identifiant relatif

Imaginez la situation suivante : vous gérez les factures d'une entreprise. Chaque facture contient des lignes, et chaque ligne porte un numéro de ligne (1, 2, 3...). Mais le numéro de ligne 1 de la facture A n'est pas le même que le numéro de ligne 1 de la facture B. L'identité de la ligne dépend à la fois de son propre numéro et de la facture à laquelle elle appartient.

On appelle cela une **entité faible** ou une **entité à identifiant relatif**. Elle n'a pas d'identité propre absolue : elle existe et s'identifie en référence à une entité forte.

<tip>
<b>Règle 8 - Entités faibles / Identifiant relatif</b><br/>
La clé primaire de la table issue de l'entité faible est composée :
<br/>- de la clé primaire de l'entité forte (qui est aussi clé étrangère)
<br/>- de l'identifiant relatif propre à l'entité faible
<br/>L'entité faible ne peut pas exister sans son entité forte.
</tip>

Reprenons l'exemple de la facture :

```mermaid
classDiagram
    direction LR
    class FACTURE {
        num_facture
        date_facture
        client
    }
    class LIGNE_FACTURE {
        num_ligne_relatif
        designation
        quantite
        prix_unitaire
    }
    FACTURE "1,1" *-- "1,n" LIGNE_FACTURE : "contient"
```

L'astérisque devant LIGNE_FACTURE et le losange plein indiquent une composition forte : la ligne n'existe pas indépendamment de la facture.

Application de la règle 8 :

```text
FACTURE (#num_facture, date_facture, client)
LIGNE_FACTURE (#%num_facture => FACTURE,
               #num_ligne,
               designation, quantite, prix_unitaire)
```

La clé primaire de LIGNE_FACTURE est composée des deux attributs. num_facture est en plus une clé étrangère.

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE facture (
    num_facture INT PRIMARY KEY,
    date_facture DATE NOT NULL,
    client VARCHAR(100) NOT NULL
);

CREATE TABLE ligne_facture (
    num_facture INT NOT NULL,
    num_ligne INT NOT NULL,
    designation VARCHAR(200) NOT NULL,
    quantite INT NOT NULL,
    prix_unitaire DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (num_facture, num_ligne),
    CONSTRAINT fk_ligne_facture
        FOREIGN KEY (num_facture)
        REFERENCES facture(num_facture)
        ON DELETE CASCADE
);
```

Notez l'utilisation de `ON DELETE CASCADE` : quand une facture est supprimée, toutes ses lignes le sont aussi. Cela reflète la dépendance forte entre les deux entités.

#### Exemple pratique {id="exemple-pratique-entite-faible"}

Comparons avec une approche alternative qui consisterait à utiliser un identifiant technique pour LIGNE_FACTURE :

```text
LIGNE_FACTURE (#id_ligne, %num_facture => FACTURE,
               designation, quantite, prix_unitaire)
```

Cette alternative est techniquement viable mais perd la sémantique de la dépendance forte. De plus, on doit gérer artificiellement la numérotation des lignes (1, 2, 3) par une logique applicative, alors que la version avec identifiant relatif l'intègre directement dans le modèle.

<note>
En pratique, beaucoup d'équipes préfèrent l'identifiant technique pour des raisons d'uniformité (toutes les tables ont un id auto-incrémenté). C'est un choix légitime, mais il faut alors maintenir explicitement la cohérence métier (numérotation des lignes, contrainte UNIQUE sur le couple (num_facture, num_ligne)). L'identifiant relatif reste plus fidèle au modèle conceptuel.
</note>

## Exercice final

Une plateforme d'enseignement en ligne souhaite modéliser ses parcours pédagogiques. Voici la spécification :

1. Un **PARCOURS** est composé de plusieurs **MODULES** numérotés (1, 2, 3...). Un module n'existe pas hors de son parcours et son numéro est relatif au parcours.

2. Chaque module est créé par un **AUTEUR**. Plusieurs auteurs peuvent collaborer sur un module, avec un rôle précisé (rédacteur, relecteur, illustrateur).

3. Les auteurs ont une hiérarchie : chaque auteur peut avoir un auteur référent qui valide son travail.

4. Les utilisateurs sont de deux types : **APPRENANT** (avec un niveau et une date d'inscription) ou **FORMATEUR** (avec une spécialité et un nombre d'années d'expérience). Tous ont en commun un id, un nom, un prénom et un email. On souhaite pouvoir lister facilement tous les utilisateurs et référencer un utilisateur quelconque depuis d'autres tables.

Convertissez cette spécification en MLD complet. Pour chaque association ou structure traitée, indiquez la règle utilisée.

### Correction exercice final {collapsible="true"}

**Analyse de chaque construction et règle appliquée :**

**Construction 1 : MODULES comme entités faibles d'un PARCOURS.**
Application de la règle 8 (identifiant relatif). Le module est identifié par (id_parcours, num_module).

**Construction 2 : auteurs créent des modules (relation N:N avec propriété "rôle").**
Application de la règle 3 (table de jonction avec propriété). Mais attention : le module a une clé primaire composée, donc la table de jonction aura trois colonnes dans sa clé primaire.

**Construction 3 : hiérarchie des auteurs (réflexive 0,n - 0,1).**
Application de la règle 6 cas 1 (clé étrangère vers la même table).

**Construction 4 : héritage UTILISATEUR/APPRENANT/FORMATEUR.**
Application de la règle 7. Le critère "lister tous les utilisateurs" et "référencer un utilisateur quelconque" milite pour la stratégie 2 (Table per Subclass).

**MLD complet :**

```text
UTILISATEUR (#id_utilisateur, nom, prenom, email)

APPRENANT (#%id_utilisateur => UTILISATEUR,
           niveau, date_inscription)

FORMATEUR (#%id_utilisateur => UTILISATEUR,
           specialite, annees_experience)

AUTEUR (#id_auteur, nom_auteur, biographie,
        %id_auteur_referent => AUTEUR)

PARCOURS (#id_parcours, titre, description)

MODULE (#%id_parcours => PARCOURS,
        #num_module,
        intitule_module, contenu)

CONTRIBUTION (#%id_parcours,
              #%num_module,
              #%id_auteur => AUTEUR,
              role)
-- avec FK composée (id_parcours, num_module) vers MODULE
```

**Représentation graphique :**

```mermaid
erDiagram
    PROFESSEUR ||--o{ COURS : "donne"
    SALLE ||--o{ COURS : "accueille"
    ELEVE ||--o{ INSCRIPTION : "fait"
    COURS ||--o{ INSCRIPTION : "regroupe"
    PROFESSEUR ||--|| CV : "possede"
    PROFESSEUR {
        int id_prof PK
        string nom
        string prenom
        string specialite
    }
    COURS {
        int id_cours PK
        string intitule
        int duree_min
        int id_prof FK
        string numero_salle FK
    }
    SALLE {
        string numero_salle PK
        int capacite
    }
    ELEVE {
        int id_eleve PK
        string nom
        string prenom
        int age
    }
    INSCRIPTION {
        int id_eleve PK,FK
        int id_cours PK,FK
        date date_inscription
    }
    CV {
        int id_cv PK
        int annee_diplome
        string experience
        int id_prof FK,UK
    }
```

**Points clés à retenir :**

1. La clé primaire de CONTRIBUTION est composée de trois attributs car elle doit pouvoir distinguer un même auteur intervenant sur deux modules différents.

2. La clé étrangère composée (id_parcours, num_module) dans CONTRIBUTION référence la clé primaire composée de MODULE. Cette FK composée est tout à fait standard en SQL.

3. La stratégie 2 pour l'héritage permet de référencer un id_utilisateur depuis d'autres tables sans se soucier de la nature de l'utilisateur.

4. L'association réflexive sur AUTEUR utilise un nom de colonne explicite (id_auteur_referent) pour éviter toute ambiguïté.

## Conclusion de la partie

Vous avez maintenant en main quatre règles supplémentaires qui complètent votre arsenal de conversion MCD vers MLD. La règle 5 vous permet de gérer les associations à trois entités ou plus, en généralisant la table de jonction de la règle 3. La règle 6 traite les associations réflexives, où une entité se référence elle-même, ce qui est fréquent pour les hiérarchies, les arbres et les réseaux. La règle 7 vous offre trois stratégies pour traiter l'héritage MERISE 2, chacune adaptée à un contexte particulier. La règle 8 enfin formalise le cas des entités faibles à identifiant relatif, typiques des compositions fortes comme les lignes de facture.

Avec les huit règles vues dans ce module, vous êtes désormais capable de convertir n'importe quel MCD vers un MLD propre et exploitable. La maîtrise vient avec la pratique : le TP qui suit vous propose un cas complet et substantiel pour mettre tout cela en application.

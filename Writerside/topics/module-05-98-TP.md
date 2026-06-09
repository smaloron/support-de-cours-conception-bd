# TP : Conversion complète d'un MCD de gestion de bibliothèque municipale

## Introduction

### Contexte du TP

La mairie de votre ville lance un projet de refonte du système d'information de sa bibliothèque municipale. L'équipe d'analyse a produit un MCD complet décrivant l'ensemble des objets métier : les lecteurs, les ouvrages, les exemplaires, les emprunts, les réservations, les auteurs, les éditeurs, les catégories, ainsi que les hiérarchies de catégories et les relations entre lecteurs.

Vous êtes intégré à l'équipe de développement comme apprenti CDA. Votre tutrice, l'architecte technique du projet, vous demande de prendre en charge la conversion du MCD vers le MLD relationnel cible. Le résultat sera transmis à l'équipe d'implémentation qui produira les scripts DDL définitifs pour PostgreSQL, et servira de référence à la documentation officielle du projet.

L'enjeu est important : ce MLD sera la base d'un système utilisé quotidiennement par les bibliothécaires et les usagers pendant des années. Toute erreur de conversion à ce stade entraînerait des incohérences en production, des requêtes lentes, voire des pertes de données. Votre tutrice attend de vous une production rigoureuse, justifiée, et conforme aux conventions du métier.

Ce TP synthétise l'ensemble des règles vues dans le module. Il vous mettra face à des cas variés : associations binaires de toutes cardinalités, association réflexive sur les catégories, identifiant relatif sur les exemplaires, et un cas d'héritage entre adhérents et personnel.

### Objectifs du TP

À l'issue de ce TP, vous serez capable de :

- Analyser un MCD complet et y identifier chaque construction nécessitant une règle de conversion spécifique
- Appliquer les huit règles du module dans le contexte d'un cas réaliste
- Justifier vos choix de conversion lorsque plusieurs options sont possibles
- Produire une notation textuelle MLD propre et complète
- Générer le DDL associé compatible MySQL et PostgreSQL

### Durée estimée

Entre 2 heures et 3 heures, selon votre rythme et le niveau de détail apporté aux justifications.

### Prérequis techniques

- Maîtrise des règles 1 à 8 vues dans le module
- Connaissance de la syntaxe DDL SQL standard
- Un éditeur de texte ou un IDE permettant la coloration syntaxique
- Optionnellement : un outil de modélisation comme JMerise ou Looping pour valider visuellement

## Le MCD à convertir

Voici le MCD complet fourni par l'équipe d'analyse. Prenez le temps de bien l'étudier avant de commencer.

```mermaid
classDiagram
    direction TB
    
    class PERSONNE {
        id_personne
        nom
        prenom
        email
        date_naissance
    }
    class ADHERENT {
        numero_adherent
        date_inscription
        statut
    }
    class BIBLIOTHECAIRE {
        matricule
        date_embauche
        grade
    }
    class CATEGORIE {
        id_categorie
        libelle
    }
    class OUVRAGE {
        isbn
        titre
        annee_publication
        resume
    }
    class EXEMPLAIRE {
        num_exemplaire
        etat
        date_acquisition
    }
    class AUTEUR {
        id_auteur
        nom_auteur
        prenom_auteur
        nationalite
    }
    class EDITEUR {
        id_editeur
        nom_editeur
        ville
    }
    class EMPRUNT {
        id_emprunt
        date_emprunt
        date_retour_prevue
        date_retour_effective
    }
    class RESERVATION {
        id_reservation
        date_reservation
    }
    
    PERSONNE <|-- ADHERENT
    PERSONNE <|-- BIBLIOTHECAIRE
    
    CATEGORIE "0,1" -- "0,n" CATEGORIE : "parent_de"
    OUVRAGE "1,n" -- "1,1" CATEGORIE : "appartient_a"
    OUVRAGE "1,n" -- "1,1" EDITEUR : "est_edite_par"
    OUVRAGE "0,n" -- "1,n" AUTEUR : "ecrit_par"
    
    OUVRAGE "1,1" -- "1,n" EXEMPLAIRE : "decline_en"
    
    ADHERENT "0,n" -- "0,n" EXEMPLAIRE : "emprunte"
    BIBLIOTHECAIRE "0,n" -- "0,n" EMPRUNT : "valide"
    EMPRUNT "1,1" -- "1,1" ADHERENT : "concerne_adherent"
    EMPRUNT "1,1" -- "1,1" EXEMPLAIRE : "concerne_exemplaire"
    
    ADHERENT "0,n" -- "0,n" OUVRAGE : "reserve"
```

**Précisions sémantiques importantes** fournies par l'équipe d'analyse :

1. Les PERSONNE de la bibliothèque sont soit des ADHERENT, soit des BIBLIOTHECAIRE. Une même personne ne peut pas être les deux. On souhaite pouvoir lister facilement toutes les personnes du système et référencer une personne quelconque depuis d'autres tables.

2. La catégorie a une structure hiérarchique : "Littérature française" peut être une sous-catégorie de "Littérature", elle-même sous "Toutes catégories". Une catégorie a au plus une catégorie parente. La racine n'a pas de parent.

3. L'EXEMPLAIRE est numéroté par rapport à l'OUVRAGE : l'exemplaire 1 du livre A n'est pas le même que l'exemplaire 1 du livre B. Le num_exemplaire est donc relatif à l'ouvrage.

4. Lorsqu'un ADHERENT emprunte un EXEMPLAIRE, c'est consigné dans un EMPRUNT. L'EMPRUNT porte la date d'emprunt, la date de retour prévue, et la date de retour effective (nulle tant que non rendu). Un BIBLIOTHECAIRE valide chaque emprunt.

5. Un ADHERENT peut RESERVER un OUVRAGE (pas un exemplaire spécifique), avec une date de réservation.

## Étape 1 : Identification des entités et application de la règle 1

### 1.1 Lister les entités

Avant tout, identifiez méthodiquement chaque entité du MCD et listez ses propriétés. C'est un travail simple mais qui pose les fondations du reste.

**À faire** :

- Énumérez les 10 entités du MCD
- Pour chacune, indiquez son identifiant et ses propriétés
- Appliquez la règle 1 et produisez la première version du MLD textuel (sans les associations)

### 1.2 Lister les associations

Identifiez chaque association du MCD et classez-la dans la bonne catégorie :

- Associations binaires un à plusieurs
- Associations binaires plusieurs à plusieurs
- Associations binaires un à un
- Associations réflexives
- Hiérarchies d'héritage
- Identifiants relatifs / entités faibles

Cette classification vous permettra de savoir quelle règle appliquer pour chaque cas.

## Étape 2 : Traitement de l'héritage PERSONNE/ADHERENT/BIBLIOTHECAIRE

### 2.1 Choix de la stratégie

Trois stratégies sont possibles pour l'héritage (règle 7). Compte tenu des précisions de l'équipe d'analyse (notamment la nécessité de référencer une personne quelconque depuis d'autres tables), choisissez la stratégie la plus adaptée.

**À faire** :

- Justifiez votre choix en deux ou trois phrases
- Produisez les tables résultantes en notation textuelle MLD

### 2.2 Implications sur les autres associations

Une fois la stratégie choisie, les associations qui pointent vers ADHERENT ou BIBLIOTHECAIRE (emprunt, validation, réservation) doivent référencer la bonne clé primaire. Identifiez la clé qui sera utilisée dans chaque cas.

## Étape 3 : Traitement de l'association réflexive sur CATEGORIE

### 3.1 Analyse de la cardinalité

L'association "parent_de" sur CATEGORIE est une réflexive (0,1) à (0,n). Une catégorie a au plus un parent, et peut avoir plusieurs enfants.

**À faire** :

- Appliquez la règle 6 cas 1
- Produisez la table CATEGORIE complète en notation textuelle MLD
- Veillez à choisir un nom explicite pour la clé étrangère

## Étape 4 : Traitement de l'identifiant relatif sur EXEMPLAIRE

### 4.1 Application de la règle 8

EXEMPLAIRE est une entité faible : son identifiant num_exemplaire est relatif à l'ouvrage. L'association "decline_en" entre OUVRAGE et EXEMPLAIRE est de cardinalité (1,1) à (1,n), et il s'agit d'une composition forte.

**À faire** :

- Appliquez la règle 8
- Produisez la table EXEMPLAIRE en notation textuelle MLD

## Étape 5 : Traitement des autres associations binaires

### 5.1 Associations un à plusieurs

Plusieurs associations sont de type un à plusieurs (règle 2) :

- OUVRAGE - CATEGORIE
- OUVRAGE - EDITEUR
- EMPRUNT - ADHERENT
- EMPRUNT - EXEMPLAIRE

**À faire** :

- Pour chaque association, identifiez le sens de migration de la clé étrangère
- Complétez les tables correspondantes en notation textuelle MLD

### 5.2 Associations plusieurs à plusieurs

Deux associations sont de type plusieurs à plusieurs (règle 3) :

- OUVRAGE - AUTEUR (un livre peut avoir plusieurs auteurs, un auteur écrit plusieurs livres)
- ADHERENT - OUVRAGE (la réservation, qui porte une date)
- BIBLIOTHECAIRE - EMPRUNT (la validation, plusieurs bibliothécaires peuvent valider plusieurs emprunts)

**À faire** :

- Pour chaque association, créez la table de jonction adéquate
- Donnez un nom signifiant à chaque table de jonction
- Précisez les clés primaires composées et les clés étrangères

<note>
L'association RESERVATION peut être traitée de deux façons : comme une table de jonction simple entre ADHERENT et OUVRAGE, ou comme une entité à part entière avec son propre identifiant technique. Justifiez votre choix dans la correction.
</note>

## Étape 6 : Production du MLD complet et du DDL

### 6.1 MLD textuel complet

Rassemblez tout votre travail dans un MLD textuel complet, tables listées dans un ordre logique (tables sans FK en premier, puis tables avec FK ensuite). Cela facilite la lecture et la génération du DDL.

### 6.2 DDL compatible MySQL et PostgreSQL

Produisez le script DDL complet : tous les `CREATE TABLE`, toutes les contraintes (PK, FK, NOT NULL, UNIQUE, CHECK). Veillez à respecter les conventions :

- Maximum 80 caractères par ligne
- Nommage explicite des contraintes (fk_table_colonne, chk_..., etc.)
- Compatibilité MySQL et PostgreSQL
- Comportements référentiels (ON DELETE, ON UPDATE) appropriés

## Correction du TP {collapsible="true"}

### Étape 1 - Identification

**Liste des entités** (10 entités) :

1. PERSONNE
2. ADHERENT
3. BIBLIOTHECAIRE
4. CATEGORIE
5. OUVRAGE
6. EXEMPLAIRE
7. AUTEUR
8. EDITEUR
9. EMPRUNT
10. RESERVATION (notée dans le MCD mais qui peut être traitée différemment, voir étape 5.2)

**Application de la règle 1 (tables sans liens) :**

```text
PERSONNE (#id_personne, nom, prenom, email, date_naissance)
ADHERENT (#numero_adherent, date_inscription, statut)
BIBLIOTHECAIRE (#matricule, date_embauche, grade)
CATEGORIE (#id_categorie, libelle)
OUVRAGE (#isbn, titre, annee_publication, resume)
EXEMPLAIRE (#num_exemplaire, etat, date_acquisition)
AUTEUR (#id_auteur, nom_auteur, prenom_auteur, nationalite)
EDITEUR (#id_editeur, nom_editeur, ville)
EMPRUNT (#id_emprunt, date_emprunt, date_retour_prevue,
         date_retour_effective)
```

**Classification des associations** :

| Association | Type | Règle |
|-------------|------|-------|
| PERSONNE→ADHERENT,BIBLIOTHECAIRE | Héritage | Règle 7 |
| CATEGORIE - CATEGORIE (parent_de) | Réflexive (0,1)-(0,n) | Règle 6 cas 1 |
| OUVRAGE - EXEMPLAIRE (decline_en) | Identifiant relatif | Règle 8 |
| OUVRAGE - CATEGORIE | (1,n)-(1,1) | Règle 2 |
| OUVRAGE - EDITEUR | (1,n)-(1,1) | Règle 2 |
| EMPRUNT - ADHERENT | (1,1)-(1,n implicite) | Règle 2 |
| EMPRUNT - EXEMPLAIRE | (1,1)-(0,n implicite) | Règle 2 |
| OUVRAGE - AUTEUR | (0,n)-(1,n) | Règle 3 |
| ADHERENT - OUVRAGE (réserve) | (0,n)-(0,n) avec propriété | Règle 3 |
| BIBLIOTHECAIRE - EMPRUNT (valide) | (0,n)-(0,n) | Règle 3 |

### Étape 2 - Héritage PERSONNE

**Stratégie choisie : Table per Subclass (stratégie 2).**

**Justification** : la spécification mentionne explicitement deux exigences qui orientent ce choix :

1. "Pouvoir lister facilement toutes les personnes" : la table PERSONNE conservée permet un `SELECT *` simple sur l'ensemble des personnes.
2. "Référencer une personne quelconque depuis d'autres tables" : un id_personne commun est nécessaire, ce que seule la stratégie 2 offre nativement.

**Tables résultantes** :

```text
PERSONNE (#id_personne, nom, prenom, email, date_naissance)
ADHERENT (#%id_personne => PERSONNE,
          numero_adherent, date_inscription, statut)
BIBLIOTHECAIRE (#%id_personne => PERSONNE,
                matricule, date_embauche, grade)
```

**Implications** : les associations qui ciblaient ADHERENT ou BIBLIOTHECAIRE vont désormais utiliser id_personne (via les tables filles). On garde numero_adherent et matricule comme attributs métier, mais c'est id_personne qui sert de PK technique pour les relations.

### Étape 3 - Réflexive sur CATEGORIE

Application de la règle 6 cas 1 (réflexive avec un côté à cardinalité 1) :

```text
CATEGORIE (#id_categorie, libelle,
           %id_categorie_parent => CATEGORIE)
```

La FK id_categorie_parent peut être NULL (cas de la catégorie racine, conformément à la cardinalité minimale 0).

### Étape 4 - Identifiant relatif sur EXEMPLAIRE

Application de la règle 8 :

```text
EXEMPLAIRE (#%isbn => OUVRAGE,
            #num_exemplaire,
            etat, date_acquisition)
```

La clé primaire est composée de (isbn, num_exemplaire). isbn est aussi clé étrangère vers OUVRAGE. Cette structure garantit que chaque exemplaire est uniquement identifié dans le contexte de son ouvrage.

### Étape 5 - Autres associations

**Associations un à plusieurs (règle 2) :**

OUVRAGE est côté (1,1) face à CATEGORIE et à EDITEUR : ces deux clés étrangères migrent dans OUVRAGE.

EMPRUNT est côté (1,1) face à ADHERENT et à EXEMPLAIRE : ces clés étrangères migrent dans EMPRUNT.

```text
OUVRAGE (#isbn, titre, annee_publication, resume,
         %id_categorie => CATEGORIE,
         %id_editeur => EDITEUR)

EMPRUNT (#id_emprunt, date_emprunt, date_retour_prevue,
         date_retour_effective,
         %id_personne_adherent => ADHERENT,
         %isbn => OUVRAGE, %num_exemplaire)
-- Note : FK composée vers EXEMPLAIRE(isbn, num_exemplaire)
```

**Associations plusieurs à plusieurs (règle 3) :**

OUVRAGE - AUTEUR :

```text
ECRITURE (#%isbn => OUVRAGE,
          #%id_auteur => AUTEUR)
```

ADHERENT - OUVRAGE (réservation) :

```text
RESERVATION (#%id_personne_adherent => ADHERENT,
             #%isbn => OUVRAGE,
             #date_reservation)
```

J'ai inclus date_reservation dans la clé primaire pour permettre à un même adhérent de réserver le même ouvrage plusieurs fois à des moments différents. Variante possible : utiliser un id_reservation technique.

BIBLIOTHECAIRE - EMPRUNT (validation) :

```text
VALIDATION (#%id_personne_biblio => BIBLIOTHECAIRE,
            #%id_emprunt => EMPRUNT,
            date_validation)
```

### Étape 6.1 - MLD complet

```text
-- Tables sans FK
PERSONNE (#id_personne, nom, prenom, email, date_naissance)
CATEGORIE (#id_categorie, libelle,
           %id_categorie_parent => CATEGORIE)
AUTEUR (#id_auteur, nom_auteur, prenom_auteur, nationalite)
EDITEUR (#id_editeur, nom_editeur, ville)

-- Tables filles d'héritage
ADHERENT (#%id_personne => PERSONNE,
          numero_adherent, date_inscription, statut)
BIBLIOTHECAIRE (#%id_personne => PERSONNE,
                matricule, date_embauche, grade)

-- Ouvrages et exemplaires
OUVRAGE (#isbn, titre, annee_publication, resume,
         %id_categorie => CATEGORIE,
         %id_editeur => EDITEUR)
EXEMPLAIRE (#%isbn => OUVRAGE,
            #num_exemplaire,
            etat, date_acquisition)

-- Tables de jonction et opérations
ECRITURE (#%isbn => OUVRAGE,
          #%id_auteur => AUTEUR)

EMPRUNT (#id_emprunt, date_emprunt, date_retour_prevue,
         date_retour_effective,
         %id_personne_adherent => ADHERENT,
         %isbn, %num_exemplaire => EXEMPLAIRE)

VALIDATION (#%id_personne_biblio => BIBLIOTHECAIRE,
            #%id_emprunt => EMPRUNT,
            date_validation)

RESERVATION (#%id_personne_adherent => ADHERENT,
             #%isbn => OUVRAGE,
             #date_reservation)
```

### Étape 6.2 - DDL complet compatible MySQL et PostgreSQL

```sql
-- Tables sans dépendances FK

CREATE TABLE personne (
    id_personne INT PRIMARY KEY,
    nom VARCHAR(80) NOT NULL,
    prenom VARCHAR(80) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    date_naissance DATE
);

CREATE TABLE auteur (
    id_auteur INT PRIMARY KEY,
    nom_auteur VARCHAR(80) NOT NULL,
    prenom_auteur VARCHAR(80),
    nationalite VARCHAR(50)
);

CREATE TABLE editeur (
    id_editeur INT PRIMARY KEY,
    nom_editeur VARCHAR(100) NOT NULL,
    ville VARCHAR(80)
);

-- Catégorie avec auto-référence

CREATE TABLE categorie (
    id_categorie INT PRIMARY KEY,
    libelle VARCHAR(100) NOT NULL,
    id_categorie_parent INT,
    CONSTRAINT fk_categorie_parent
        FOREIGN KEY (id_categorie_parent)
        REFERENCES categorie(id_categorie)
);

-- Tables filles d'héritage

CREATE TABLE adherent (
    id_personne INT PRIMARY KEY,
    numero_adherent VARCHAR(20) NOT NULL UNIQUE,
    date_inscription DATE NOT NULL,
    statut VARCHAR(20) NOT NULL,
    CONSTRAINT fk_adherent_personne
        FOREIGN KEY (id_personne)
        REFERENCES personne(id_personne)
        ON DELETE CASCADE
);

CREATE TABLE bibliothecaire (
    id_personne INT PRIMARY KEY,
    matricule VARCHAR(15) NOT NULL UNIQUE,
    date_embauche DATE NOT NULL,
    grade VARCHAR(30),
    CONSTRAINT fk_bibliothecaire_personne
        FOREIGN KEY (id_personne)
        REFERENCES personne(id_personne)
        ON DELETE CASCADE
);

-- Ouvrages

CREATE TABLE ouvrage (
    isbn VARCHAR(13) PRIMARY KEY,
    titre VARCHAR(200) NOT NULL,
    annee_publication INT,
    resume TEXT,
    id_categorie INT NOT NULL,
    id_editeur INT NOT NULL,
    CONSTRAINT fk_ouvrage_categorie
        FOREIGN KEY (id_categorie)
        REFERENCES categorie(id_categorie),
    CONSTRAINT fk_ouvrage_editeur
        FOREIGN KEY (id_editeur)
        REFERENCES editeur(id_editeur)
);

-- Exemplaires (identifiant relatif)

CREATE TABLE exemplaire (
    isbn VARCHAR(13) NOT NULL,
    num_exemplaire INT NOT NULL,
    etat VARCHAR(20) NOT NULL,
    date_acquisition DATE NOT NULL,
    PRIMARY KEY (isbn, num_exemplaire),
    CONSTRAINT fk_exemplaire_ouvrage
        FOREIGN KEY (isbn)
        REFERENCES ouvrage(isbn)
        ON DELETE CASCADE
);

-- Auteur d'un ouvrage (N:N)

CREATE TABLE ecriture (
    isbn VARCHAR(13) NOT NULL,
    id_auteur INT NOT NULL,
    PRIMARY KEY (isbn, id_auteur),
    CONSTRAINT fk_ecriture_ouvrage
        FOREIGN KEY (isbn)
        REFERENCES ouvrage(isbn)
        ON DELETE CASCADE,
    CONSTRAINT fk_ecriture_auteur
        FOREIGN KEY (id_auteur)
        REFERENCES auteur(id_auteur)
);

-- Emprunts

CREATE TABLE emprunt (
    id_emprunt INT PRIMARY KEY,
    date_emprunt DATE NOT NULL,
    date_retour_prevue DATE NOT NULL,
    date_retour_effective DATE,
    id_personne_adherent INT NOT NULL,
    isbn VARCHAR(13) NOT NULL,
    num_exemplaire INT NOT NULL,
    CONSTRAINT fk_emprunt_adherent
        FOREIGN KEY (id_personne_adherent)
        REFERENCES adherent(id_personne),
    CONSTRAINT fk_emprunt_exemplaire
        FOREIGN KEY (isbn, num_exemplaire)
        REFERENCES exemplaire(isbn, num_exemplaire),
    CONSTRAINT chk_emprunt_dates
        CHECK (date_retour_prevue >= date_emprunt)
);

-- Validation par bibliothécaire (N:N)

CREATE TABLE validation (
    id_personne_biblio INT NOT NULL,
    id_emprunt INT NOT NULL,
    date_validation TIMESTAMP NOT NULL,
    PRIMARY KEY (id_personne_biblio, id_emprunt),
    CONSTRAINT fk_validation_biblio
        FOREIGN KEY (id_personne_biblio)
        REFERENCES bibliothecaire(id_personne),
    CONSTRAINT fk_validation_emprunt
        FOREIGN KEY (id_emprunt)
        REFERENCES emprunt(id_emprunt)
        ON DELETE CASCADE
);

-- Réservation d'ouvrage

CREATE TABLE reservation (
    id_personne_adherent INT NOT NULL,
    isbn VARCHAR(13) NOT NULL,
    date_reservation TIMESTAMP NOT NULL,
    PRIMARY KEY (id_personne_adherent, isbn, date_reservation),
    CONSTRAINT fk_reservation_adherent
        FOREIGN KEY (id_personne_adherent)
        REFERENCES adherent(id_personne),
    CONSTRAINT fk_reservation_ouvrage
        FOREIGN KEY (isbn)
        REFERENCES ouvrage(isbn)
);
```

### Points clés de la correction

1. **Ordre des tables** : les tables sans FK sont créées en premier (personne, auteur, editeur), puis les tables avec FK simples (catégorie, ouvrage), enfin les tables avec FK composées (exemplaire, emprunt). Cet ordre permet une exécution propre du script sans erreur de contrainte.

2. **ON DELETE CASCADE** appliqué pour les compositions fortes : supprimer un ouvrage supprime ses exemplaires, supprimer une personne supprime son enregistrement adherent/bibliothecaire. À l'inverse, les FK informationnelles (vers éditeur, catégorie, etc.) n'ont pas de CASCADE.

3. **Contraintes nommées** explicitement : c'est essentiel pour la maintenance, notamment quand il faut désactiver temporairement une contrainte ou la modifier.

4. **Polymorphisme partiel** : avec la stratégie 2 d'héritage, il est possible de référencer une personne quelconque via id_personne. C'est ce qui se passe dans EMPRUNT.id_personne_adherent : la FK pointe formellement vers adherent, mais on aurait pu aussi imaginer une FK vers personne avec une contrainte applicative que ce soit un adhérent. Le choix retenu (FK vers adherent) est plus rigoureux car contrôlable au niveau SGBD.

5. **Représentation graphique du MLD final** :

```mermaid
erDiagram
    PERSONNE ||--o| ADHERENT : "est_un"
    PERSONNE ||--o| BIBLIOTHECAIRE : "est_un"
    CATEGORIE ||--o{ CATEGORIE : "parent_de"
    CATEGORIE ||--o{ OUVRAGE : "classe"
    EDITEUR ||--o{ OUVRAGE : "publie"
    OUVRAGE ||--o{ EXEMPLAIRE : "decline_en"
    OUVRAGE ||--o{ ECRITURE : ""
    AUTEUR ||--o{ ECRITURE : ""
    ADHERENT ||--o{ EMPRUNT : "emprunte"
    EXEMPLAIRE ||--o{ EMPRUNT : "est_emprunte"
    EMPRUNT ||--o{ VALIDATION : ""
    BIBLIOTHECAIRE ||--o{ VALIDATION : "valide"
    ADHERENT ||--o{ RESERVATION : "réserve"
    OUVRAGE ||--o{ RESERVATION : "est_réservé"
```

Félicitations pour avoir mené ce TP complet à bien. Vous avez désormais une expérience concrète de la conversion d'un MCD substantiel vers un MLD propre, prêt pour l'implémentation. Ce type de cas est très représentatif de ce que vous rencontrerez en entreprise.

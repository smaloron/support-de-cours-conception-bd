# Conversion des associations binaires

## Introduction

Vous avez vu dans la partie précédente comment transformer des entités isolées en tables. Mais une base de données sans liens entre ses tables ressemble à une bibliothèque où les livres seraient rangés au hasard, sans système de référencement : chaque livre existe, mais aucun moyen de les organiser ou de les retrouver. Les associations sont précisément ce qui donne du sens à votre base, ce qui permet de répondre à des questions comme "quels livres ont été empruntés par Jean Dupont ?" ou "quelles commandes ce client a-t-il passées le mois dernier ?".

Pensez à un réseau social : un compte utilisateur isolé ne raconte rien. Ce sont les amitiés, les publications partagées, les commentaires postés qui font vivre la plateforme. En base de données, ce sont les clés étrangères et les tables de jonction qui matérialisent ces liens.

Dans cette partie, vous découvrirez les trois cas d'associations binaires que vous rencontrerez dans 95% de vos projets : un à plusieurs, plusieurs à plusieurs, et un à un. Chacun a sa règle de conversion propre. Une fois ces trois règles maîtrisées, vous serez capable de gérer la majorité des MCD que la vie professionnelle vous présentera.

### Règle 2 : association un à plusieurs (x,1) ↔ (x,n)

Imaginez une boutique. Un client peut passer plusieurs commandes, mais chaque commande appartient à un seul client. C'est l'archétype de l'association un à plusieurs, sans doute la plus fréquente dans le monde réel. Le défi : comment représenter ce lien dans deux tables ?

La règle 2 répond à cette question avec élégance. Elle exploite le mécanisme central du modèle relationnel : la clé étrangère.

<tip>
<b>Règle 2 - Association (x,1) ↔ (x,n)</b><br/>
La clé primaire de la table côté (x,n) migre comme clé étrangère dans la table côté (x,1). Aucune nouvelle table n'est créée. Si l'association porte des propriétés, elles sont ajoutées dans la table côté (x,1).
</tip>

Cette règle peut prêter à confusion la première fois, car on a souvent l'intuition contraire. Décomposons-la pour bien la comprendre.

Le sens de migration s'explique par la cardinalité maximale. Du côté (x,1), une occurrence est liée à **au plus une** occurrence de l'autre côté. Donc, on peut stocker dans cette ligne l'identifiant unique de l'occurrence liée : une seule case suffit. À l'inverse, du côté (x,n), une occurrence peut être liée à plusieurs occurrences de l'autre côté : impossible de stocker plusieurs identifiants dans une seule case de la table (sinon on viole la première forme normale).

Pour mémoriser le sens de migration, retenez cette phrase :

> *"La clé étrangère va toujours du côté du 1"*

C'est-à-dire : la table dont une occurrence ne peut être liée qu'à une seule occurrence de l'autre côté est celle qui reçoit la clé étrangère.

Voici une visualisation du mécanisme :

```mermaid
classDiagram
    direction LR
    class CLIENT {
        client_id
        last_name
        first_name
    }
    class ORDER {
        order_id
        order_date
    }
    CLIENT "1,1" -- "0,n" ORDER : passe
```

Et après conversion :

```mermaid
erDiagram
    CLIENT ||--o{ ORDER : "passe"
    CLIENT {
        int client_id PK
        string last_name
        string first_name
    }
    ORDER {
        int order_id PK
        date order_date
        int client_id FK
    }
```

La table ORDER a gagné l'attribut client_id en tant que clé étrangère. C'est la trace de l'association "passe" dans le MLD.

#### Exemple pratique {id="exemple-pratique-un-a-plusieurs"}

Prenons un MCD concret : un éditeur publie plusieurs livres, mais chaque livre est publié par un seul éditeur.

```mermaid
classDiagram
    direction LR
    class EDITEUR {
        id_editeur
        nom_editeur
        ville
    }
    class LIVRE {
        isbn
        titre
        annee_edition
    }
    EDITEUR "1,n" -- "1,1" LIVRE : publie
```

Application de la règle 2 :

1. Les deux entités deviennent deux tables (règle 1) : EDITEUR et LIVRE
2. La cardinalité est (1,n) côté EDITEUR et (1,1) côté LIVRE
3. La clé primaire de EDITEUR (côté n) migre comme clé étrangère dans LIVRE (côté 1)

Le MLD obtenu :

```text
EDITEUR (#id_editeur, nom_editeur, ville)
LIVRE (#isbn, titre, annee_edition, %id_editeur => EDITEUR)
```

Et le DDL correspondant, compatible MySQL et PostgreSQL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE editeur (
    id_editeur INT PRIMARY KEY,
    nom_editeur VARCHAR(100) NOT NULL,
    ville VARCHAR(80)
);

CREATE TABLE livre (
    isbn VARCHAR(13) PRIMARY KEY,
    titre VARCHAR(200) NOT NULL,
    annee_edition INT,
    id_editeur INT NOT NULL,
    CONSTRAINT fk_livre_editeur
        FOREIGN KEY (id_editeur)
        REFERENCES editeur(id_editeur)
);
```

Notez la contrainte NOT NULL sur id_editeur dans livre. Elle correspond à la cardinalité minimale (1,1) côté LIVRE : tout livre doit obligatoirement avoir un éditeur. Si la cardinalité minimale était (0,1), on autoriserait NULL.

<warning>
L'erreur classique consiste à inverser le sens de migration. Beaucoup d'étudiants ajoutent la clé étrangère du mauvais côté, par exemple en mettant isbn dans la table EDITEUR. Le résultat est désastreux : un éditeur ne pourrait référencer qu'un seul livre, ce qui contredit la cardinalité (1,n). Si vous hésitez, posez-vous la question "combien d'occurrences au maximum doit pouvoir référencer cette ligne ?" Si la réponse est "une seule", c'est ce côté qui reçoit la clé étrangère.
</warning>

Lorsque l'association porte des propriétés, elles migrent avec la clé étrangère dans la table côté (x,1). Par exemple, si l'association "publie" portait une propriété date_publication, on aurait :

```text
LIVRE (#isbn, titre, annee_edition, %id_editeur => EDITEUR, date_publication)
```

#### Exercice 3

Soit le MCD suivant :

```mermaid
classDiagram
    direction LR
    class SERVICE {
        code_service
        nom_service
        budget_annuel
    }
    class EMPLOYE {
        matricule
        nom
        prenom
        salaire
    }
    SERVICE "1,n" -- "1,1" EMPLOYE : appartient
```

L'association "appartient" indique qu'un service comporte plusieurs employés et qu'un employé appartient à un seul service.

Convertissez ce MCD en MLD en notation textuelle. Justifiez en une ou deux phrases le sens de migration de la clé étrangère.

##### Correction exercice 3 {collapsible="true"}

Le MLD obtenu est :

```text
SERVICE (#code_service, nom_service, budget_annuel)
EMPLOYE (#matricule, nom, prenom, salaire, %code_service => SERVICE)
```

**Justification du sens de migration** : la cardinalité maximale côté EMPLOYE est 1 (un employé appartient à exactement un service). Donc EMPLOYE peut stocker l'identifiant de son unique service dans une seule colonne, la clé étrangère code_service. À l'inverse, SERVICE ne peut pas stocker tous les matricules de ses employés dans une seule colonne, ce qui violerait la première forme normale.

DDL associé :

```sql
-- MySQL et PostgreSQL
CREATE TABLE service (
    code_service VARCHAR(10) PRIMARY KEY,
    nom_service VARCHAR(100) NOT NULL,
    budget_annuel DECIMAL(12,2)
);

CREATE TABLE employe (
    matricule VARCHAR(10) PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    salaire DECIMAL(8,2),
    code_service VARCHAR(10) NOT NULL,
    CONSTRAINT fk_employe_service
        FOREIGN KEY (code_service)
        REFERENCES service(code_service)
);
```

### Règle 3 : association plusieurs à plusieurs (x,n) ↔ (x,n)

Pensez à une plateforme de cours en ligne. Un étudiant peut s'inscrire à plusieurs cours, et un cours accueille plusieurs étudiants. Comment représenter ce lien ? Le mécanisme de la clé étrangère unique ne suffit plus : aucune des deux tables ne peut "absorber" l'autre. Il faut un autre mécanisme.

C'est ici qu'intervient la **table de jonction**, parfois appelée **table associative** ou **table de liaison**. C'est probablement la construction la plus emblématique du modèle relationnel.

<tip>
<b>Règle 3 - Association (x,n) ↔ (x,n)</b><br/>
Une nouvelle table est créée, appelée table de jonction. Elle contient comme clé primaire la concaténation des clés primaires des deux entités liées. Ces deux attributs sont aussi des clés étrangères. Les propriétés portées par l'association deviennent des attributs de cette nouvelle table.
</tip>

Cette table de jonction matérialise littéralement chaque lien individuel entre une occurrence d'une table et une occurrence de l'autre. Si un étudiant s'inscrit à trois cours, il y aura trois lignes dans la table de jonction, chacune avec son identifiant et l'identifiant d'un cours.

Visualisons cela :

```mermaid
classDiagram
    direction LR
    class ETUDIANT {
        id_etudiant
        nom
        prenom
    }
    class COURS {
        id_cours
        intitule
        duree
    }
    ETUDIANT "0,n" -- "0,n" COURS : "inscrit_a (date_inscription, note)"
```

Après conversion :

```mermaid
erDiagram
    ETUDIANT ||--o{ INSCRIPTION : "s_inscrit"
    COURS ||--o{ INSCRIPTION : "concerne"
    ETUDIANT {
        int id_etudiant PK
        string nom
        string prenom
    }
    COURS {
        int id_cours PK
        string intitule
        int duree
    }
    INSCRIPTION {
        int id_etudiant PK_FK
        int id_cours PK_FK
        date date_inscription
        decimal note
    }
```

La table INSCRIPTION a deux clés étrangères qui sont aussi sa clé primaire composée. Elle porte les propriétés de l'association : date_inscription et note.

#### Exemple pratique {id="exemple-pratique-plusieurs-a-plusieurs"}

Voici la notation textuelle correspondant au MCD ci-dessus :

```text
ETUDIANT (#id_etudiant, nom, prenom)
COURS (#id_cours, intitule, duree)
INSCRIPTION (#%id_etudiant => ETUDIANT,
             #%id_cours => COURS,
             date_inscription, note)
```

Le double symbole `#%` signale clairement que ces attributs sont à la fois clé primaire (en commun) et clé étrangère.

DDL associé :

```sql
-- MySQL et PostgreSQL
CREATE TABLE etudiant (
    id_etudiant INT PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL
);

CREATE TABLE cours (
    id_cours INT PRIMARY KEY,
    intitule VARCHAR(100) NOT NULL,
    duree INT
);

CREATE TABLE inscription (
    id_etudiant INT NOT NULL,
    id_cours INT NOT NULL,
    date_inscription DATE NOT NULL,
    note DECIMAL(4,2),
    PRIMARY KEY (id_etudiant, id_cours),
    CONSTRAINT fk_inscription_etudiant
        FOREIGN KEY (id_etudiant)
        REFERENCES etudiant(id_etudiant),
    CONSTRAINT fk_inscription_cours
        FOREIGN KEY (id_cours)
        REFERENCES cours(id_cours)
);
```

Observez la clause `PRIMARY KEY (id_etudiant, id_cours)` qui définit une clé primaire composée. Cette contrainte garantit qu'un étudiant ne peut pas s'inscrire deux fois au même cours. Si ce comportement est souhaité (par exemple en cas de redoublement), on utilise alors une clé primaire technique (id_inscription) et on ajoute une contrainte UNIQUE seulement si nécessaire.

<note>
<b>Nommage des tables de jonction</b> : plusieurs conventions existent.
<br/>1. Reprendre le nom de l'association (INSCRIPTION, COMMANDE_LIGNE).
<br/>2. Concaténer les noms des deux tables (ETUDIANT_COURS, CLIENT_PRODUIT).
<br/>3. Utiliser un nom métier signifiant (PANIER, RESERVATION).
<br/>L'option 1 ou 3 est généralement préférable car elle reflète une réalité métier. L'option 2 est utile quand la table de jonction ne porte aucune sémantique propre.
</note>

#### Exercice 4

Un site de critique de films permet à chaque utilisateur de noter plusieurs films, et un film peut être noté par plusieurs utilisateurs. Lorsqu'un utilisateur note un film, il enregistre une note de 0 à 10 et un commentaire optionnel.

```mermaid
classDiagram
    direction LR
    class UTILISATEUR {
        id_utilisateur
        pseudo
        email
    }
    class FILM {
        id_film
        titre
        annee_sortie
    }
    UTILISATEUR "0,n" -- "0,n" FILM : "note (note, commentaire)"
```

Produisez le MLD complet en notation textuelle et écrivez le DDL correspondant compatible MySQL et PostgreSQL.

##### Correction exercice 4 {collapsible="true"}

MLD attendu :

```text
UTILISATEUR (#id_utilisateur, pseudo, email)
FILM (#id_film, titre, annee_sortie)
NOTATION (#%id_utilisateur => UTILISATEUR,
          #%id_film => FILM,
          note, commentaire)
```

J'ai nommé la table de jonction NOTATION, plus métier qu'un simple UTILISATEUR_FILM.

DDL associé :

```sql
-- MySQL et PostgreSQL
CREATE TABLE utilisateur (
    id_utilisateur INT PRIMARY KEY,
    pseudo VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE film (
    id_film INT PRIMARY KEY,
    titre VARCHAR(200) NOT NULL,
    annee_sortie INT
);

CREATE TABLE notation (
    id_utilisateur INT NOT NULL,
    id_film INT NOT NULL,
    note DECIMAL(3,1) NOT NULL,
    commentaire TEXT,
    PRIMARY KEY (id_utilisateur, id_film),
    CONSTRAINT fk_notation_utilisateur
        FOREIGN KEY (id_utilisateur)
        REFERENCES utilisateur(id_utilisateur),
    CONSTRAINT fk_notation_film
        FOREIGN KEY (id_film)
        REFERENCES film(id_film),
    CONSTRAINT chk_note_range
        CHECK (note >= 0 AND note <= 10)
);
```

Points d'attention :

1. La contrainte CHECK sur la note permet de garantir l'intervalle 0 à 10. Cette contrainte fait partie du MPD plutôt que du MLD pur, mais elle est utile à montrer ici.
2. Le commentaire est optionnel (pas de NOT NULL).
3. La clé primaire composée garantit qu'un utilisateur ne peut noter un film qu'une seule fois.

### Règle 4 : association un à un (x,1) ↔ (x,1)

C'est probablement la règle la plus subtile, car elle offre plusieurs choix de conception. Imaginez un employé et son badge d'accès personnel : chaque employé a un badge, chaque badge appartient à un employé. C'est un cas typique d'association un à un.

Comment représenter cela ? Trois stratégies sont possibles, chacune ayant ses avantages.

<tip>
<b>Règle 4 - Association (x,1) ↔ (x,1)</b><br/>
Trois stratégies au choix selon le contexte :
<br/>1. <b>Fusion</b> : les deux entités sont fusionnées en une seule table.
<br/>2. <b>Migration de clé</b> : la clé primaire d'un côté migre dans l'autre comme clé étrangère, avec contrainte UNIQUE.
<br/>3. <b>Conservation des deux tables</b> avec clé étrangère dans l'une et contrainte UNIQUE.
</tip>

#### Stratégie 1 : fusion des deux tables

Cette stratégie consiste à réunir les deux entités en une seule table. Elle est pertinente lorsque :

- Les deux entités décrivent en réalité le même objet métier sous deux angles
- La cardinalité minimale est (1,1) des deux côtés (les deux occurrences sont toujours liées)
- On n'a pas besoin de manipuler les deux entités séparément

Exemple : une entité PERSONNE et une entité ADRESSE_PRINCIPALE, où chaque personne a exactement une adresse principale et chaque adresse principale est rattachée à une seule personne.

Avant fusion :

```mermaid
classDiagram
    direction LR
    class PERSONNE {
        id_personne
        nom
        prenom
    }
    class ADRESSE_PRINCIPALE {
        id_adresse
        rue
        ville
        code_postal
    }
    PERSONNE "1,1" -- "1,1" ADRESSE_PRINCIPALE : reside_a
```

Après fusion :

```text
PERSONNE (#id_personne, nom, prenom, rue, ville, code_postal)
```

L'identifiant secondaire (id_adresse) disparaît, ainsi que la table ADRESSE_PRINCIPALE.

#### Stratégie 2 : migration de clé avec UNIQUE

Lorsque l'on souhaite conserver les deux entités comme tables séparées (parce qu'elles ont une vie propre, ou pour des raisons de modularité), on fait migrer la clé primaire d'un côté vers l'autre comme dans la règle 2, mais en ajoutant une contrainte UNIQUE pour garantir le caractère un à un.

Le côté qui reçoit la clé étrangère est généralement celui dont la cardinalité minimale est (1,1) plutôt que (0,1).

```text
EMPLOYE (#matricule, nom, prenom)
BADGE (#numero_badge, date_creation, %matricule => EMPLOYE)
```

Avec la contrainte que matricule dans BADGE soit UNIQUE.

```sql
-- MySQL et PostgreSQL
CREATE TABLE employe (
    matricule VARCHAR(10) PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL
);

CREATE TABLE badge (
    numero_badge VARCHAR(15) PRIMARY KEY,
    date_creation DATE NOT NULL,
    matricule VARCHAR(10) NOT NULL UNIQUE,
    CONSTRAINT fk_badge_employe
        FOREIGN KEY (matricule)
        REFERENCES employe(matricule)
);
```

La contrainte UNIQUE sur matricule garantit qu'aucun employé ne peut avoir deux badges, respectant ainsi la cardinalité (1,1).

#### Stratégie 3 : conservation symétrique

Plus rare, cette stratégie conserve les deux tables sans fusion ni migration : chacune a sa clé primaire et le lien est géré par une clé étrangère avec UNIQUE dans l'une des deux. Concrètement, c'est très proche de la stratégie 2, à ceci près qu'on peut décider d'avoir des clés étrangères réciproques. Cette dernière option est rare et déconseillée dans la plupart des cas (risque d'incohérences).

#### Critères de choix entre les trois stratégies

[deflist]
[def title="Optionalité"]
Si la cardinalité minimale est (0,1) d'un côté, cela signifie que cette entité peut exister sans son partenaire. La fusion devient discutable. La migration de clé est préférable.
[/def]
[def title="Fréquence d'accès"]
Si l'on accède quasi-systématiquement aux deux ensembles d'attributs en même temps, la fusion évite une jointure et améliore les performances.
[/def]
[def title="Sémantique métier"]
Si les deux entités ont des cycles de vie distincts ou des règles métier propres, mieux vaut les garder séparées.
[/def]
[def title="Évolution future"]
Si la cardinalité pourrait devenir (1,n) dans le futur, garder les tables séparées simplifie l'évolution.
[/def]
[/deflist]

#### Exercice 5

Une plateforme RH gère des employés. Chaque employé doit obligatoirement avoir un dossier confidentiel contenant ses informations médicales et son contrat. Chaque dossier appartient à un seul employé. Les dossiers sont consultés rarement par rapport aux informations standard des employés.

```mermaid
classDiagram
    direction LR
    class EMPLOYE {
        matricule
        nom
        prenom
        poste
    }
    class DOSSIER_CONFIDENTIEL {
        id_dossier
        info_medicale
        numero_contrat
        salaire_negocie
    }
    EMPLOYE "1,1" -- "1,1" DOSSIER_CONFIDENTIEL : possede
```

Choisissez et justifiez la stratégie la plus appropriée, puis produisez le MLD correspondant.

##### Correction exercice 5 {collapsible="true"}

**Stratégie choisie : migration de clé avec UNIQUE (stratégie 2).**

**Justification** :

1. La fusion (stratégie 1) serait techniquement possible mais inappropriée car les deux entités ont des sémantiques très différentes : EMPLOYE contient des informations courantes, DOSSIER_CONFIDENTIEL des données sensibles à accès restreint.

2. Les données du dossier sont consultées rarement. Les fusionner avec EMPLOYE alourdirait chaque sélection et compliquerait les contrôles d'accès.

3. La séparation permet d'appliquer des permissions différentes sur les deux tables (par exemple, seuls les RH ont accès à DOSSIER_CONFIDENTIEL).

4. La stratégie 3 (symétrique) n'apporte rien ici et complique inutilement.

MLD obtenu :

```text
EMPLOYE (#matricule, nom, prenom, poste)
DOSSIER_CONFIDENTIEL (#id_dossier, info_medicale, numero_contrat,
                      salaire_negocie, %matricule => EMPLOYE)
```

Avec UNIQUE sur matricule dans DOSSIER_CONFIDENTIEL.

DDL :

```sql
-- MySQL et PostgreSQL
CREATE TABLE employe (
    matricule VARCHAR(10) PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    poste VARCHAR(80)
);

CREATE TABLE dossier_confidentiel (
    id_dossier INT PRIMARY KEY,
    info_medicale TEXT,
    numero_contrat VARCHAR(30) NOT NULL,
    salaire_negocie DECIMAL(10,2),
    matricule VARCHAR(10) NOT NULL UNIQUE,
    CONSTRAINT fk_dossier_employe
        FOREIGN KEY (matricule)
        REFERENCES employe(matricule)
);
```

## Exercice final

Vous travaillez sur un système de gestion d'une école de musique. Le MCD partiel suivant vous est fourni. Votre mission : convertir l'intégralité de ce MCD en MLD en appliquant les règles 1, 2, 3 et 4 vues dans cette partie. Pour chaque association convertie, indiquez explicitement la règle appliquée.

```mermaid
classDiagram
    direction LR
    class PROFESSEUR {
        id_prof
        nom
        prenom
        specialite
    }
    class COURS {
        id_cours
        intitule
        duree_min
    }
    class ELEVE {
        id_eleve
        nom
        prenom
        age
    }
    class SALLE {
        numero_salle
        capacite
    }
    class CV {
        id_cv
        annee_diplome
        experience
    }
    
    PROFESSEUR "1,n" -- "1,1" COURS : donne
    ELEVE "0,n" -- "1,n" COURS : "suit (date_inscription)"
    COURS "0,n" -- "1,1" SALLE : "se_deroule_dans"
    PROFESSEUR "1,1" -- "1,1" CV : possede
```

### Correction exercice final {collapsible="true"}

Analysons chaque association puis appliquons les règles.

**Étape 1 - Application de la règle 1 à toutes les entités :**

```text
PROFESSEUR (#id_prof, nom, prenom, specialite)
COURS (#id_cours, intitule, duree_min)
ELEVE (#id_eleve, nom, prenom, age)
SALLE (#numero_salle, capacite)
CV (#id_cv, annee_diplome, experience)
```

**Étape 2 - Association "donne" entre PROFESSEUR (1,n) et COURS (1,1) : règle 2.**

La clé primaire de PROFESSEUR (côté n) migre dans COURS (côté 1).

**Étape 3 - Association "suit" entre ELEVE (0,n) et COURS (1,n) : règle 3.**

Création d'une table de jonction. Nous allons l'appeler INSCRIPTION car elle a une vraie réalité métier.

**Étape 4 - Association "se_deroule_dans" entre COURS (0,n) et SALLE (1,1) : règle 2.**

La clé primaire de SALLE (côté n... attention, ici c'est COURS qui est côté n, donc c'est SALLE qui migre vers COURS).

Reformulons : COURS a la cardinalité (1,1) côté SALLE, ce qui signifie qu'un cours se déroule dans exactement une salle. SALLE a la cardinalité (0,n) côté COURS, ce qui signifie qu'une salle peut accueillir plusieurs cours (ou aucun). Donc la clé primaire de SALLE migre dans COURS.

**Étape 5 - Association "possede" entre PROFESSEUR (1,1) et CV (1,1) : règle 4.**

Trois options. Choisissons la stratégie 2 (migration de clé) car cela garde les deux tables séparées, ce qui peut être utile si le CV évolue indépendamment ou s'il est volumineux. Migrons id_prof dans CV avec UNIQUE.

**MLD complet final :**

```text
PROFESSEUR (#id_prof, nom, prenom, specialite)
SALLE (#numero_salle, capacite)
COURS (#id_cours, intitule, duree_min,
       %id_prof => PROFESSEUR,
       %numero_salle => SALLE)
ELEVE (#id_eleve, nom, prenom, age)
INSCRIPTION (#%id_eleve => ELEVE,
             #%id_cours => COURS,
             date_inscription)
CV (#id_cv, annee_diplome, experience,
    %id_prof => PROFESSEUR)
-- avec UNIQUE sur id_prof dans CV
```

Visualisation du résultat :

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

**Bilan des règles appliquées :**

| Association | Cardinalités | Règle | Action |
|-------------|--------------|-------|--------|
| donne | (1,n)-(1,1) | Règle 2 | id_prof dans COURS |
| suit | (0,n)-(1,n) | Règle 3 | Table INSCRIPTION |
| se_deroule_dans | (0,n)-(1,1) | Règle 2 | numero_salle dans COURS |
| possede | (1,1)-(1,1) | Règle 4 | id_prof dans CV + UNIQUE |

## Conclusion de la partie

Vous avez parcouru les trois règles les plus utilisées en pratique pour la conversion d'un MCD vers un MLD. La règle 2, qui traite l'association un à plusieurs, repose sur le principe simple de migration de la clé étrangère vers le côté unitaire de l'association. La règle 3, qui gère le plusieurs à plusieurs, introduit la notion centrale de table de jonction avec sa clé primaire composée. La règle 4, qui couvre le cas un à un, vous a montré qu'il n'existe pas toujours une seule bonne réponse : selon le contexte, vous pouvez choisir entre fusion, migration de clé ou conservation symétrique.

Ces trois règles couvrent l'écrasante majorité des situations professionnelles. Toutefois, il existe des cas particuliers qui demandent un traitement spécifique : associations à plus de deux entités, associations qu'une entité noue avec elle-même, hiérarchies de spécialisation, identifiants relatifs. C'est précisément ce que nous allons aborder dans la partie suivante, dédiée aux cas avancés.

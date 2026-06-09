# La notation UML pour la modélisation des données

## Introduction

Avez-vous déjà entendu un développeur Java parler de « modélisation
métier » en sortant des diagrammes pleins de classes ? Bienvenue
dans le monde d'UML. UML (Unified Modeling Language) n'a pas été
créé pour les bases de données : il a été pensé en 1997 pour
représenter des architectures logicielles orientées objet. Mais
voilà : lorsque vous modélisez une classe Java avec ses attributs
et ses méthodes, vous êtes en réalité très proche d'une entité
MERISE. Du coup, UML s'est progressivement imposé comme une
notation parfaitement valide pour décrire un modèle de données,
particulièrement dans les équipes habituées à l'orienté objet.

Cette partie vous donne les clés pour lire et produire un diagramme
de classes UML appliqué à la modélisation de données. C'est une
compétence très demandée en entreprise, notamment dans les
environnements Java, .NET, et plus généralement chez les
architectes qui pensent en termes de domaine métier (DDD, *Domain
Driven Design*) plutôt qu'en termes de tables.

### Le diagramme de classes UML appliqué aux données

Imaginez que vous deviez décrire une voiture à un mécanicien et à
un comptable en même temps. Le mécanicien voudra savoir comment
elle fonctionne (méthodes), le comptable voudra savoir combien elle
coûte (attributs). UML résout cette tension en rangeant les deux
types d'information dans des compartiments distincts à l'intérieur
d'un même rectangle. Pour la modélisation de données, on ne s'en
sert essentiellement que pour les attributs : les méthodes sont
généralement omises ou laissées vides.

Voici la structure standard d'une classe UML :

```mermaid
classDiagram
    class Client {
        +Long id
        +String nom
        +String email
        +Date dateInscription
    }
    class Commande {
        +Long id
        +Date dateCommande
        +BigDecimal montantTotal
    }
    Client "1" --> "0..*" Commande : passe
```

Trois compartiments composent une classe UML complète :

1. **Nom de la classe** : en haut, généralement en gras et en
   PascalCase (chaque mot avec une majuscule, sans séparateur). On
   peut y trouver des marqueurs comme `<<entity>>` pour signaler
   qu'il s'agit d'une entité persistante.

2. **Attributs** : au milieu, avec leur visibilité (`+` public,
   `-` privé, `#` protégé), leur nom, et leur type. Pour la
   modélisation de données pure, on note souvent juste le type SQL
   ou un type abstrait (`String`, `Integer`, `Date`).

3. **Méthodes (opérations)** : en bas. **Pour la modélisation de
   données, ce compartiment est souvent vide ou absent**. Il
   reprend sa pertinence dans le contexte ORM (mapping
   objet-relationnel) où chaque entité porte aussi des méthodes
   métier.

Le formalisme UML offre des éléments très expressifs absents des
autres notations :

- **Visibilité explicite** des attributs (utile dans un contexte
  ORM)
- **Types détaillés** : on peut écrire `Map<String, Integer>` ou
  `List<Adresse>`, ce qui est plus expressif qu'un VARCHAR
- **Stéréotypes** : `<<entity>>`, `<<embedded>>`, `<<enum>>` pour
  enrichir le sens
- **Annotations** comme `{unique}`, `{nullable=false}` pour
  préciser les contraintes

#### Exemple pratique {id="exemple-pratique-1"}

Modélisons un système de gestion de bibliothèque en UML, avec un
niveau de détail proche d'une implémentation Java avec JPA :

```mermaid
classDiagram
    class Livre {
        -Long id
        -String isbn
        -String titre
        -Integer anneePublication
        +getTitre() String
    }
    class Auteur {
        -Long id
        -String nom
        -String prenom
        -LocalDate dateNaissance
    }
    class Emprunt {
        -Long id
        -LocalDate dateEmprunt
        -LocalDate dateRetour
        +estEnRetard() Boolean
    }
    class Lecteur {
        -Long id
        -String nom
        -String email
    }

    Livre "1..*" -- "1..*" Auteur : ecrit_par
    Lecteur "1" -- "0..*" Emprunt : effectue
    Livre "1" -- "0..*" Emprunt : concerne
```

Observations sur ce diagramme :

- Les **attributs sont en visibilité privée** (`-`), ce qui est
  cohérent avec la pratique de l'encapsulation en orienté objet.
  Ils seront accédés via des getters/setters générés par l'IDE.
- L'attribut `id` apparaît partout sans qu'on précise qu'il s'agit
  d'une clé primaire. Convention : en UML, on souligne parfois
  l'attribut identifiant pour le distinguer.
- Quelques **méthodes** sont incluses pour illustrer (`getTitre()`,
  `estEnRetard()`). Sur un schéma purement orienté données, on les
  omettrait.
- L'association `ecrit_par` est en `1..* -- 1..*` (un livre est
  écrit par au moins un auteur, un auteur écrit au moins un
  livre), ce qui correspond à un `(1,n) -- (1,n)` MERISE.

#### Exercice 1

Voici un diagramme UML représentant une partie du domaine d'une
application de gestion de tickets de support. Identifiez :

1. Les classes représentées
2. Les attributs de chaque classe
3. Les multiplicités exprimées par chaque association
4. Les méthodes éventuellement présentes (et dites si elles vous
   semblent utiles dans un contexte de modélisation purement
   donnée)

```mermaid
classDiagram
    class Ticket {
        -Long id
        -String sujet
        -String description
        -String statut
        -LocalDateTime dateCreation
        +fermer() void
        +reouvrir() void
    }
    class Utilisateur {
        -Long id
        -String email
        -String nom
    }
    class Categorie {
        -Long id
        -String libelle
    }
    class Commentaire {
        -Long id
        -String texte
        -LocalDateTime dateAjout
    }

    Utilisateur "1" -- "0..*" Ticket : ouvre
    Ticket "1" -- "0..*" Commentaire : recoit
    Utilisateur "1" -- "0..*" Commentaire : redige
    Ticket "0..*" -- "1" Categorie : appartient_a
```

##### Correction exercice 1 {collapsible="true"}

Analyse complète du diagramme :

1. **Classes représentées** : Ticket, Utilisateur, Categorie,
   Commentaire. Chacune correspond à une entité persistante.

2. **Attributs détaillés** :
   - `Ticket` : id, sujet, description, statut, dateCreation
   - `Utilisateur` : id, email, nom
   - `Categorie` : id, libelle
   - `Commentaire` : id, texte, dateAjout

   Notez l'absence de clés étrangères explicites dans les
   attributs ! En UML, on ne dessine **pas** les clés étrangères :
   elles sont implicitement représentées par les associations.
   C'est une différence importante avec les diagrammes Crow's Foot
   enrichis qui les font apparaître.

3. **Multiplicités** :
   - `Utilisateur 1 -- 0..* Ticket` : un utilisateur ouvre 0 à
     plusieurs tickets, un ticket est ouvert par exactement un
     utilisateur.
   - `Ticket 1 -- 0..* Commentaire` : un ticket reçoit 0 à
     plusieurs commentaires, un commentaire concerne exactement un
     ticket.
   - `Utilisateur 1 -- 0..* Commentaire` : un utilisateur rédige 0
     à plusieurs commentaires, un commentaire est rédigé par
     exactement un utilisateur.
   - `Ticket 0..* -- 1 Categorie` : un ticket appartient à
     exactement une catégorie, une catégorie regroupe 0 à
     plusieurs tickets.

4. **Méthodes présentes** : `fermer()` et `reouvrir()` sur Ticket.
   Ces méthodes sont utiles dans un contexte applicatif orienté
   objet (changement d'état métier), mais elles n'apparaîtraient
   pas dans un MCD MERISE pur. Elles indiquent que ce diagramme
   est probablement un **diagramme de domaine** plutôt qu'un MCD
   strict.

### Les multiplicités UML : syntaxe et lecture

Saviez-vous que la même information « plusieurs commandes pour un
client » peut s'écrire de cinq façons différentes selon la
notation ? Voici un tableau de Rosette pour ne plus jamais s'y
perdre :

| MERISE  | Chen  | Crow's Foot | UML       | Sens                  |
|---------|-------|-------------|-----------|-----------------------|
| (0,1)   | 0,1   | `o|`        | `0..1`    | Zéro ou un            |
| (1,1)   | 1     | `||`        | `1`       | Un et un seul         |
| (0,n)   | N     | `o{`        | `0..*` ou `*` | Zéro ou plusieurs |
| (1,n)   | 1..N  | `|{`        | `1..*`    | Un ou plusieurs       |
| (m,n)   | M..N  | (rare)      | `m..n`    | Plage explicite       |

La syntaxe UML est particulièrement expressive grâce à deux
particularités :

- **Le caractère `*`** signifie « plusieurs sans limite supérieure
  ». Il peut être utilisé seul (`*` équivaut à `0..*`) ou combiné
  (`1..*` pour « un ou plusieurs »).

- **Les plages explicites** sont autorisées : on peut écrire `2..5`
  pour exprimer « entre 2 et 5 ». Cette finesse est rare en
  pratique mais utile dans certains cas métier (ex. : un trinôme
  comporte exactement 3 membres → `3`).

#### Exemple pratique {id="exemple-pratique-2"}

Voici un cas concret de multiplicité fine. Une plateforme de jeu en
équipe impose qu'une équipe ait entre 3 et 5 joueurs pour participer
à un tournoi. Cette règle métier peut être exprimée directement en
UML :

```mermaid
classDiagram
    class Equipe {
        -Long id
        -String nom
    }
    class Joueur {
        -Long id
        -String pseudo
    }
    Equipe "1" -- "3..5" Joueur : compte
```

Cette précision est inexprimable en MERISE classique (qui se
contente du `min, max` avec `n` comme symbole de « plusieurs ») et
en Crow's Foot pur. Elle illustre la puissance descriptive d'UML
pour traduire finement des règles métier complexes.

Attention cependant : exprimer une contrainte sur le diagramme ne
suffit pas à la faire respecter par la base. Le moteur SQL ne
vérifiera pas spontanément qu'une équipe a bien entre 3 et 5
joueurs. Il faudra implémenter cette contrainte au niveau
applicatif ou via un trigger.

#### Exercice 2

Vous devez modéliser en UML un système de réservation de salles de
réunion. Les règles métier sont les suivantes :

- Une réservation est faite par un seul utilisateur, et un
  utilisateur peut faire plusieurs réservations (ou aucune).
- Une réservation concerne une seule salle, et une salle peut être
  associée à plusieurs réservations.
- Une réservation peut inclure plusieurs participants invités
  (entre 0 et 50 maximum selon la politique de l'entreprise), et
  un participant peut être invité à plusieurs réservations.
- Chaque réservation a une date, une heure de début et une durée
  en minutes.

Produisez le diagramme de classes UML correspondant en faisant
apparaître toutes les multiplicités précises et les attributs
principaux. Indiquez explicitement la contrainte des 50
participants maximum si vous pensez qu'elle peut être exprimée
graphiquement.

##### Correction exercice 2 {collapsible="true"}

Voici une proposition de modélisation UML :

```mermaid
classDiagram
    class Utilisateur {
        -Long id
        -String email
        -String nomComplet
    }
    class Reservation {
        -Long id
        -LocalDate dateReunion
        -LocalTime heureDebut
        -Integer dureeMinutes
    }
    class Salle {
        -Long id
        -String nom
        -Integer capacite
    }

    Utilisateur "1" -- "0..*" Reservation : organise
    Salle "1" -- "0..*" Reservation : accueille
    Reservation "0..*" -- "0..50" Utilisateur : invite
```

Points d'attention sur cette modélisation :

- **Double association entre Utilisateur et Reservation** : il y a
  une association `organise` (un seul organisateur par
  réservation, lecture `1 -- 0..*`) et une association `invite`
  (plusieurs invités possibles, lecture `0..* -- 0..50`). C'est
  parfaitement légitime en UML : deux entités peuvent être reliées
  par plusieurs associations sémantiquement distinctes.

- **Multiplicité `0..50`** : elle exprime la limite haute de 50
  invités. C'est l'un des avantages d'UML par rapport aux autres
  notations. Mais comme évoqué plus haut, cette contrainte devra
  être doublée par une vérification applicative pour être
  effectivement respectée à l'exécution.

- **Aucune clé étrangère visible** : c'est conforme à UML. La
  relation entre Reservation et Salle est exprimée uniquement par
  le trait, pas par un attribut `id_salle` dans Reservation.

- **Association *plusieurs-à-plusieurs*** entre Reservation et
  Utilisateur (via `invite`) : lors du passage au relationnel,
  elle donnera lieu à une table de jonction. UML ne la dessine pas
  explicitement, contrairement à un schéma Crow's Foot où elle
  apparaîtrait souvent sous forme d'entité de jonction.

## Exercice final

Une entreprise vous demande de produire la documentation
architecturale de son nouveau projet en UML, à destination d'une
équipe Java/Spring Boot familière de l'orienté objet. Le projet
est un système de gestion de formations professionnelles. Voici les
règles métier :

- Un organisme propose plusieurs formations (catalogue). Une
  formation est proposée par un seul organisme.
- Une formation a un intitulé, un nombre d'heures, un tarif, un
  niveau (débutant, intermédiaire, avancé) et un domaine
  (informatique, langues, management).
- Une session est une instance d'une formation à une date donnée,
  dans un lieu donné. Une formation peut avoir plusieurs sessions
  (ou aucune si jamais programmée). Une session est rattachée à
  une seule formation.
- Une session a entre 3 et 20 stagiaires inscrits. Un stagiaire
  peut s'inscrire à plusieurs sessions au fil du temps.
- Une session est animée par un ou plusieurs formateurs (au moins
  un). Un formateur peut animer plusieurs sessions.
- Pour chaque inscription d'un stagiaire à une session, on
  enregistre une date d'inscription et un statut (en attente,
  confirmé, présent, absent).

Produisez le diagramme UML complet. Mettez en évidence :

1. Toutes les classes nécessaires (incluez les classes
   d'association si pertinent)
2. Les attributs principaux avec leur visibilité et leur type
3. Les multiplicités précises sur chaque association
4. Un commentaire sur la transformation à prévoir lors du passage
   au relationnel

### Correction exercice final {collapsible="true"}

Voici une modélisation UML complète et commentée :

```mermaid
classDiagram
    class Organisme {
        -Long id
        -String nom
        -String adresse
    }
    class Formation {
        -Long id
        -String intitule
        -Integer nombreHeures
        -BigDecimal tarif
        -Niveau niveau
        -Domaine domaine
    }
    class Session {
        -Long id
        -LocalDate dateDebut
        -String lieu
    }
    class Stagiaire {
        -Long id
        -String nom
        -String email
    }
    class Formateur {
        -Long id
        -String nom
        -String specialite
    }
    class Inscription {
        -LocalDate dateInscription
        -StatutInscription statut
    }

    Organisme "1" -- "1..*" Formation : propose
    Formation "1" -- "0..*" Session : programme
    Session "*" -- "1..*" Formateur : anime
    Session "*" -- "3..20" Stagiaire : accueille
    Inscription -- Session
    Inscription -- Stagiaire
```

Note importante : Mermaid ne sait pas exprimer nativement les
classes d'association comme le ferait un outil UML pur (StarUML,
Visual Paradigm). En production, vous représenteriez `Inscription`
comme une **classe d'association** liée par un trait pointillé à
l'association Session-Stagiaire. Ici, par contournement, nous la
relions par deux associations distinctes.

Justifications détaillées :

- **Énumérations `Niveau` et `Domaine`** : en UML on les
  modéliserait idéalement avec le stéréotype `<<enumeration>>`. En
  Java/JPA, ce seront probablement des `@Enumerated` sur des enums.
  À la conversion vers le relationnel, deux options : colonne de
  type ENUM (MySQL natif) ou colonne VARCHAR avec contrainte CHECK
  (PostgreSQL ou portabilité maximale).

- **Multiplicité `1..*` côté formation pour `Organisme`** : un
  organisme doit avoir au moins une formation au catalogue. Cette
  règle est discutable et à valider avec le métier. Si un
  organisme nouvellement créé peut exister sans formation, il
  faudrait passer à `0..*`.

- **Multiplicité `3..20` côté stagiaire pour `Session`** : c'est
  une contrainte métier forte. À l'implémentation, cette règle
  sera doublée par une vérification au moment de l'inscription, ou
  par un trigger SQL.

- **Classe d'association `Inscription`** : elle porte les
  attributs propres au couple (stagiaire, session). Lors du
  passage au relationnel, elle deviendra une **table de jonction**
  classique avec les deux clés étrangères comme clé primaire
  composée, plus ses propres attributs. C'est l'équivalent direct
  d'une association porteuse de propriétés en MERISE.

- **Transformation vers le relationnel** : chaque classe deviendra
  une table. Chaque association non-multivaluée (`1 -- 0..*`)
  donnera lieu à une clé étrangère du côté `0..*`. Chaque
  association *plusieurs-à-plusieurs* sans classe d'association
  (Session-Formateur) donnera une simple table de jonction. La
  classe d'association `Inscription` deviendra une table avec deux
  clés étrangères et ses propres attributs.

## Conclusion de la partie

UML vous offre une troisième notation à votre arsenal, complétant
MERISE et Crow's Foot. Sa force réside dans son expressivité :
visibilités, types riches, stéréotypes, multiplicités précises.
Sa principale faiblesse pour la modélisation pure des données est
l'absence de représentation native des clés étrangères.

Vous saurez désormais évoluer dans un contexte d'architecture
orientée objet ou de Domain Driven Design où UML est la lingua
franca. Vous serez aussi capable de lire le code généré par les
outils de reverse engineering qui produisent des diagrammes de
classes à partir de bases existantes.

La prochaine étape consiste à apprendre à convertir mécaniquement
ces trois notations les unes vers les autres, et à découvrir les
outils modernes qui automatisent ces conversions et facilitent la
modélisation collaborative.

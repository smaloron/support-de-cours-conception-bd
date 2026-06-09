# TP : Modélisation d'une bibliothèque municipale

## Introduction

### Contexte du TP

La mairie de votre commune souhaite informatiser la gestion de la
bibliothèque municipale. Le système actuel repose sur des fiches
papier et un classeur Excel devenu ingérable. Le bibliothécaire en
chef vous a confié un cahier des charges détaillé issu de plusieurs
mois d'entretiens avec son équipe et ses usagers.

Votre mission, en tant que concepteur, est de produire le Modèle
Conceptuel de Données complet du futur système. Ce document servira
de référence pour l'équipe de développement qui implémentera la base
relationnelle et l'application Web associée. Le MCD sera également
présenté au conseil municipal pour validation. Il doit donc être à
la fois rigoureux techniquement et compréhensible par des élus non
techniciens.

Vous allez procéder en cinq étapes structurées, depuis l'analyse du
dictionnaire jusqu'à la production du schéma final et de sa
documentation. Vous serez amené à mobiliser l'ensemble des notions du
module : entités, associations, cardinalités, identifiants relatifs,
spécialisation et contraintes inter-associations.

### Objectifs du TP

- Extraire les entités et associations à partir d'un cahier des
  charges réaliste
- Poser des cardinalités justifiées par les règles de gestion
- Utiliser au moins une fois chaque construction avancée de MERISE 2
- Produire un MCD propre, lisible et documenté
- Préparer la présentation orale du modèle au métier

### Durée estimée

Six heures réparties sur deux séances :

- Séance 1 (3h) : analyse, identification des entités et associations
- Séance 2 (3h) : cardinalités, raffinement, documentation, revue

### Prérequis techniques

- Avoir suivi les quatre parties du module 4
- Disposer d'un outil de modélisation MERISE (Looping, JMerise,
  MoCoDo, ou un outil supportant PlantUML)
- Un éditeur Markdown pour rédiger la documentation

## Énoncé : le cahier des charges de la bibliothèque

Lisez attentivement les règles de gestion ci-dessous. Elles sont la
source de vérité pour votre modélisation.

**Les usagers**

La bibliothèque distingue deux types d'usagers : les **adhérents
individuels** et les **adhérents collectivités** (écoles, maisons de
retraite, associations). Tous les usagers ont un identifiant, un nom,
une adresse, une ville, un code postal et un téléphone. Les adhérents
individuels ont en plus un prénom, une date de naissance et un email
personnel. Les adhérents collectivités ont une raison sociale, un
référent (personne physique de contact) et un email institutionnel.
Un usager est obligatoirement d'un seul type, jamais des deux.

**Les documents**

La bibliothèque possède différents types de documents : des
**livres** (avec un ISBN, un nombre de pages et un genre), des **CD
audio** (avec une durée totale, un nombre de pistes et un style
musical) et des **DVD** (avec une durée, un format et une
classification d'âge). Tout document partage un identifiant interne,
un titre, une année de publication, un éditeur et un état (neuf, bon,
usé, abîmé). Un document est exclusivement de l'un de ces trois
types.

**Les auteurs et participants**

Chaque livre est écrit par un ou plusieurs auteurs (nom, prénom,
nationalité, date de naissance, éventuellement date de décès). Les
CD et DVD ont des **intervenants** : pour les CD, ce sont les
artistes ; pour les DVD, ce sont les acteurs et les réalisateurs.
Les auteurs et intervenants partagent les mêmes informations de
base ; la bibliothèque souhaite les modéliser comme une même entité
pour simplifier le système. Pour les DVD, on garde trace du rôle
(acteur, réalisateur, scénariste...) de chaque intervenant.

**Les exemplaires**

La bibliothèque peut posséder plusieurs exemplaires du même document
(par exemple trois exemplaires de "Les Misérables"). Chaque
exemplaire a un numéro propre à son document, une date d'acquisition
et un état physique propre. Un exemplaire est soit disponible, soit
emprunté, soit en réparation, soit perdu.

**Les emprunts**

Les adhérents empruntent des exemplaires. Chaque emprunt est
caractérisé par une date de prêt et une date de retour théorique.
La date de retour effectif est renseignée lors du retour. Un
adhérent peut emprunter jusqu'à cinq exemplaires simultanément. La
durée maximale d'emprunt est de trois semaines pour les adhérents
individuels et six semaines pour les collectivités.

**Le personnel et les transactions**

Chaque transaction (prêt ou retour) est effectuée par un membre du
personnel. On garde trace du salarié qui a enregistré le prêt et
de celui qui a enregistré le retour. Le personnel a un identifiant,
un nom, un prénom, un email professionnel et un rôle
(bibliothécaire, agent d'accueil, responsable).

**Les réservations**

Quand un document est entièrement emprunté, un adhérent peut le
réserver. La réservation note l'adhérent, le document (pas
l'exemplaire), la date de réservation et l'état (active, honorée,
annulée). Dès qu'un exemplaire du document est rendu, le système
notifie l'adhérent en tête de file. La réservation ne porte que sur
le document, jamais sur un exemplaire précis.

**Les événements**

La bibliothèque organise des événements culturels : conférences,
ateliers, lectures, projections. Chaque événement a un titre, une
description, une date, une heure de début, une durée et un nombre
maximal de participants. Un événement peut faire intervenir un
auteur invité (membre de l'entité AUTEUR/INTERVENANT). Les adhérents
s'inscrivent aux événements ; on garde trace de la date
d'inscription et de la présence effective (oui/non) après
l'événement.

## Étape 1 : Analyse et dictionnaire condensé

### 1.1 Lecture critique du cahier des charges

Relisez deux fois l'énoncé en surlignant :

- Les **noms** qui désignent des concepts manipulés (candidats
  entités)
- Les **verbes** qui relient ces concepts (candidats associations)
- Les **adjectifs** ou **règles** qui imposent des contraintes
  (candidats cardinalités, contraintes)

### 1.2 Production du dictionnaire condensé

Pour chaque entité candidate identifiée, listez sur une feuille
blanche :

- Le nom proposé
- Les propriétés associées
- L'identifiant envisagé

Ne cherchez pas encore les associations à ce stade. Concentrez-vous
sur les concepts.

## Étape 2 : Identification des entités

### 2.1 Validation des entités candidates

Pour chaque candidat, posez les trois questions de la démarche :

1. Existe-t-il plusieurs occurrences distinguables ?
2. Le concept a-t-il une réalité métier stable ?
3. Le concept porte-t-il des propriétés propres ?

### 2.2 Repérage des hiérarchies

Deux groupes de concepts dans l'énoncé suggèrent une spécialisation.
Identifiez-les et précisez si la spécialisation est totale ou
partielle, exclusive ou recouvrante.

### 2.3 Repérage des entités faibles

Un concept dans l'énoncé ne peut pas exister sans un autre.
Identifiez-le et préparez son identifiant relatif.

## Étape 3 : Identification des associations

### 3.1 Listage exhaustif des associations

Pour chaque verbe trouvé dans l'énoncé, listez l'association
correspondante en précisant les deux (ou plus) entités liées.

### 3.2 Repérage des propriétés portées

Pour chaque association, vérifiez si elle porte des propriétés.
Indice : une propriété qui dépend des deux entités à la fois est
forcément portée par l'association.

### 3.3 Identification des associations ternaires

Une situation dans l'énoncé requiert probablement une association
ternaire (un lien entre trois entités à la fois). Identifiez-la.

## Étape 4 : Cardinalités et contraintes

### 4.1 Pose systématique des cardinalités

Pour chaque association, posez les deux cardinalités (ou plus pour
les ternaires). Verbalisez chaque cardinalité et écrivez la
justification métier en une phrase.

### 4.2 Identification des contraintes inter-associations

Le système de traçabilité du personnel (qui a enregistré le prêt vs
qui a enregistré le retour) crée deux associations entre EMPRUNT et
PERSONNEL. Examinez s'il existe des contraintes entre elles.

## Étape 5 : Production et validation

### 5.1 Dessin du MCD complet

Réalisez le MCD complet avec votre outil préféré. Veillez à :

- Une mise en page équilibrée
- Le minimum de croisements de pattes
- Des noms d'entités et d'associations clairs

### 5.2 Application de la grille de qualité

Reprenez les sept critères de qualité du module et auto-évaluez
votre travail. Si un critère n'est pas respecté, corrigez avant de
livrer.

### 5.3 Documentation associée

Rédigez en Markdown un document accompagnant le MCD. Il doit
contenir :

- Une liste des hypothèses de modélisation (les choix que vous
  avez faits face à des ambiguïtés)
- Une liste des questions à poser au métier
- Une lecture verbalisée des associations principales (au moins
  cinq)

### 5.4 Préparation d'une présentation orale

Imaginez que vous devez présenter votre MCD à la mairie en
10 minutes. Préparez :

- Une introduction (problématique en 1 minute)
- Une visite guidée du MCD (5 minutes)
- Un focus sur les choix techniques sensibles (héritage,
  réservation, etc.) (3 minutes)
- Une conclusion ouverte sur les évolutions (1 minute)

## Correction du TP {collapsible="true"}

### Analyse des entités

Sept entités principales se dégagent de l'énoncé :

- **USAGER** (entité parent)
  - **ADHERENT_INDIVIDUEL** (sous-classe)
  - **ADHERENT_COLLECTIVITE** (sous-classe)
- **DOCUMENT** (entité parent)
  - **LIVRE** (sous-classe)
  - **CD** (sous-classe)
  - **DVD** (sous-classe)
- **EXEMPLAIRE** (entité faible, identifiée par DOCUMENT)
- **AUTEUR** (intervenants tous types confondus)
- **PERSONNEL**
- **RESERVATION** (peut être traitée comme entité ou association,
  ici en entité car porte des propriétés et un état)
- **EVENEMENT**

Les deux spécialisations sont **totales et exclusives** (partition
XT), conformément à l'énoncé ("un usager est obligatoirement d'un
seul type" et "un document est exclusivement de l'un de ces trois
types").

L'**EXEMPLAIRE** est une entité faible : "chaque exemplaire a un
numéro propre à son document". Son identifiant relatif est
`(idDocument, numeroExemplaire)`.

### MCD complet

```plantuml
@startuml
hide circle
left to right direction

class "USAGER" as U {
  * idUsager
  --
  nom
  adresse
  ville
  codePostal
  telephone
}

class "ADHERENT_INDIVIDUEL" as AI {
  --
  prenom
  dateNaissance
  email
}

class "ADHERENT_COLLECTIVITE" as AC {
  --
  raisonSociale
  referent
  emailInstitutionnel
}

U <|-- AI
U <|-- AC
note right of U
  Spécialisation XT
end note

class "DOCUMENT" as D {
  * idDocument
  --
  titre
  anneePublication
  editeur
  etat
}

class "LIVRE" as L {
  --
  isbn
  nombrePages
  genre
}

class "CD" as CD {
  --
  dureeTotale
  nombrePistes
  styleMusical
}

class "DVD" as DV {
  --
  duree
  format
  classificationAge
}

D <|-- L
D <|-- CD
D <|-- DV
note right of D
  Spécialisation XT
end note

entity "EXEMPLAIRE" as Ex {
  * numeroExemplaire
  --
  dateAcquisition
  etatPhysique
  statut
}

entity "AUTEUR" as A {
  * idAuteur
  --
  nom
  prenom
  nationalite
  dateNaissance
  dateDeces
}

entity "PERSONNEL" as P {
  * idPersonnel
  --
  nom
  prenom
  emailPro
  role
}

entity "EMPRUNT" as Emp {
  * idEmprunt
  --
  datePret
  dateRetourTheorique
  dateRetourEffectif
}

entity "RESERVATION" as Res {
  * idReservation
  --
  dateReservation
  etatReservation
}

entity "EVENEMENT" as Ev {
  * idEvenement
  --
  titre
  description
  dateEvenement
  heureDebut
  duree
  nbMaxParticipants
}

D "1,n" -- "1,1" Ex : avoirPour
L "1,n" -- "1,n" A : ecrire
CD "1,n" -- "1,n" A : interpreter
DV "1,n" -- "1,n" A : intervenirSur
note right of DV::intervenirSur
  Propriété portée : roleIntervenant
end note

U "1,n" -- "0,n" Emp : effectuer
Ex "0,n" -- "1,1" Emp : porterSur

P "1,n" -- "1,1" Emp : enregistrerPret
P "1,n" -- "0,1" Emp : enregistrerRetour

U "1,1" -- "0,n" Res : poser
D "1,1" -- "0,n" Res : concerner

U "0,n" -- "0,n" Ev : inscrireA
note right of Ev::inscrireA
  Propriétés portées :
  dateInscription, presenceEffective
end note

A "0,n" -- "0,n" Ev : invite
@enduml
```

### Justification des cardinalités principales

- **DOCUMENT-EXEMPLAIRE (avoirPour)** : `(1,n)` côté DOCUMENT
  (chaque document possède au moins un exemplaire), `(1,1)` côté
  EXEMPLAIRE (un exemplaire dépend d'un document - identifiant
  relatif).
- **EXEMPLAIRE-EMPRUNT (porterSur)** : `(0,n)` côté EXEMPLAIRE (un
  exemplaire peut être emprunté plusieurs fois au fil du temps),
  `(1,1)` côté EMPRUNT (un emprunt concerne un exemplaire).
- **USAGER-EMPRUNT (effectuer)** : `(1,n)` côté USAGER (s'il est
  enregistré, c'est qu'il emprunte), `(0,n)` côté USAGER si on veut
  garder les adhérents inactifs. À discuter avec le métier.
- **PERSONNEL-EMPRUNT (enregistrerRetour)** : `(0,1)` côté EMPRUNT
  car le retour peut ne pas avoir eu lieu (emprunt en cours).
- **USAGER-RESERVATION (poser)** : `(0,n)` côté USAGER (on peut
  réserver plusieurs documents), `(1,1)` côté RESERVATION.
- **DOCUMENT-RESERVATION (concerner)** : la réservation porte sur
  le document, pas l'exemplaire (conformément à l'énoncé).
- **USAGER-EVENEMENT (inscrireA)** : `(0,n)-(0,n)` avec propriétés
  portées (dateInscription, presenceEffective).
- **AUTEUR-EVENEMENT (invite)** : `(0,n)` côté AUTEUR (un auteur
  peut être invité à plusieurs événements ou aucun), `(0,n)` côté
  EVENEMENT (un événement peut inviter plusieurs auteurs ou
  aucun).

### Hypothèses de modélisation

Notes à transmettre au métier :

1. L'entité AUTEUR sert à la fois aux auteurs de livres, aux
   artistes de CD et aux intervenants de DVD. Cette fusion est
   conforme à l'énoncé mais mérite confirmation : un même
   intervenant peut-il vraiment apparaître dans les trois rôles ?
2. La cardinalité côté ADHERENT_INDIVIDUEL et ADHERENT_COLLECTIVITE
   sur EMPRUNT n'est pas distinguée. Si la durée maximale d'emprunt
   diffère, c'est une règle applicative, pas conceptuelle.
3. L'auteur peut avoir une date de décès NULL (auteur vivant).
   C'est sémantiquement acceptable au niveau MCD.
4. La traçabilité du personnel (qui enregistre quoi) suppose deux
   associations distinctes entre EMPRUNT et PERSONNEL. Le même
   employé peut enregistrer le prêt et le retour, ce n'est pas
   exclusif.

### Questions à poser au métier

1. Un usager peut-il changer de statut (individuel vers
   collectivité) ? Si oui, faut-il un historique ?
2. Les exemplaires perdus restent-ils dans la base ou sont-ils
   archivés ?
3. La limite de cinq emprunts simultanés s'applique-t-elle aux
   collectivités ?
4. Les réservations expirent-elles ? Si oui, après quelle durée ?
5. La présence aux événements est-elle obligatoire à renseigner ?
   Que se passe-t-il pour les événements gratuits sans inscription
   préalable ?

### Lecture verbalisée du MCD

- "Un document possède un ou plusieurs exemplaires ; un exemplaire
  appartient à un seul document."
- "Un usager effectue zéro ou plusieurs emprunts ; un emprunt est
  effectué par un seul usager."
- "Un membre du personnel enregistre des prêts et des retours ; un
  emprunt est enregistré au prêt par un seul agent, et au retour
  par un seul agent (qui peut être le même ou non)."
- "Un livre est écrit par un ou plusieurs auteurs ; un auteur peut
  avoir écrit plusieurs livres dans notre fonds."
- "Un usager inscrit à un événement peut être présent ou absent,
  ce qui est noté après l'événement."

### Points à présenter à la mairie

- L'usage de la spécialisation pour les usagers et les documents
  permet d'éviter les doublons tout en préservant les
  particularités.
- La distinction entre DOCUMENT et EXEMPLAIRE est essentielle :
  elle permet de gérer plusieurs exemplaires du même titre.
- La réservation porte sur le document, pas l'exemplaire, ce qui
  reflète bien le métier (on ne réserve pas un exemplaire précis).
- La traçabilité du personnel sera utile pour les audits internes
  et la formation continue.

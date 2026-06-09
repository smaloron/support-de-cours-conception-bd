# Les notions avancées de MERISE 2

## Introduction

Avez-vous déjà essayé d'organiser une bibliothèque personnelle ? Au
début, c'est simple : vous avez des livres. Puis vous achetez quelques
bandes dessinées, des magazines, des ouvrages de référence. Soudain, le
classement par auteur ne suffit plus. Les BD ont un dessinateur en plus
du scénariste. Les magazines ont une périodicité. Les ouvrages de
référence ont une édition. Comment représenter tout cela sans renoncer
à la cohérence ?

C'est exactement le genre de problème que MERISE 2 résout. Apparue dans
les années 1990, cette évolution apporte au formalisme initial des
constructions permettant d'exprimer des situations plus subtiles. Vous
allez découvrir quatre notions essentielles : l'**identifiant relatif**
(pour les entités qui dépendent d'autres), la **contrainte d'intégrité
fonctionnelle** (pour formaliser certaines dépendances), la
**spécialisation** (pour modéliser les hiérarchies de concepts) et les
**contraintes inter-associations** (pour exprimer les règles métier
liant plusieurs associations entre elles).

Ces outils ne sont pas indispensables à tous les MCD, mais quand le cas
métier l'exige, ils font la différence entre un modèle correct et un
modèle ambigu. Maîtriser ces constructions vous distinguera comme
concepteur soigneux.

### L'identifiant relatif et les entités faibles

Imaginez une commande comportant plusieurs lignes. Si je vous demande
"quelle est la ligne numéro 3 ?", la question n'a pas de sens. Quelle
ligne ? De quelle commande ? La ligne 3 n'existe **que** rapportée à
une commande précise. C'est typiquement le cas d'une entité faible.

Une **entité faible** est une entité dont l'identifiant ne suffit pas à
distinguer ses occurrences. Elle a besoin de l'identifiant d'une autre
entité (l'entité forte) pour être identifiée sans ambiguïté. L'identifiant
de l'entité faible est qualifié d'**identifiant relatif**.

En MERISE, on représente l'identifiant relatif en barrant la patte
côté entité forte (ou en utilisant une notation spécifique selon
l'outil) :

```plantuml
@startuml
hide circle

entity "COMMANDE" as Cmd {
  * idCommande
  --
  dateCommande
  client
}

entity "LIGNE_COMMANDE" as Ligne {
  * numeroLigne
  --
  quantite
  prixUnitaire
}

Cmd "1,n" -- "1,1" Ligne : composer
note right of Ligne
  Identifiant relatif :
  (idCommande, numeroLigne)
end note
@enduml
```

Plusieurs caractéristiques distinguent l'entité faible :

- Son identifiant **partiel** (`numeroLigne` dans l'exemple) ne
  garantit pas l'unicité globale.
- L'identifiant **complet** est composé de l'identifiant de l'entité
  forte plus l'identifiant partiel : `(idCommande, numeroLigne)`.
- L'entité faible ne peut pas exister sans l'entité forte. La
  cardinalité côté entité forte est toujours `(1,1)`.
- Si l'entité forte disparaît, l'entité faible disparaît également
  (suppression en cascade).

Les exemples classiques abondent :

- Lignes d'une facture identifiées par `(numFacture, numLigne)`
- Chambres d'un hôtel identifiées par `(idHotel, numeroChambre)`
- Épisodes d'une série identifiés par `(idSerie, numeroSaison,
  numeroEpisode)`

Une question légitime se pose : pourquoi ne pas simplement donner un
identifiant technique à l'entité faible ? Techniquement c'est possible,
et c'est même la pratique dans de nombreuses implémentations. Mais au
niveau **conceptuel**, exprimer la dépendance par un identifiant
relatif rend explicite la nature du lien et facilite la lecture par le
métier. C'est un choix de modélisation, pas une obligation.

#### Exemple pratique {id="exemple-pratique-id-relatif"}

Vous modélisez un système hôtelier. Le métier précise : "Nous gérons
plusieurs hôtels du groupe. Chaque hôtel a des chambres numérotées de
1 à n. Le numéro 101 désigne une chambre différente selon l'hôtel."

```plantuml
@startuml
hide circle

entity "HOTEL" as H {
  * idHotel
  --
  nom
  ville
}

entity "CHAMBRE" as C {
  * numeroChambre
  --
  surface
  categorie
  vue
}

H "1,n" -- "1,1" C : appartenir
note right of C
  Identifiant relatif :
  (idHotel, numeroChambre)
end note
@enduml
```

La chambre 101 de l'hôtel A et la chambre 101 de l'hôtel B sont des
occurrences distinctes. Leur identifiant complet est respectivement
`(A, 101)` et `(B, 101)`. Tenter de donner un identifiant unique au
seul `numeroChambre` violerait la réalité métier.

#### Exercice 1

Vous concevez un système pour gérer les bâtiments d'une université.
Chaque bâtiment contient des salles numérotées (101, 102, 203, etc.).
Les numéros se répètent d'un bâtiment à l'autre. Une salle est
caractérisée par sa capacité et son équipement. Modélisez la
situation en utilisant un identifiant relatif et précisez clairement
l'identifiant complet de l'entité SALLE.

##### Correction exercice 1 {collapsible="true"}

Voici le schéma attendu :

```plantuml
@startuml
hide circle

entity "BATIMENT" as B {
  * idBatiment
  --
  nom
  adresse
}

entity "SALLE" as S {
  * numeroSalle
  --
  capacite
  equipement
}

B "1,n" -- "1,1" S : contenir
note right of S
  Identifiant relatif :
  (idBatiment, numeroSalle)
end note
@enduml
```

L'identifiant complet de l'entité SALLE est le couple `(idBatiment,
numeroSalle)`. Une salle numérotée `203` dans le bâtiment `BAT01` est
distincte d'une salle `203` dans le bâtiment `BAT02`.

Notez la cardinalité `(1,1)` côté BATIMENT : c'est obligatoire pour
un identifiant relatif. Une salle ne peut pas exister sans bâtiment,
et elle ne peut appartenir qu'à un seul bâtiment.

### La spécialisation et l'héritage

Avez-vous déjà classé des animaux en biologie ? Un chien est un
mammifère, qui est lui-même un vertébré. À chaque niveau, certaines
propriétés sont communes (tous les mammifères allaitent), d'autres
sont spécifiques (seuls les chiens aboient). Cette organisation
hiérarchique est universelle. Elle existe aussi dans les bases de
données.

La **spécialisation** (aussi appelée héritage) permet de représenter
une entité générale qui se décline en entités spécialisées. L'entité
parent contient les propriétés communes ; les enfants ajoutent leurs
propriétés spécifiques.

```plantuml
@startuml
hide circle

class "VEHICULE" as V {
  * idVehicule
  --
  marque
  modele
  annee
  immatriculation
}

class "VOITURE" as VO {
  --
  nombrePortes
  typeCarburant
}

class "MOTO" as MO {
  --
  cylindree
  typeMoto
}

class "CAMION" as CA {
  --
  chargeMaximale
  nombreEssieux
}

V <|-- VO
V <|-- MO
V <|-- CA
@enduml
```

Plusieurs questions se posent autour d'une spécialisation :

**La spécialisation est-elle totale ou partielle ?**

- **Totale** : toute occurrence du parent appartient obligatoirement à
  une sous-classe. Exemple : tout véhicule est nécessairement une
  voiture, une moto ou un camion.
- **Partielle** : une occurrence du parent peut n'appartenir à aucune
  sous-classe (notion de "véhicule générique").

**La spécialisation est-elle exclusive ou recouvrante ?**

- **Exclusive** : une occurrence n'appartient qu'à une seule
  sous-classe. Une personne est soit un employé, soit un client, mais
  pas les deux à la fois.
- **Recouvrante** : une occurrence peut appartenir à plusieurs
  sous-classes. Une personne peut être à la fois employé **et** client
  de l'entreprise.

La combinaison de ces deux critères donne quatre cas :

```plantuml
@startuml
hide circle

rectangle "Totale + Exclusive\nPartition (XT)" #LightBlue
rectangle "Totale + Recouvrante\nTotalité (T)" #LightGreen
rectangle "Partielle + Exclusive\nExclusion (X)" #LightYellow
rectangle "Partielle + Recouvrante\nAucune contrainte" #LightGray
@enduml
```

Ces caractéristiques se traduisent par des contraintes graphiques sur
le triangle d'héritage : X pour exclusion, T pour totalité, XT pour
partition.

L'héritage est précieux car il évite la duplication. Sans héritage,
vous devriez :

- Soit créer une entité unique VEHICULE avec toutes les propriétés
  possibles (avec beaucoup de valeurs nulles selon le type).
- Soit créer trois entités complètement séparées (VOITURE, MOTO,
  CAMION) en dupliquant les propriétés communes.

Aucune de ces solutions n'est satisfaisante. La spécialisation offre
le meilleur des deux mondes : propriétés communes mutualisées,
propriétés spécifiques isolées.

#### Exemple pratique {id="exemple-pratique-heritage"}

Vous modélisez la base d'un cabinet médical. Le métier indique :
"Toutes nos personnes (patients et médecins) ont un nom, un prénom et
une date de naissance. Les patients ont en plus un numéro de sécurité
sociale et un médecin référent. Les médecins ont une spécialité et
un numéro RPPS. Certains employés (par exemple le personnel
administratif) ne sont ni patients ni médecins."

```plantuml
@startuml
hide circle

class "PERSONNE" as P {
  * idPersonne
  --
  nom
  prenom
  dateNaissance
}

class "PATIENT" as Pat {
  --
  numeroSecu
  medecinReferent
}

class "MEDECIN" as Med {
  --
  specialite
  numeroRpps
}

P <|-- Pat
P <|-- Med

note bottom of P
  Spécialisation partielle (P)
  Exclusive (X)
  → Contrainte : X
end note
@enduml
```

Cette spécialisation est :

- **Partielle** : certaines personnes (administratifs) ne sont ni
  patients ni médecins.
- **Exclusive** : on suppose qu'un médecin n'est jamais aussi patient
  du cabinet (à confirmer avec le métier ; sinon ce serait
  recouvrant).

#### Exercice 2

Une plateforme e-learning gère ses contenus pédagogiques. Le métier
décrit : "Nous proposons trois types de contenus : des vidéos
(durée, format, résolution), des documents PDF (nombre de pages,
taille en mégaoctets) et des quiz (nombre de questions, durée
limite). Tous les contenus partagent un titre, une description, une
date de publication et un auteur. Tout contenu de la plateforme est
de l'un de ces trois types exactement." Modélisez la situation et
précisez la nature de la spécialisation.

##### Correction exercice 2 {collapsible="true"}

L'énoncé est très clair sur deux points :

- "Tout contenu est de l'un de ces trois types" → spécialisation
  **totale**.
- "De l'un de ces trois types" (l'un, pas plusieurs) →
  spécialisation **exclusive**.

C'est donc une **partition (XT)**.

```plantuml
@startuml
hide circle

class "CONTENU" as C {
  * idContenu
  --
  titre
  description
  datePublication
  auteur
}

class "VIDEO" as V {
  --
  duree
  format
  resolution
}

class "DOCUMENT_PDF" as D {
  --
  nombrePages
  tailleMo
}

class "QUIZ" as Q {
  --
  nombreQuestions
  dureeLimite
}

C <|-- V
C <|-- D
C <|-- Q

note bottom of C
  Spécialisation totale + exclusive
  Contrainte : XT (partition)
end note
@enduml
```

### La CIF : contrainte d'intégrité fonctionnelle

La CIF est une notation MERISE pour exprimer une dépendance
fonctionnelle entre entités au sein d'une association. Elle indique
qu'une combinaison d'occurrences d'un côté détermine de manière unique
une occurrence de l'autre côté.

Concrètement, la CIF est souvent introduite pour traduire un cas
fréquent : on a une association ternaire mais l'analyse révèle qu'en
réalité, deux des entités déterminent la troisième. Exemple : on
modélise "un professeur enseigne une matière dans une salle". Si dans
les faits, dès qu'on connaît le professeur et la matière, la salle
est déterminée (un seul créneau possible), il s'agit d'une CIF.

```plantuml
@startuml
hide circle

entity "PROFESSEUR" as P {
  * idProfesseur
}

entity "MATIERE" as M {
  * idMatiere
}

entity "SALLE" as S {
  * idSalle
}

diamond "ENSEIGNER" as E

P -- E
M -- E
E -- S

note bottom of E
  CIF : (PROFESSEUR, MATIERE) → SALLE
end note
@enduml
```

En pratique, beaucoup de concepteurs préfèrent transformer ces CIF en
une association binaire (entre les deux entités déterminantes) avec
une propriété portant la valeur déterminée. C'est souvent plus clair
et plus facile à implémenter.

### Les contraintes inter-associations

Imaginez une plateforme de réservation de cours. Un cours est donné
par un professeur. Un élève réserve une séance. Mais une règle métier
existe : "Un élève ne peut réserver une séance que si son professeur
référent l'autorise." Cette règle implique deux associations distinctes
qui doivent rester cohérentes entre elles. C'est typiquement ce
qu'expriment les **contraintes inter-associations**.

MERISE 2 propose quatre contraintes principales, représentées par des
cercles ou bulles reliant les associations concernées :

- **Exclusion (X)** : les deux associations sont mutuellement
  exclusives. Une occurrence peut participer à l'une ou à l'autre,
  mais pas aux deux à la fois.
- **Totalité (T)** : toute occurrence doit participer à au moins une
  des associations concernées.
- **Partition (XT)** : combinaison des deux. Une occurrence participe à
  une et une seule des associations.
- **Inclusion (I)** : la participation à une association implique la
  participation à une autre.

Voyons un exemple d'exclusion :

```plantuml
@startuml
hide circle

entity "VEHICULE" as V {
  * idVehicule
}

entity "PARTICULIER" as P {
  * idParticulier
}

entity "ENTREPRISE" as E {
  * idEntreprise
}

V "1,1" -- "0,n" P : appartenirParticulier
V "1,1" -- "0,n" E : appartenirEntreprise

note bottom
  Contrainte X (exclusion) :
  un véhicule appartient soit à un particulier,
  soit à une entreprise, jamais aux deux.
end note
@enduml
```

Ces contraintes sont rarement implémentées directement par le SGBD.
Elles sont le plus souvent traduites par des règles applicatives ou
par des contraintes CHECK. Néanmoins, les faire apparaître dans le
MCD documente clairement les règles métier et évite les ambiguïtés
lors de la conception.

## Exercice final

Vous concevez le système d'information d'une chaîne de salles de
sport. Le métier vous fournit les règles suivantes :

1. La chaîne possède plusieurs salles, chacune située dans une ville.
2. Chaque salle propose des cours collectifs. Chaque cours a un
   intitulé, une durée et un nombre maximal de participants.
3. Les cours sont donnés par des coachs. Tous les coachs sont
   employés par la chaîne.
4. Les abonnés s'inscrivent à des cours. Chaque inscription mémorise
   la date d'inscription.
5. Il existe deux types d'abonnés : les abonnés **individuels** (avec
   un type d'abonnement, une date de début et une date de fin) et les
   abonnés **entreprise** (avec une raison sociale et un numéro de
   contrat). Un abonné est obligatoirement de l'un de ces deux
   types, jamais des deux à la fois.
6. Le contrat d'un abonné entreprise peut couvrir plusieurs salles, ou
   être limité à une seule.
7. Les salles ont des équipements numérotés (tapis 1, tapis 2,
   vélo 1, vélo 2...). Le numéro d'équipement est unique par salle
   mais se répète d'une salle à l'autre.

Construisez le MCD complet. Vous devrez utiliser au moins :

- Une spécialisation avec sa contrainte
- Une entité faible avec identifiant relatif
- Plusieurs associations avec cardinalités justifiées

### Correction exercice final {collapsible="true"}

Cette analyse mobilise toutes les notions avancées de MERISE 2.
Reprenons les règles une par une.

**Entités principales** : SALLE, COURS, COACH, ABONNE (avec
spécialisation), EQUIPEMENT (entité faible).

**Spécialisation de ABONNE** : règle 5 → totale et exclusive
(partition XT).

**Entité faible EQUIPEMENT** : règle 7 → identifiant relatif
(idSalle, numeroEquipement).

```plantuml
@startuml
hide circle

class "ABONNE" as A {
  * idAbonne
  --
  nom
  prenom
  email
}

class "ABONNE_INDIVIDUEL" as AI {
  --
  typeAbonnement
  dateDebut
  dateFin
}

class "ABONNE_ENTREPRISE" as AE {
  --
  raisonSociale
  numeroContrat
}

A <|-- AI
A <|-- AE

note right of A
  Spécialisation totale + exclusive
  Contrainte : XT (partition)
end note

entity "SALLE" as S {
  * idSalle
  --
  nom
  ville
  adresse
}

entity "COURS" as C {
  * idCours
  --
  intitule
  duree
  nbMaxParticipants
}

entity "COACH" as Co {
  * idCoach
  --
  nom
  prenom
  specialite
}

entity "EQUIPEMENT" as E {
  * numeroEquipement
  --
  typeEquipement
  etat
}

S "1,n" -- "1,1" C : proposer
S "1,n" -- "1,1" E : posseder
note right of E
  Identifiant relatif :
  (idSalle, numeroEquipement)
end note

Co "1,n" -- "1,n" C : animer
A "0,n" -- "0,n" C : inscrireA
note bottom
  Propriété portée :
  dateInscription
end note

AE "1,1" -- "1,n" S : couvrir
@enduml
```

**Détails des cardinalités** :

- SALLE-COURS via PROPOSER : `(1,n)` côté salle, `(1,1)` côté cours.
  Une salle propose au moins un cours, un cours appartient à une
  seule salle.
- SALLE-EQUIPEMENT via POSSEDER : `(1,n)` côté salle, `(1,1)` côté
  équipement. Cardinalité (1,1) obligatoire pour identifiant relatif.
- COACH-COURS via ANIMER : `(1,n)` des deux côtés. Un coach anime
  plusieurs cours, et un cours peut être animé par plusieurs coachs
  (rotations, remplacements).
- ABONNE-COURS via INSCRIRE_A : `(0,n)` des deux côtés. Un abonné
  peut s'inscrire à plusieurs cours, un cours peut avoir plusieurs
  inscrits. Cette association porte `dateInscription`.
- ABONNE_ENTREPRISE-SALLE via COUVRIR : `(1,n)` côté salle (le
  contrat couvre au moins une salle, règle 6) et `(1,1)` côté
  entreprise... attention, il y a une subtilité.

**Point délicat** : la règle 6 indique que le contrat d'un abonné
entreprise peut couvrir plusieurs salles. La cardinalité côté SALLE
est donc `(1,n)`. Côté ABONNE_ENTREPRISE, il faut décider : un abonné
entreprise correspond-il à un seul contrat (donc un seul groupe de
salles) ou à plusieurs ? L'énoncé suggère un contrat par abonné
entreprise. La cardinalité côté ABONNE_ENTREPRISE est donc `(0,n)`
côté SALLE (plusieurs salles couvertes) ; côté SALLE, on lit `(0,n)`
côté ABONNE_ENTREPRISE (plusieurs entreprises peuvent avoir un
contrat couvrant cette salle). Le schéma corrigé montre cette
association comme `(0,n)-(0,n)`.

Cet exercice montre l'importance de noter les ambiguïtés et de les
discuter avec le métier.

## Conclusion de la partie

Vous disposez maintenant de tous les outils du formalisme MERISE 2.
L'identifiant relatif vous permet de modéliser des entités qui
n'existent qu'au sein d'une autre. La spécialisation hiérarchise vos
concepts métier sans duplication. La CIF formalise certaines
dépendances internes aux associations. Les contraintes
inter-associations expriment les règles de cohérence entre plusieurs
liens.

Connaître ces constructions ne suffit pas : il faut savoir quand les
utiliser. Le mauvais usage du formalisme (héritage abusif, contraintes
exotiques) nuit autant que son ignorance. La partie suivante vous
propose une démarche structurée pour élaborer un MCD de qualité, ainsi
qu'une grille de relecture pour valider votre travail.

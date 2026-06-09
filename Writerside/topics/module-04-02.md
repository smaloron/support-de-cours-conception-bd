# Les associations et les cardinalités

## Introduction

Avez-vous déjà essayé de lire un plan du métro parisien sans les lignes
de connexion entre les stations ? Vous verriez des points épars, sans
moyen de comprendre comment circuler. Les stations existent, mais elles
n'ont aucune utilité tant qu'on ne sait pas comment elles se relient.

Il en va exactement de même pour vos entités. Une base de données qui se
contenterait de listes isolées n'aurait que peu d'intérêt. Ce qui fait
la richesse d'un système d'information, ce sont les **liens** entre les
données. Un client passe des commandes. Un produit appartient à une
catégorie. Un employé travaille dans un service. Ces liens portent un
nom en MERISE : ce sont les **associations**.

Dans cette partie, vous allez apprendre à identifier et représenter ces
associations. Vous découvrirez également la notion centrale de
**cardinalité**, qui précise combien d'occurrences participent à chaque
lien. Maîtriser les cardinalités, c'est s'assurer que le modèle reflète
fidèlement les règles de gestion du métier. Une cardinalité mal posée
peut autoriser des situations absurdes, ou au contraire interdire des
cas légitimes. C'est ici que se joue une grande partie de la qualité
d'un MCD.

### Les associations

Une équipe de football sans terrain est-elle vraiment une équipe ? Et
des joueurs sans équipe, sont-ils des coéquipiers ? Pas vraiment. Ce qui
fait l'équipe, c'est l'**appartenance** des joueurs au club. Cette
appartenance n'est ni un joueur, ni une équipe : c'est un lien entre
les deux. En MERISE, ce lien porte le nom d'**association**.

Une **association** représente une relation sémantique entre deux ou
plusieurs entités. Elle se dessine sous forme d'un losange ou d'un
ovale, relié aux entités concernées par des traits appelés "pattes".

Le nom d'une association doit refléter sa signification métier. On
utilise généralement un verbe à l'infinitif (PASSER, APPARTENIR,
TRAVAILLER) ou un nom signifiant (POSSESSION, INSCRIPTION,
AFFECTATION). L'essentiel est que la lecture du schéma soit fluide.

Voici une association entre un client et une commande :

```plantuml
@startuml
hide circle

entity "CLIENT" as Client {
  * idClient
  --
  nom
  prenom
}

entity "COMMANDE" as Commande {
  * idCommande
  --
  dateCommande
  montant
}

Client "1,1" -- "0,n" Commande : passer
@enduml
```

On distingue plusieurs types d'associations selon leur structure :

- L'**association binaire** relie deux entités. C'est de loin le cas
  le plus fréquent.
- L'**association ternaire** relie trois entités. Elle s'utilise quand
  le lien n'a de sens qu'avec les trois ensemble. Exemple : un
  professeur enseigne une matière à une classe.
- L'**association n-aire** relie quatre entités ou plus. C'est très
  rare et souvent décomposable en associations binaires.
- L'**association réflexive** relie une entité à elle-même. Exemple :
  un employé encadre d'autres employés ; un article fait référence à
  d'autres articles.

Une association peut être **porteuse de propriétés**. C'est le cas
quand certaines informations n'appartiennent ni à l'une ni à l'autre
des entités liées, mais au lien lui-même. Exemple classique : la note
obtenue par un étudiant à un examen. La note n'est pas une
caractéristique de l'étudiant (qui a plusieurs notes), ni de l'examen
(passé par plusieurs étudiants). Elle est portée par l'association
PASSER entre ETUDIANT et EXAMEN.

```plantuml
@startuml
hide circle

entity "ETUDIANT" as Etudiant {
  * idEtudiant
  --
  nom
  prenom
}

entity "EXAMEN" as Examen {
  * idExamen
  --
  matiere
  dateExamen
}

diamond "PASSER" as Passer
note bottom of Passer
  note
end note

Etudiant "1,n" -- Passer
Passer -- "0,n" Examen
@enduml
```

Identifier les bonnes associations demande un peu de pratique. Voici
quelques signaux qui aident :

- Un **verbe** dans le cahier des charges suggère souvent une
  association ("le client commande", "l'élève s'inscrit", "le
  professeur enseigne").
- Une **propriété qui dépend de deux entités** révèle une association
  porteuse de propriétés (la quantité commandée dépend à la fois du
  produit et de la commande).
- Une **liste répétitive** dans une entité (plusieurs auteurs, plusieurs
  catégories) traduit le besoin d'une association vers une autre
  entité.

À l'inverse, certains pièges sont fréquents :

- Confondre une **association** avec une **propriété calculable** (le
  total d'une facture n'est pas une association, c'est un calcul).
- Créer une **association inutile** quand le lien est déjà implicite
  par les identifiants (rare mais possible avec les héritages).

#### Exemple pratique {id="exemple-pratique-associations"}

Reprenons l'agence immobilière. Le métier précise : "Nous gérons des
biens immobiliers que nous mettons en location. Chaque bien
appartient à un propriétaire. Quand nous louons un bien, nous gardons
trace du locataire, de la date de début et de la date de fin du
bail." On identifie deux associations :

```plantuml
@startuml
hide circle

entity "PROPRIETAIRE" as Proprio {
  * idProprietaire
  --
  nom
  prenom
}

entity "BIEN" as Bien {
  * idBien
  --
  adresse
  surface
}

entity "LOCATAIRE" as Loc {
  * idLocataire
  --
  nom
  prenom
}

Proprio -- Bien : posseder
Bien -- Loc : louer
@enduml
```

L'association LOUER mérite l'attention : elle porte les propriétés
`dateDebut` et `dateFin`, car ces dates n'appartiennent ni au bien
(plusieurs locations possibles), ni au locataire (plusieurs biens
loués). Elles sont des caractéristiques du **lien** lui-même.

#### Exercice 1

Une plateforme de cours en ligne souhaite gérer les inscriptions de
ses apprenants. Chaque apprenant peut s'inscrire à plusieurs
formations. Pour chaque inscription, on souhaite conserver la date
d'inscription, le mode de paiement choisi et l'état d'avancement (en
cours, terminé, abandonné). Identifiez les entités et l'association.
Précisez si l'association est porteuse de propriétés et lesquelles.

##### Correction exercice 1 {collapsible="true"}

Le schéma attendu comporte deux entités et une association porteuse
de propriétés :

```plantuml
@startuml
hide circle

entity "APPRENANT" as App {
  * idApprenant
  --
  nom
  prenom
  email
}

entity "FORMATION" as Form {
  * idFormation
  --
  titre
  duree
  prix
}

App -- Form : inscrire
note bottom
  Propriétés portées :
  dateInscription
  modePaiement
  etatAvancement
end note
@enduml
```

L'association INSCRIRE porte bien des propriétés :
`dateInscription`, `modePaiement` et `etatAvancement`. Aucune de ces
propriétés ne peut être stockée dans APPRENANT (un apprenant a
plusieurs inscriptions) ni dans FORMATION (une formation a plusieurs
inscrits).

Notez que l'identifiant unique d'une inscription sera obtenu par la
combinaison de `idApprenant` et `idFormation`, à condition qu'un
apprenant ne puisse pas s'inscrire deux fois à la même formation. Si
ce cas est autorisé, il faudra ajouter la date d'inscription dans la
clé, ou créer un identifiant spécifique à l'inscription.

### Les cardinalités

Si une association indique qu'un client peut passer des commandes,
combien de commandes peut-il passer ? Une seule ? Plusieurs ? Et un
client doit-il absolument avoir passé au moins une commande pour
exister dans le système ? Ces questions sont fondamentales : elles
déterminent les règles de gestion que votre modèle va imposer.

En MERISE, on répond à ces questions à l'aide des **cardinalités**.
Une cardinalité est notée `(min, max)` du **côté de l'entité
concernée** par rapport à l'association. Elle précise :

- **min** : le nombre minimal d'occurrences de l'association auxquelles
  une occurrence de l'entité doit participer (généralement 0 ou 1)
- **max** : le nombre maximal d'occurrences de l'association auxquelles
  une occurrence de l'entité peut participer (généralement 1 ou n)

Les quatre cardinalités usuelles sont :

```plantuml
@startuml
hide circle

entity "A" as A1
entity "B" as B1
A1 "0,1" -- "0,1" B1 : assoc1

entity "A" as A2
entity "B" as B2
A2 "1,1" -- "1,1" B2 : assoc2

entity "A" as A3
entity "B" as B3
A3 "0,n" -- "0,n" B3 : assoc3

entity "A" as A4
entity "B" as B4
A4 "1,n" -- "1,n" B4 : assoc4
@enduml
```

Pour les poser correctement, vous devez vous poser deux questions de
chaque côté de l'association :

1. **Pour une occurrence donnée de l'entité**, combien d'occurrences
   au minimum doit-elle être liée par l'association ? (0 ou 1)
2. **Pour une occurrence donnée de l'entité**, combien d'occurrences
   au maximum peut-elle être liée par l'association ? (1 ou n)

La lecture systématique d'une cardinalité se fait ainsi : "Une
occurrence de [ENTITE A] est liée à [min] minimum et [max] maximum
occurrences de [ENTITE B] par l'association [NOM_ASSOCIATION]."

Prenez l'exemple suivant :

```plantuml
@startuml
hide circle

entity "CLIENT" as C {
  * idClient
}

entity "COMMANDE" as Cmd {
  * idCommande
}

C "1,1" -- "0,n" Cmd : passer
@enduml
```

Lecture côté commande : "Une commande est passée par 1 et 1 seul
client." (cardinalité 1,1 sur CLIENT)
Lecture côté client : "Un client passe 0 ou plusieurs commandes."
(cardinalité 0,n sur COMMANDE)

Notez l'astuce de lecture : la cardinalité posée du côté d'une entité
se lit en partant de l'**autre** entité. Cette inversion peut paraître
contre-intuitive ; entraînez-vous à la verbaliser systématiquement.

Quelques distinctions importantes :

- La **cardinalité minimale** exprime une **obligation** métier. Un
  minimum à 1 signifie qu'une occurrence ne peut pas exister sans la
  participation à l'association. Exemple : une commande doit
  obligatoirement appartenir à un client.
- La **cardinalité maximale** exprime la **multiplicité**. Un maximum
  à n signifie qu'il n'y a pas de limite (en pratique : autant que de
  besoin).

Des cardinalités exotiques existent. On peut avoir un maximum chiffré
(par exemple `(0,3)` si une règle de gestion impose un plafond strict),
ou un minimum supérieur à 1 (par exemple `(2,n)` pour un comité qui
exige au moins deux membres). Ces cas sont rares mais utiles à
connaître.

#### Exemple pratique {id="exemple-pratique-cardinalites"}

Reprenons l'agence immobilière. Les règles de gestion du métier
sont :

- Un bien peut appartenir à un seul propriétaire (pas d'indivision
  dans cette version).
- Un propriétaire possède au moins un bien (sinon il ne nous
  intéresse pas).
- Un bien peut être loué plusieurs fois au cours du temps (à des
  périodes différentes).
- Un locataire peut louer plusieurs biens.

Voici la traduction :

```plantuml
@startuml
hide circle

entity "PROPRIETAIRE" as P {
  * idProprietaire
  --
  nom
}

entity "BIEN" as B {
  * idBien
  --
  adresse
}

entity "LOCATAIRE" as L {
  * idLocataire
  --
  nom
}

P "1,n" -- "1,1" B : posseder
B "0,n" -- "0,n" L : louer
@enduml
```

Lecture :

- Un propriétaire possède 1 ou plusieurs biens.
- Un bien est possédé par 1 et 1 seul propriétaire.
- Un bien peut être loué par 0 ou plusieurs locataires (au fil du
  temps).
- Un locataire peut louer 0 ou plusieurs biens.

L'association LOUER étant `(0,n)` des deux côtés, elle portera très
probablement des propriétés (dates du bail) et représentera plusieurs
occurrences au fil du temps.

#### Exercice 2

Pour la médiathèque municipale, le métier précise : "Un livre peut
être écrit par un ou plusieurs auteurs. Un auteur peut avoir écrit
plusieurs livres dans notre collection, ou un seul. Tout auteur dans
notre base doit avoir écrit au moins un livre que nous possédons."
Modélisez l'association entre LIVRE et AUTEUR avec les cardinalités
appropriées et justifiez chaque chiffre.

##### Correction exercice 2 {collapsible="true"}

Voici le schéma attendu :

```plantuml
@startuml
hide circle

entity "LIVRE" as Livre {
  * idLivre
  --
  titre
  isbn
}

entity "AUTEUR" as Auteur {
  * idAuteur
  --
  nom
  prenom
}

Livre "1,n" -- "1,n" Auteur : ecrire
@enduml
```

Justifications cardinalité par cardinalité :

**Côté LIVRE (cardinalité posée sur AUTEUR) :** `1,n`

- Min = 1 : tout livre doit avoir au moins un auteur (un livre sans
  auteur n'existe pas, ou alors c'est une oeuvre anonyme à modéliser
  autrement).
- Max = n : un livre peut être écrit par plusieurs auteurs
  (collaboration, ouvrage collectif).

**Côté AUTEUR (cardinalité posée sur LIVRE) :** `1,n`

- Min = 1 : tout auteur de la base doit avoir écrit au moins un
  livre que nous possédons (c'est le métier qui le dit).
- Max = n : un auteur peut avoir écrit plusieurs livres.

L'association ECRIRE pourrait éventuellement porter des propriétés
comme `roleAuteur` (auteur principal, co-auteur, illustrateur,
traducteur) selon les besoins.

## Exercice final

Vous travaillez pour une plateforme de réservation de cours
particuliers en ligne. Voici les règles de gestion fournies par le
chef de produit :

1. La plateforme propose plusieurs disciplines (mathématiques,
   français, physique...).
2. Chaque professeur peut enseigner une ou plusieurs disciplines.
3. Chaque discipline est enseignée par au moins un professeur.
4. Les élèves réservent des séances de cours auprès des professeurs.
5. Une séance concerne un seul professeur, un seul élève et une seule
   discipline.
6. Une séance est caractérisée par une date, une heure de début et
   une durée.
7. Un professeur fixe son tarif horaire propre à chaque discipline
   qu'il enseigne (un professeur peut être plus cher en physique
   qu'en maths).
8. Un élève peut avoir réservé des séances avec plusieurs
   professeurs.

Construisez le MCD complet en respectant ces règles. Vous devrez
identifier les entités, les associations (y compris une association
ternaire si nécessaire), et poser toutes les cardinalités en les
justifiant brièvement.

### Correction exercice final {collapsible="true"}

L'analyse met en évidence quatre entités : ELEVE, PROFESSEUR,
DISCIPLINE et SEANCE. La règle 5 indique qu'une séance combine trois
entités, ce qui suggère soit une association ternaire, soit une entité
SEANCE liée à trois entités par des associations binaires. La
deuxième option est généralement préférable car elle facilite la
gestion des propriétés de la séance.

Une difficulté supplémentaire : le tarif horaire dépend du couple
(professeur, discipline). C'est une association porteuse de
propriétés, à part de l'entité SEANCE.

```plantuml
@startuml
hide circle

entity "ELEVE" as E {
  * idEleve
  --
  nom
  prenom
}

entity "PROFESSEUR" as P {
  * idProfesseur
  --
  nom
  prenom
}

entity "DISCIPLINE" as D {
  * idDiscipline
  --
  intitule
}

entity "SEANCE" as S {
  * idSeance
  --
  dateSeance
  heureDebut
  duree
}

P "1,n" -- "1,n" D : enseigner
note right of P::enseigner
  Propriété portée :
  tarifHoraire
end note

E "1,1" -- "0,n" S : reserver
P "1,1" -- "0,n" S : assurer
D "1,1" -- "0,n" S : porterSur
@enduml
```

**Justification des cardinalités** :

- ENSEIGNER entre PROFESSEUR et DISCIPLINE : `1,n` des deux côtés,
  conformément aux règles 2 et 3. Cette association porte le
  `tarifHoraire` (règle 7).
- RESERVER entre ELEVE et SEANCE : `1,1` côté SEANCE (une séance
  concerne un seul élève) et `0,n` côté ELEVE (un élève peut avoir
  zéro ou plusieurs séances).
- ASSURER entre PROFESSEUR et SEANCE : `1,1` côté SEANCE (un seul
  professeur par séance) et `0,n` côté PROFESSEUR.
- PORTER_SUR entre DISCIPLINE et SEANCE : `1,1` côté SEANCE (une
  seule discipline) et `0,n` côté DISCIPLINE.

**Remarque** : la cohérence métier doit être vérifiée à un niveau
applicatif. Le modèle n'empêche pas qu'une séance assignée à un
professeur P et à une discipline D corresponde à un couple (P, D)
qui n'existe pas dans ENSEIGNER. Ce type de contrainte
inter-associations sera abordé dans la partie sur MERISE 2.

## Conclusion de la partie

Vous savez maintenant exprimer les liens entre vos entités à travers
des associations binaires ou plus complexes, et vous maîtrisez la
notation des cardinalités MERISE. Vous avez perçu qu'une cardinalité
ne se pose pas au hasard : elle reflète une règle de gestion précise du
métier, qu'il faut savoir verbaliser et justifier.

Cependant, certains cas restent difficiles à modéliser avec ces seuls
outils. Comment représenter une hiérarchie de concepts (un véhicule
peut être une voiture ou une moto, avec des propriétés spécifiques) ?
Comment exprimer qu'une ligne de facture n'existe pas sans sa facture ?
Comment garantir qu'une séance assignée à un professeur le soit
uniquement dans une discipline qu'il enseigne réellement ?

Pour répondre à ces questions, vous allez découvrir les notions
avancées de MERISE 2 dans la partie suivante : identifiant relatif,
spécialisation et contraintes inter-associations.

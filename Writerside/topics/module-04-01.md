# Le formalisme MERISE et les entités

## Introduction

Comment passer d'une liste désordonnée de données à une représentation
graphique claire et partageable ? C'est tout l'enjeu du formalisme
MERISE. Imaginez que vous deviez expliquer le fonctionnement d'une ville
à quelqu'un : vous ne lui réciteriez pas une liste de bâtiments. Vous
sortiriez une carte. Une carte permet de saisir d'un coup d'oeil les
relations entre les éléments, les distances, les voisinages.

Le formalisme MERISE est cette carte pour vos données. Il propose un
langage graphique standardisé qui permet à un développeur français, à un
expert métier et à un chef de projet de se comprendre instantanément.
Dans cette partie, vous allez découvrir les conventions graphiques de
MERISE, puis vous concentrer sur la brique fondamentale du MCD :
l'entité. Vous apprendrez à identifier les entités pertinentes, à les
nommer correctement, à choisir leurs propriétés et surtout à définir
leur identifiant. Cette dernière notion est cruciale : un mauvais choix
d'identifiant peut compromettre toute la suite de la conception.

### Présentation du formalisme MERISE

Saviez-vous que MERISE est l'un des rares acronymes informatiques qui
ne signifie rien d'officiel ? Le nom fait référence au merisier, un
arbre fruitier français, choisi par les concepteurs comme symbole
d'enracinement. MERISE est née à la fin des années 1970 d'une commande
publique française. Le ministère de l'Industrie souhaitait disposer
d'une méthode rigoureuse de conception des systèmes d'information,
indépendante des éditeurs et accessible à tous. Pendant des décennies,
MERISE a été enseignée dans toutes les écoles d'informatique en France
et reste aujourd'hui un standard de fait dans la formation et dans de
nombreuses entreprises.

Le formalisme MERISE repose sur une représentation graphique simple
mais expressive. Trois éléments principaux composent un MCD :

- Les **entités** représentent les objets ou concepts du monde réel que
  l'on souhaite mémoriser. Elles sont dessinées sous forme de
  rectangles.
- Les **associations** représentent les liens entre entités. Elles sont
  dessinées sous forme de losanges ou d'ovales selon les outils.
- Les **cardinalités** indiquent combien d'occurrences participent à
  chaque association. Elles sont notées sur les pattes reliant entités
  et associations.

Voici une représentation conceptuelle d'un MCD minimal :

```plantuml
@startuml
hide circle
skinparam linetype ortho

entity "CLIENT" as Client {
  * idClient
  --
  nom
  prenom
  email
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

Plusieurs outils permettent de dessiner des MCD selon le formalisme
MERISE. Vous rencontrerez principalement Looping (gratuit, riche
fonctionnellement), JMerise (très utilisé en formation), MoCoDo (en
ligne, sans installation) et MagicDraw (commercial, pour les contextes
exigeants). Le choix d'outil compte peu pour apprendre : ce qui importe,
c'est la compréhension du formalisme.

MERISE 2, apparue dans les années 1990, a apporté des extensions
importantes comme l'héritage (spécialisation) et les contraintes
inter-associations. Ces concepts seront étudiés en détail un peu plus
loin dans ce module.

Avant d'aller plus loin, prenez conscience d'une différence majeure
entre MERISE et les approches anglo-saxonnes Entity/Relationship (E/R).
En MERISE, les cardinalités se lisent du côté de l'entité concernée.
Dans la notation Crow's Foot (très répandue dans les outils modernes),
elles se lisent du côté opposé. Cette inversion est une source
classique d'erreurs. Vous reverrez ce point dans le module dédié aux
diagrammes E/R.

#### Exemple pratique {id="exemple-pratique-formalisme"}

Considérons un mini-cas : une école veut gérer ses étudiants et les
cours qu'ils suivent. Une lecture rapide nous donne deux concepts
métier (étudiant, cours) et un lien (suivre). Voici la traduction
graphique :

```plantuml
@startuml
hide circle

entity "ETUDIANT" as Etudiant {
  * idEtudiant
  --
  nom
  prenom
  dateNaissance
}

entity "COURS" as Cours {
  * idCours
  --
  intitule
  duree
}

Etudiant "0,n" -- "0,n" Cours : suivre
@enduml
```

Notez la simplicité du schéma. Vous lirez ce MCD ainsi : "Un étudiant
suit zéro ou plusieurs cours. Un cours est suivi par zéro ou plusieurs
étudiants." Cette lecture vocale est un test essentiel : un bon MCD se
raconte.

#### Exercice 1

Vous travaillez pour une petite agence immobilière. Le directeur vous
explique : "Nous gérons des biens immobiliers que nous mettons en
location. Chaque bien appartient à un propriétaire, et nous voulons
savoir qui possède quoi." Identifiez les entités probables et le lien
entre elles, puis dessinez le squelette du MCD (sans les
cardinalités, juste les boîtes et le lien).

##### Correction exercice 1 {collapsible="true"}

L'énoncé met en évidence deux concepts métier : le bien immobilier et
le propriétaire. Le lien sémantique est la possession. Voici le
squelette attendu :

```plantuml
@startuml
hide circle

entity "PROPRIETAIRE" as Proprietaire {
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

Proprietaire -- Bien : posseder
@enduml
```

À ce stade, ne vous préoccupez pas des cardinalités. Vous verrez
qu'un même bien peut être détenu en indivision par plusieurs
propriétaires, ce qui changera la cardinalité dans une prochaine
itération.

### Les entités

Une entité, qu'est-ce que c'est précisément ? Imaginez un classeur dans
un bureau. Sur la tranche, vous lisez "Clients". À l'intérieur, vous
trouvez des fiches, toutes structurées de la même façon : nom, prénom,
adresse, téléphone. Chaque fiche concerne un client précis. Le classeur
représente l'entité (le concept général "Client"), et chaque fiche
représente une occurrence (un client particulier).

En MERISE, une **entité** est un ensemble d'objets de même nature, que
l'on souhaite décrire par un ensemble commun de propriétés. Chaque
objet individuel est appelé une **occurrence** de l'entité.

L'entité doit représenter un concept stable et identifiable du métier.
Elle ne doit pas être confondue avec une simple liste d'attributs. Une
question rapide vous aide à valider une entité candidate : "Peut-on
parler d'occurrences distinctes de ce concept ?" Si la réponse est oui,
vous tenez une entité.

Chaque entité possède :

- Un **nom**, généralement écrit en MAJUSCULES, au singulier, en
  français clair. Le nom doit refléter le concept métier (CLIENT,
  PRODUIT, COMMANDE).
- Un ensemble de **propriétés** (ou attributs) qui décrivent les
  caractéristiques de chaque occurrence.
- Un **identifiant** (souligné ou précédé d'une marque) qui permet de
  distinguer sans ambiguïté chaque occurrence.

Voici la représentation visuelle d'une entité :

```plantuml
@startuml
hide circle

entity "PRODUIT" as Produit {
  * idProduit
  --
  libelle
  prixUnitaire
  stock
  dateMiseEnVente
}
@enduml
```

Le choix de l'identifiant mérite une attention particulière. Vous avez
deux grandes familles :

- L'**identifiant naturel** : une propriété métier qui identifie déjà
  l'occurrence dans la réalité (numéro de sécurité sociale, code ISBN,
  immatriculation d'un véhicule).
- L'**identifiant technique** : un numéro séquentiel généré
  automatiquement, sans signification métier.

En pratique professionnelle, on privilégie souvent l'identifiant
technique. Pourquoi ? Parce que les identifiants naturels changent
parfois (un numéro de téléphone peut bouger, une raison sociale aussi),
et que rien n'est plus douloureux que de modifier une clé primaire dans
une base en production.

Une entité peut être **forte** (elle existe par elle-même) ou **faible**
(son identifiant dépend d'une autre entité). Vous reverrez les entités
faibles dans la partie consacrée à MERISE 2.

#### Exemple pratique {id="exemple-pratique-entites"}

Reprenons l'agence immobilière. Le métier précise : "Nous gérons des
biens (appartements, maisons) avec une adresse, une surface, un
nombre de pièces et une année de construction. Chaque bien a un
identifiant interne unique." Voici l'entité correspondante :

```plantuml
@startuml
hide circle

entity "BIEN" as Bien {
  * idBien
  --
  typeBien
  adresse
  codePostal
  ville
  surface
  nombrePieces
  anneeConstruction
}
@enduml
```

Quelques remarques :

- L'identifiant `idBien` est technique. On évite ainsi de dépendre
  d'une adresse qui pourrait être modifiée.
- La propriété `typeBien` permet de différencier appartement et
  maison sans créer deux entités séparées (à condition que les
  propriétés communes soient identiques).
- Les propriétés sont listées en français, en minuscules ou en
  camelCase selon la convention de l'équipe.

#### Exercice 2

Vous concevez un système pour une médiathèque municipale. Les
documents prêtés peuvent être des livres, identifiés chacun par un
ISBN, un titre, un ou plusieurs auteurs et un nombre de pages.
Modélisez l'entité LIVRE en justifiant le choix de l'identifiant. Le
fait qu'un livre puisse avoir plusieurs auteurs pose-t-il un
problème pour cette entité prise isolément ?

##### Correction exercice 2 {collapsible="true"}

Voici une modélisation possible :

```plantuml
@startuml
hide circle

entity "LIVRE" as Livre {
  * idLivre
  --
  isbn
  titre
  nombrePages
}
@enduml
```

**Justification du choix de l'identifiant** : nous utilisons un
identifiant technique `idLivre` plutôt que l'ISBN. Deux raisons :

1. Tous les livres anciens n'ont pas d'ISBN (système créé en 1970).
2. La médiathèque peut posséder plusieurs exemplaires du même titre.
   Si on identifiait par ISBN, on ne pourrait pas distinguer les
   exemplaires entre eux.

L'ISBN reste présent comme propriété, et on pourra y ajouter une
contrainte d'unicité au niveau logique si nécessaire.

**Problème des auteurs multiples** : oui, c'est un problème pour
cette entité prise isolément. Une propriété ne peut pas contenir
plusieurs valeurs (règle d'atomicité de la première forme normale).
Si un livre a plusieurs auteurs, il faut créer une entité AUTEUR
séparée et la relier au LIVRE par une association. C'est exactement
le type de cas qui justifie l'usage des associations, sujet de la
partie suivante.

## Exercice final

Une association culturelle gère une école de musique. Elle souhaite
informatiser sa gestion. Voici un extrait d'entretien avec la
secrétaire : "Nous avons des élèves qui s'inscrivent aux cours. Chaque
élève a un nom, un prénom, une date de naissance, un numéro de
téléphone et un email. Pour les mineurs, on a aussi les coordonnées du
représentant légal. Nous proposons différents cours : piano, guitare,
chant, batterie. Chaque cours a un intitulé, un niveau (débutant,
intermédiaire, avancé) et un tarif annuel. Les cours sont donnés par
nos professeurs, dont nous gardons le nom, le prénom, la spécialité et
le numéro SIRET pour les payer."

À partir de cet extrait, identifiez les entités candidates. Pour chaque
entité, listez les propriétés et proposez un identifiant en
justifiant votre choix. Ne représentez pas les associations dans cet
exercice : concentrez-vous uniquement sur les entités. Notez les
hésitations ou ambiguïtés que vous rencontrez : elles seront résolues
dans la suite du module.

### Correction exercice final {collapsible="true"}

L'analyse fait ressortir trois entités principales :

```plantuml
@startuml
hide circle

entity "ELEVE" as Eleve {
  * idEleve
  --
  nom
  prenom
  dateNaissance
  telephone
  email
  nomRepresentant
  prenomRepresentant
  telephoneRepresentant
}

entity "COURS" as Cours {
  * idCours
  --
  intitule
  niveau
  tarifAnnuel
}

entity "PROFESSEUR" as Professeur {
  * idProfesseur
  --
  nom
  prenom
  specialite
  numeroSiret
}
@enduml
```

**Justifications des identifiants** :

- `idEleve` : identifiant technique. Le nom et prénom ne suffisent
  pas (homonymes possibles), et imposer le numéro de téléphone serait
  trop fragile.
- `idCours` : identifiant technique. L'intitulé seul ne suffit pas
  car deux cours peuvent porter le même nom à des niveaux différents.
- `idProfesseur` : identifiant technique. Le SIRET pourrait servir
  d'identifiant naturel, mais on préfère un identifiant technique pour
  rester indépendant des évolutions administratives.

**Ambiguïtés à noter pour la suite** :

- Les informations du représentant légal pourraient justifier une
  entité dédiée si plusieurs élèves partagent le même représentant
  (cas de la fratrie). C'est une décision de modélisation à prendre
  en concertation avec le métier.
- Le "niveau" du cours est une énumération fermée. À voir si on en
  fait une entité ou une simple propriété typée.
- L'intitulé du cours (piano, guitare...) renvoie à un instrument.
  Faut-il une entité INSTRUMENT ? La question dépend de l'usage
  prévu.

Ces hésitations sont saines. Un bon concepteur les note et les
soumet au métier plutôt que de trancher seul.

## Conclusion de la partie

Vous avez fait connaissance avec le formalisme MERISE et sa brique
fondamentale : l'entité. Vous savez désormais qu'une entité représente
un concept métier doté d'occurrences distinctes, que ses propriétés
décrivent ces occurrences, et que son identifiant en garantit l'unicité.
Vous avez également perçu l'intérêt d'un identifiant technique sur un
identifiant naturel dans la majorité des cas.

Toutefois, une entité isolée ne raconte qu'une partie de l'histoire.
Les concepts métier interagissent : un client passe des commandes, un
livre a des auteurs, un élève suit des cours. Pour représenter ces
liens, vous allez maintenant aborder la notion d'**association** et son
inséparable compagne, la **cardinalité**. C'est l'objet de la partie
suivante.

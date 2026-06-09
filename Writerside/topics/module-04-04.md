# Démarche d'élaboration et validation d'un MCD

## Introduction

Demandez à un chef cuisinier comment il prépare un plat complexe. Il ne
vous répondra pas "je mélange tout". Il vous décrira une succession
d'étapes : mise en place des ingrédients, préparation des bases,
cuissons étagées, dressage. Chaque étape a son rôle, et l'ordre compte.
Improvisez l'ordre, et le plat rate.

La construction d'un MCD obéit à la même logique. Vous disposez
maintenant de tous les éléments du formalisme : entités, associations,
cardinalités, identifiants relatifs, héritage. Mais comment passer
d'un cahier des charges brut à un MCD propre ? Quelles étapes suivre ?
Comment éviter de tourner en rond ?

Cette partie propose une démarche structurée et éprouvée. Vous
apprendrez à organiser votre travail en six étapes, depuis l'analyse
du dictionnaire jusqu'à la revue par les pairs. Vous découvrirez
également une grille de validation qui vous permettra de juger la
qualité de votre travail, de détecter les erreurs courantes et de
préparer la transition vers le modèle logique.

### Une démarche structurée en six étapes

Avez-vous déjà observé un débutant face à un cahier des charges
volumineux ? Souvent, il commence par dessiner des boîtes au hasard,
puis essaie de les relier. Le résultat est confus, des entités
manquent, d'autres sont redondantes. La méthode change tout.

La démarche que je vous propose part de votre travail des modules
précédents (dictionnaire de données, dépendances fonctionnelles) et
vous mène à un MCD validé en six étapes successives.

```plantuml
@startuml
start
:Étape 1 : Analyse du dictionnaire
et des dépendances fonctionnelles;
:Étape 2 : Identification
et délimitation des entités;
:Étape 3 : Identification
des associations;
:Étape 4 : Pose des cardinalités;
:Étape 5 : Validation
des règles de gestion;
:Étape 6 : Revue critique
et optimisation;
stop
@enduml
```

#### Étape 1 : Analyse du dictionnaire et des dépendances fonctionnelles

Vous avez constitué un dictionnaire de données et établi une matrice de
dépendances fonctionnelles dans les modules précédents. Cette base est
votre point de départ. Avant toute chose, relisez-la avec un oeil
neuf. Repérez :

- Les propriétés qui se regroupent naturellement autour d'un même
  identifiant (candidats à devenir une entité)
- Les propriétés isolées qui pourraient relever de la calculée ou de
  la dérivée
- Les éventuelles incohérences ou ambiguïtés à éclaircir avec le
  métier

#### Étape 2 : Identification et délimitation des entités

Chaque ensemble cohérent de propriétés organisé autour d'un
identifiant devient une entité candidate. Vous devez ensuite valider
chaque candidat en vous posant trois questions :

1. **Existe-t-il plusieurs occurrences distinguables de ce concept ?**
   Sinon, ce n'est pas une entité, c'est une propriété ou une
   constante.
2. **Le concept a-t-il une réalité métier stable ?** Sinon, il s'agit
   peut-être d'une vue ou d'un calcul à reconstruire à la volée.
3. **Le concept est-il porteur de propriétés propres ?** Sinon, il
   pourrait être absorbé dans une autre entité.

Nommez les entités au singulier, en MAJUSCULES, en français clair.
Évitez les abréviations cryptiques.

#### Étape 3 : Identification des associations

Pour chaque paire d'entités, demandez-vous s'il existe un lien
sémantique entre elles. Les indices :

- Un **verbe** dans le cahier des charges reliant les deux concepts
- Une **propriété qui dépend des deux** (porteuse d'association)
- Une **règle de gestion** mentionnant les deux ensemble

Ne forcez pas les associations : tous les couples d'entités n'en ont
pas. À l'inverse, certaines associations en cachent une autre : si une
même paire est reliée par deux liens sémantiquement différents (par
exemple "un employé travaille dans un service" et "un employé dirige
un service"), créez deux associations distinctes.

#### Étape 4 : Pose des cardinalités

Pour chaque association, posez quatre cardinalités (deux par côté
pour une binaire). Verbalisez systématiquement chacune d'elles. Un bon
test : reformulez la cardinalité en phrase complète et soumettez-la
au métier. Si la personne métier hésite ou nuance, vous tenez une
ambiguïté à clarifier.

Soyez particulièrement attentif aux **minimums** : un minimum à 1
impose une obligation qui doit être justifiée par le métier. Quand
vous avez un doute, mettez 0 et notez la question.

#### Étape 5 : Validation des règles de gestion

Reprenez les règles de gestion fournies par le métier (ou recueillies
en entretien) et vérifiez que chacune est exprimée dans votre MCD ou
notée comme nécessitant un traitement applicatif. Toute règle qui ne
trouve pas sa place dans le modèle doit être consciemment laissée
hors du schéma.

#### Étape 6 : Revue critique et optimisation

Prenez du recul. Idéalement, faites relire votre MCD par un pair (un
autre développeur) et par un référent métier. Cherchez :

- Les **redondances** : une information stockée plusieurs fois
- Les **dépendances transitives** masquées
- Les **entités déséquilibrées** : trop de propriétés (à scinder ?)
  ou trop peu (à fusionner ?)
- Les **boucles** : trois entités reliées de manière redondante

#### Exemple pratique {id="exemple-pratique-demarche"}

Voyons l'application de la démarche sur un cas simple : la gestion
d'inscriptions à des ateliers d'une maison de quartier.

**Extrait de cahier des charges** : "Notre maison de quartier
propose des ateliers (cuisine, dessin, danse...) ouverts à nos
adhérents. Chaque atelier a un intitulé, un animateur, un jour, une
heure et un nombre maximal de participants. Un adhérent peut
s'inscrire à plusieurs ateliers. Nous gardons trace de la date
d'inscription et du règlement (oui/non)."

**Étape 1 (dictionnaire)** : intituleAtelier, jourAtelier,
heureAtelier, nbMaxParticipants, animateur, nomAdherent,
prenomAdherent, emailAdherent, dateInscription, regle.

**Étape 2 (entités)** : on identifie deux candidats clairs : ATELIER
et ADHERENT. L'animateur pourrait justifier une entité ANIMATEUR
si nous avions plus d'informations sur lui, sinon on le garde
comme propriété.

**Étape 3 (associations)** : "s'inscrire" est un verbe clair entre
ADHERENT et ATELIER. C'est notre association.

**Étape 4 (cardinalités)** :

- Adhérent → Atelier : un adhérent peut s'inscrire à plusieurs
  ateliers, ou ne pas s'inscrire (s'il vient seulement aux
  événements). Cardinalité (0,n).
- Atelier → Adhérent : un atelier peut avoir plusieurs inscrits,
  ou aucun avant les inscriptions. Cardinalité (0,n).

**Étape 5 (règles)** : dateInscription et regle sont portées par
l'association. Le nombre maximal de participants est dans
l'entité, mais la contrainte de respect du max devra être gérée
applicativement.

**Étape 6 (revue)** : l'animateur pourrait devenir une entité si on
veut suivre ses interventions sur plusieurs ateliers. Question à
poser au métier.

```plantuml
@startuml
hide circle

entity "ADHERENT" as A {
  * idAdherent
  --
  nom
  prenom
  email
}

entity "ATELIER" as At {
  * idAtelier
  --
  intitule
  jour
  heure
  nbMaxParticipants
  animateur
}

A "0,n" -- "0,n" At : inscrireA
note bottom
  Propriétés portées :
  dateInscription
  regle (oui/non)
end note
@enduml
```

#### Exercice 1

Vous recevez l'extrait de cahier des charges suivant : "Notre
clinique vétérinaire enregistre les visites des animaux. Chaque
animal appartient à un client (le propriétaire). Lors d'une
visite, on note la date, le motif et le diagnostic. Le vétérinaire
qui a effectué la visite est noté. Un client peut avoir plusieurs
animaux. Un animal peut avoir plusieurs visites au fil du temps.
Nous avons plusieurs vétérinaires dans la clinique." Appliquez la
démarche en six étapes et produisez le MCD.

##### Correction exercice 1 {collapsible="true"}

**Étape 1** : les données extraites sont l'animal (nom, espèce,
race...), le client (nom, prénom, contact), la visite (date,
motif, diagnostic) et le vétérinaire (nom, prénom, spécialité).

**Étape 2** : quatre entités candidates : ANIMAL, CLIENT, VISITE,
VETERINAIRE. La VISITE a une réalité métier propre (occurrences
multiples, propriétés spécifiques), elle mérite d'être une entité.

**Étape 3** : trois associations identifiées :

- POSSEDER entre CLIENT et ANIMAL
- CONCERNER entre VISITE et ANIMAL
- EFFECTUER entre VETERINAIRE et VISITE

**Étape 4** : cardinalités :

- POSSEDER : (1,n) côté CLIENT (au moins un animal), (1,1) côté
  ANIMAL (un seul propriétaire à un instant donné)
- CONCERNER : (1,1) côté VISITE (une visite concerne un seul
  animal), (1,n) côté ANIMAL (un animal a au moins une visite
  s'il est dans la base)
- EFFECTUER : (1,1) côté VISITE (un vétérinaire par visite),
  (1,n) côté VETERINAIRE (un vétérinaire effectue plusieurs
  visites)

**Étape 5** : toutes les règles de gestion sont exprimées.

**Étape 6** : la cardinalité (1,1) sur POSSEDER côté ANIMAL est
discutable : un animal peut changer de propriétaire. À noter pour
un éventuel ajout d'historique de propriété.

```plantuml
@startuml
hide circle

entity "CLIENT" as C {
  * idClient
  --
  nom
  prenom
  telephone
}

entity "ANIMAL" as A {
  * idAnimal
  --
  nom
  espece
  race
  dateNaissance
}

entity "VISITE" as V {
  * idVisite
  --
  dateVisite
  motif
  diagnostic
}

entity "VETERINAIRE" as Vet {
  * idVeterinaire
  --
  nom
  prenom
  specialite
}

C "1,n" -- "1,1" A : posseder
A "1,n" -- "1,1" V : concerner
Vet "1,n" -- "1,1" V : effectuer
@enduml
```

### Critères de qualité d'un MCD

Vous avez produit un MCD. Comment savoir s'il est bon ? Un client qui
achète une voiture vérifie l'état général, ouvre le capot, regarde le
carnet d'entretien, fait un essai. Vous devez appliquer la même
rigueur à votre MCD avant de le livrer.

Voici les principaux critères de qualité d'un MCD professionnel.

**Critère 1 : Conformité aux règles de gestion**

Chaque règle de gestion exprimée par le métier doit trouver une
traduction dans le MCD (entité, association, cardinalité, contrainte)
ou être consciemment notée comme à traiter applicativement. C'est le
critère le plus important. Un MCD techniquement parfait mais qui ne
reflète pas le métier est inutile.

**Critère 2 : Cohérence sémantique**

Le MCD doit pouvoir se lire comme un texte. Chaque association se
verbalise sans ambiguïté. Les noms d'entités et d'associations sont
explicites. Le métier doit reconnaître son activité dans le schéma.

**Critère 3 : Absence de redondance**

Aucune information ne doit être stockée à deux endroits. Si vous
voyez une propriété qui apparaît dans deux entités, posez-vous la
question. Soit il s'agit d'une erreur, soit la propriété appartient en
réalité à une troisième entité ou à une association.

**Critère 4 : Atomicité des propriétés**

Une propriété ne doit contenir qu'une valeur. "Liste des
téléphones" ou "Adresse complète sur une ligne" sont des signaux
d'alerte. On scinde, ou on crée une entité dédiée.

**Critère 5 : Lisibilité graphique**

Le schéma doit être équilibré, les croisements de pattes minimisés,
les entités regroupées par proximité fonctionnelle. Un MCD illisible
est un MCD invalidé en revue.

**Critère 6 : Justification des cardinalités**

Chaque cardinalité non triviale (en particulier les minimums à 1)
doit être justifiée par une règle métier précise. Au moindre doute,
posez la question au métier.

**Critère 7 : Évolutivité raisonnable**

Sans tomber dans l'anticipation excessive, votre MCD doit pouvoir
accueillir les évolutions prévisibles du métier sans refonte
majeure. Les cas génériques (statuts, types) doivent être modélisés
comme tels.

#### Exemple pratique {id="exemple-pratique-validation"}

Soumettons à la grille de qualité un MCD volontairement défectueux :

```plantuml
@startuml
hide circle

entity "COMMANDE" as C {
  * idCommande
  --
  nomClient
  prenomClient
  emailClient
  produits
  totalHT
  totalTTC
  tauxTVA
  dateCommande
}
@enduml
```

**Analyse critique** :

- Le **nom**, **prénom** et **email** du client appartiennent à une
  entité CLIENT, pas à la commande (redondance si le client passe
  plusieurs commandes).
- La propriété **produits** viole l'atomicité : on stocke une liste,
  ce qui révèle le besoin d'une entité PRODUIT et d'une association
  porteuse de quantité.
- **totalHT**, **totalTTC** et **tauxTVA** sont des données
  calculées à partir des lignes de commande. Faut-il les stocker ?
  Cela dépend du métier (souvent oui pour la traçabilité, mais ce
  n'est pas une atomicité claire).

Le MCD corrigé :

```plantuml
@startuml
hide circle

entity "CLIENT" as Cl {
  * idClient
  --
  nom
  prenom
  email
}

entity "COMMANDE" as Cmd {
  * idCommande
  --
  dateCommande
  tauxTVA
}

entity "PRODUIT" as P {
  * idProduit
  --
  libelle
  prixUnitaire
}

Cl "1,1" -- "0,n" Cmd : passer
Cmd "1,n" -- "0,n" P : contenir
note bottom
  Propriété portée :
  quantite
end note
@enduml
```

#### Exercice 2

Voici un MCD soumis à votre relecture. Identifiez au moins trois
défauts (redondance, atomicité, cohérence, cardinalité douteuse)
et proposez une version corrigée.

```plantuml
@startuml
hide circle

entity "EMPLOYE" as E {
  * idEmploye
  --
  nom
  prenom
  servicePrincipal
  serviceSecondaire
  dateNaissance
  age
}

entity "SERVICE" as S {
  * idService
  --
  nom
  nomChef
  prenomChef
}

E "0,1" -- "1,n" S : appartenir
@enduml
```

##### Correction exercice 2 {collapsible="true"}

**Défauts identifiés** :

1. **Atomicité violée** : EMPLOYE contient `servicePrincipal` et
   `serviceSecondaire`. Deux propriétés différentes pour exprimer
   "à quel service appartient l'employé" trahissent qu'un employé
   peut appartenir à plusieurs services. La modélisation correcte
   passe par l'association avec une cardinalité multiple.
2. **Donnée calculée** : `age` est dérivable de `dateNaissance`.
   On la supprime ou on la documente comme calculée.
3. **Redondance** : `nomChef` et `prenomChef` dans SERVICE
   dupliquent les informations d'un employé (le chef est un
   employé). Il faut créer une association DIRIGER entre EMPLOYE et
   SERVICE.
4. **Cardinalité incohérente** : `(0,1)` côté EMPLOYE signifie "un
   service est appartenu par au plus un employé". Faux : un
   service a plusieurs employés. La cardinalité doit être inversée
   et adaptée.

**MCD corrigé** :

```plantuml
@startuml
hide circle

entity "EMPLOYE" as E {
  * idEmploye
  --
  nom
  prenom
  dateNaissance
}

entity "SERVICE" as S {
  * idService
  --
  nom
}

E "1,n" -- "1,n" S : appartenir
E "0,1" -- "1,1" S : diriger
note bottom
  Contrainte : tout service a un seul chef
end note
@enduml
```

Les cardinalités sont maintenant cohérentes :

- APPARTENIR : un employé appartient à 1 ou plusieurs services, un
  service compte 1 ou plusieurs employés.
- DIRIGER : un employé peut diriger 0 ou 1 service, un service est
  dirigé par exactement 1 employé.

## Exercice final

Vous recevez le cahier des charges suivant pour une plateforme de
covoiturage. Appliquez la démarche complète en six étapes, produisez
le MCD, puis utilisez la grille de qualité pour auto-évaluer votre
travail. Listez les questions que vous poseriez au métier avant de
valider définitivement le modèle.

"Notre plateforme met en relation conducteurs et passagers pour des
trajets en voiture. Un utilisateur peut être tantôt conducteur,
tantôt passager. Pour proposer un trajet, le conducteur saisit le
point de départ, le point d'arrivée, la date, l'heure de départ, le
nombre de places offertes et le prix par place. Les passagers
réservent les places disponibles. Une fois le trajet effectué,
conducteur et passagers peuvent se laisser des évaluations
mutuelles (note sur 5 et commentaire). Nous gardons trace de toutes
les communications via la messagerie interne entre utilisateurs
(expéditeur, destinataire, date, contenu)."

### Correction exercice final {collapsible="true"}

**Étape 1 (dictionnaire condensé)** : utilisateur (nom, prénom,
email, téléphone), trajet (départ, arrivée, date, heure, nbPlaces,
prixPlace), réservation, évaluation (note, commentaire), message
(date, contenu).

**Étape 2 (entités)** : UTILISATEUR, TRAJET, MESSAGE. La
réservation et l'évaluation seront probablement des associations
porteuses de propriétés.

**Étape 3 (associations)** :

- PROPOSER entre UTILISATEUR (conducteur) et TRAJET
- RESERVER entre UTILISATEUR (passager) et TRAJET
- EVALUER entre UTILISATEUR et UTILISATEUR (réflexive)
- ENVOYER entre UTILISATEUR et MESSAGE
- DESTINER entre MESSAGE et UTILISATEUR

**Étape 4 (cardinalités)** : voir le schéma.

**Étape 5 (règles)** : la règle "un utilisateur peut être
conducteur ou passager" est implicite (pas de spécialisation
exclusive). L'association EVALUER est réflexive mais devra
distinguer évaluateur et évalué.

**Étape 6 (revue)** : le MCD est complexe, mérite plusieurs
itérations.

```plantuml
@startuml
hide circle

entity "UTILISATEUR" as U {
  * idUtilisateur
  --
  nom
  prenom
  email
  telephone
}

entity "TRAJET" as T {
  * idTrajet
  --
  pointDepart
  pointArrivee
  dateTrajet
  heureDepart
  nbPlaces
  prixPlace
}

entity "MESSAGE" as M {
  * idMessage
  --
  dateMessage
  contenu
}

U "1,1" -- "0,n" T : proposer

U "0,n" -- "0,n" T : reserver
note on link
  Pas de propriété portée :
  une réservation = un fait simple
end note

U "0,n" -- "0,n" U : evaluer
note on link
  Propriétés portées :
  note (1 à 5)
  commentaire
  dateEvaluation
end note

U "1,1" -- "0,n" M : envoyer
U "1,1" -- "0,n" M : recevoir
@enduml
```

**Questions à poser au métier (issues de la grille de qualité)** :

1. Un utilisateur peut-il proposer plusieurs trajets simultanés ?
   (cardinalité de PROPOSER côté utilisateur)
2. Le prix par place est-il fixe ou peut-il varier (négocié) ? Si
   variable, c'est une propriété de la réservation, pas du trajet.
3. L'évaluation est-elle obligatoire après chaque trajet ou
   facultative ?
4. Une évaluation se fait-elle dans le cadre d'un trajet précis ?
   Si oui, EVALUER devrait être ternaire : (évaluateur, évalué,
   trajet). Probable.
5. La messagerie est-elle liée à un trajet ou indépendante ? Si
   liée, ENVOYER doit inclure une référence au trajet.
6. Un utilisateur peut-il s'évaluer lui-même ? (cardinalité à
   verrouiller au niveau applicatif)
7. Combien de places maximum un passager peut-il réserver sur un
   trajet ? Faut-il une propriété portée `nbPlacesReservees` ?

Ces questions illustrent la dernière étape : un bon MCD ne masque
pas ses zones d'ombre, il les expose pour décision.

## Conclusion de la partie

Vous disposez maintenant d'une démarche structurée et d'une grille de
qualité pour produire des MCD professionnels. Vous savez analyser un
cahier des charges, identifier entités et associations, poser des
cardinalités justifiées, valider la cohérence du résultat et solliciter
le métier sur les zones d'ombre. Ces compétences vous distinguent
d'un concepteur amateur qui dessine sans méthode.

Toutefois, un MCD reste un objet conceptuel. Tant qu'il n'est pas
traduit en base de données réelle, il ne sert qu'à la communication.
Les modules suivants vous montreront comment transformer
mécaniquement un MCD en MLD (modèle logique), puis en MPD (modèle
physique) exécutable sur un SGBD réel. Mais avant cela, le TP de
synthèse va vous permettre d'appliquer toutes les notions du module
sur un cas complet : la gestion informatique d'une bibliothèque
municipale.

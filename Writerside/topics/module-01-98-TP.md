# TP : Analyser un cahier des charges et identifier les éléments à modéliser

## Introduction

### Contexte du TP

L'association culturelle « Les Amis du Quartier » organise depuis plusieurs années des événements pour ses adhérents : conférences, projections de films, ateliers, sorties culturelles. Jusqu'à présent, la gestion s'est faite à l'aide de plusieurs tableurs partagés sur un service de stockage en ligne, et de quelques carnets papier. Cette organisation devient ingérable. Le président de l'association vous contacte pour étudier l'informatisation de la gestion.

Voici les éléments que vous remettent les responsables au cours de l'entretien initial. L'association compte actuellement environ 350 adhérents. Chaque adhérent a un nom, un prénom, une adresse postale, un téléphone, un email, et une date d'adhésion. La cotisation annuelle est de 25 euros pour un adulte, 15 euros pour un étudiant ou un demandeur d'emploi, et gratuite pour les moins de 16 ans. Une cotisation est valable du 1er septembre au 31 août.

Les événements organisés sont de types variés : conférence, projection, atelier, sortie. Chacun a un titre, une date, une heure de début, une durée prévue, un lieu (qui peut être le local de l'association, une salle municipale, ou un lieu extérieur pour les sorties), et un nombre maximum de participants. Certains événements sont gratuits, d'autres payants, avec un tarif éventuellement différent pour les adhérents et pour les non-adhérents.

Les adhérents s'inscrivent aux événements. Une inscription comporte une date d'inscription, et un statut (inscrit, présent, absent, désinscrit). Pour les événements payants, l'inscription enregistre aussi un montant payé et un mode de paiement (espèces, chèque, virement). Certains événements sont organisés par un ou plusieurs adhérents bénévoles qui prennent le rôle d'animateurs. Un même adhérent peut animer plusieurs événements, et un événement peut avoir un ou plusieurs animateurs.

Le président vous précise enfin que le système devra produire des statistiques régulières : nombre d'adhérents par tranche d'âge, taux de participation aux événements, ventilation des recettes par type d'événement, suivi des cotisations.

### Objectifs du TP

À l'issue de ce TP, vous serez capable de :

- Extraire d'un énoncé textuel les données pertinentes pour la modélisation
- Construire un premier dictionnaire de données minimal sans formalisme MERISE complet
- Distinguer les entités, propriétés, occurrences et clés candidates sur un cas concret
- Justifier vos choix de modélisation auprès d'un commanditaire non technique
- Identifier ce qui relève de chacun des trois niveaux d'abstraction

### Durée estimée

Ce TP est conçu pour environ 2 heures de travail effectif, en autonomie ou en binôme. Une restitution croisée d'environ 30 minutes peut compléter le travail si le contexte de formation le permet.

### Prérequis techniques

Aucun prérequis logiciel n'est nécessaire. Un éditeur de texte ou un traitement de texte suffit. La maîtrise du vocabulaire vu dans les quatre parties précédentes du module est indispensable. Aucune connaissance préalable de SQL n'est nécessaire pour ce TP.

## Étape 1 : Lecture critique et extraction des données

### 1.1 Lire l'énoncé en mode analytique

Reprenez l'énoncé du contexte et lisez-le une première fois sans rien écrire, juste pour vous imprégner du domaine. Lisez-le ensuite une deuxième fois en surlignant ou en notant systématiquement chaque substantif qui semble désigner soit une donnée à stocker, soit un concept du monde réel sur lequel on stockera des données.

L'objectif de cette lecture analytique est de produire une liste exhaustive de candidats, sans encore décider ce qui sera retenu ou non. À ce stade, mieux vaut surligner trop que pas assez : l'épuration viendra ensuite.

### 1.2 Établir une liste brute des éléments candidats

Sur une feuille ou un document, listez tous les éléments que vous avez relevés. Cette liste doit comprendre à la fois des concepts globaux (adhérent, événement, inscription) et des informations plus fines (nom, prénom, adresse, date d'inscription, montant payé). Ne cherchez pas encore à classer : produisez d'abord la liste brute.

Pour vous donner une idée du volume attendu, votre liste devrait contenir entre 25 et 40 éléments. Si vous en avez moins, vous avez probablement omis des informations. Si vous en avez beaucoup plus, vous avez peut-être inclus des éléments parasites comme des chiffres ponctuels (350 adhérents) qui ne sont pas des données à modéliser.

### 1.3 Détecter les synonymes et homonymes

Parcourez votre liste et identifiez deux problèmes classiques. Premier problème, les synonymes : deux mots différents qui désignent la même chose. L'énoncé parle-t-il à un endroit d'adhérent et ailleurs de membre, ou de participant ? Sont-ce des notions distinctes ou la même chose ?

Deuxième problème, les homonymes : un même mot qui peut désigner des choses différentes selon le contexte. Le mot date apparaît plusieurs fois dans l'énoncé : date d'adhésion, date d'événement, date d'inscription. Ce sont trois informations distinctes qui partagent le même nom générique. Vous devrez les nommer plus précisément.

Produisez en fin d'étape une version épurée de votre liste, dans laquelle chaque élément a un nom unique et désigne une chose unique.

## Étape 2 : Identification des entités principales

### 2.1 Distinguer les concepts des propriétés

Dans votre liste épurée, distinguez maintenant deux catégories. D'un côté, les concepts du monde réel qui méritent probablement le statut d'entité : ils correspondent à des objets ou événements bien délimités, dont vous allez avoir plusieurs occurrences, et qui possèdent eux-mêmes plusieurs propriétés. De l'autre côté, les éléments qui sont vraisemblablement des propriétés rattachables à une entité : ils décrivent une caractéristique d'une entité plutôt qu'un concept autonome.

Présentez votre travail sous forme d'un tableau à deux colonnes : entités candidates à gauche, propriétés candidates à droite.

### 2.2 Attribuer chaque propriété à une ou plusieurs entités

Pour chaque propriété de votre liste, indiquez à quelle entité elle se rattache naturellement. Le nom appartient à l'adhérent, le titre appartient à l'événement, le statut appartient à l'inscription. Certaines propriétés peuvent prêter à discussion : le tarif appartient-il à l'événement, ou bien à l'inscription, sachant qu'il dépend du statut d'adhérent ? Réfléchissez avant de trancher, et notez vos hésitations.

Si une propriété ne se rattache à aucune entité de votre liste, c'est peut-être qu'il manque une entité dans votre analyse. Profitez de cet exercice pour la faire émerger. Inversement, si une entité de votre liste n'a finalement aucune propriété propre, c'est peut-être qu'elle n'est pas une vraie entité mais un simple attribut d'autre chose.

### 2.3 Identifier les clés candidates

Pour chacune de vos entités, listez les clés candidates. Rappelez-vous qu'une clé candidate est une propriété ou un ensemble de propriétés dont la valeur identifie de manière unique chaque occurrence de l'entité. Pour l'adhérent, l'email est-il une clé candidate ? Le couple (nom, prénom) en est-il une ? Argumentez pour chacune.

Si aucune clé candidate naturelle ne se dégage, prévoyez d'ajouter une clé artificielle de type identifiant numérique. Indiquez explicitement votre choix de clé primaire pour chaque entité, ainsi que la justification de ce choix.

## Étape 3 : Premier dictionnaire de données minimal

### 3.1 Mettre en forme un dictionnaire structuré

À partir des étapes précédentes, produisez un dictionnaire de données structuré. Pour cette première approche, sans encore connaître la forme normalisée d'un dictionnaire MERISE, présentez pour chaque propriété :

- Un code mnémonique court (par exemple `nom_adh`, `date_adh`, `tit_evt`)
- Une désignation en clair
- Un type abstrait (chaîne, entier, décimal, date, booléen)
- L'entité à laquelle elle se rattache
- Le caractère obligatoire ou facultatif
- Une remarque éventuelle (règle de gestion, domaine de valeurs)

L'objectif est de produire un document qui pourrait être présenté tel quel à l'équipe technique pour démarrer la modélisation. Au moins 25 propriétés doivent figurer dans votre dictionnaire.

### 3.2 Documenter les règles de gestion repérées

Au-delà des données elles-mêmes, l'énoncé contient plusieurs règles de gestion qu'il faut documenter explicitement. Par exemple, la cotisation annuelle dépend du statut de l'adhérent ; un événement a un nombre maximum d'inscrits ; un événement gratuit n'a pas de montant payé. Listez ces règles dans une section dédiée de votre document.

Ces règles ne seront pas modélisées au sens strict, mais elles guideront les choix de modélisation et seront implémentées plus tard sous forme de contraintes ou de logique applicative. Les omettre à ce stade serait une erreur classique.

## Étape 4 : Argumentation à destination du commanditaire

### 4.1 Rédiger une note de synthèse

Rédigez une note d'environ une page à destination du président de l'association. Cette note doit présenter :

- Les principales entités que vous avez identifiées et pourquoi
- Les bénéfices concrets que l'association tirera de cette structuration (par rapport à la gestion par tableurs)
- Les choix que vous proposez sur les points ambigus (rôle d'animateur, gestion des cotisations, tarification)
- Les questions complémentaires que vous souhaitez poser au commanditaire avant d'aller plus loin

Le ton doit être clair, sans jargon technique inutile, et illustré d'exemples concrets. Rappelez-vous : votre interlocuteur n'est pas informaticien.

### 4.2 Identifier le périmètre des niveaux d'abstraction

Dans cette même note ou dans un document annexe, indiquez explicitement pour chacun des éléments suivants à quel niveau d'abstraction il appartient (conceptuel, logique, physique).

- L'identification de l'entité ADHERENT et de ses propriétés
- Le choix d'utiliser un identifiant auto-incrémenté plutôt que l'email comme clé primaire
- Le choix du type VARCHAR(100) pour l'email
- La règle métier sur les tarifs différenciés
- La création d'une table de jonction entre ADHERENT et EVENEMENT pour gérer les inscriptions
- L'indexation des dates d'événement pour accélérer les requêtes statistiques

Cet exercice vous oblige à manipuler concrètement la grille des trois niveaux sur des décisions de modélisation réelles.

## Correction du TP {collapsible="true"}

Cette correction propose un canevas de réponse complet. Votre travail peut s'en écarter sur de nombreux points sans être incorrect, à condition que vos choix soient argumentés.

### Liste brute attendue

Une liste brute épurée des éléments à modéliser pourrait ressembler à ceci. On distingue déjà les concepts (en majuscules) et les propriétés.

```text
ADHERENT (nom, prenom, adresse, telephone, email, date_adhesion,
          date_naissance, statut_tarifaire, etudiant, demandeur_emploi)
COTISATION (montant, periode_debut, periode_fin, mode_paiement,
            date_paiement)
EVENEMENT (titre, type, date, heure_debut, duree, lieu,
           nombre_max_inscrits, payant, tarif_adherent, tarif_non_adherent)
INSCRIPTION (date_inscription, statut, montant_paye, mode_paiement)
ANIMATION (date_animation, role)
```

### Entités principales identifiées

Quatre entités principales se dégagent clairement de l'énoncé.

ADHERENT, qui regroupe les informations sur les membres de l'association.

EVENEMENT, qui regroupe les informations sur les manifestations organisées.

INSCRIPTION, qui matérialise le lien entre un adhérent et un événement avec des propriétés propres (date, statut, montant payé).

COTISATION, qui matérialise le paiement annuel de l'adhésion par un adhérent. Cette entité n'est pas évidente au premier abord : on pourrait être tenté de la traiter comme une simple propriété d'ADHERENT. Mais le fait qu'elle ait sa propre date, son propre montant variable selon les années, son propre mode de paiement, justifie de la traiter comme une entité distincte. Cela permettra d'historiser les cotisations année après année.

Une cinquième entité, ANIMATION, est utile pour modéliser le fait qu'un adhérent peut animer un événement. C'est une association entre ADHERENT et EVENEMENT, distincte de INSCRIPTION qui traite la participation.

### Tableau entités-propriétés (extrait)

```text
ADHERENT
    id_adherent (PK artificielle)
    nom (chaine, obligatoire)
    prenom (chaine, obligatoire)
    adresse (chaine, obligatoire)
    telephone (chaine, facultatif)
    email (chaine, obligatoire, unique)
    date_adhesion (date, obligatoire)
    date_naissance (date, obligatoire)
    categorie_tarifaire (code parmi adulte, etudiant, demandeur_emploi, mineur)

EVENEMENT
    id_evenement (PK artificielle)
    titre (chaine, obligatoire)
    type (code parmi conference, projection, atelier, sortie)
    date_evenement (date, obligatoire)
    heure_debut (heure, obligatoire)
    duree_prevue (duree en minutes, obligatoire)
    lieu (chaine, obligatoire)
    nombre_max_inscrits (entier positif, obligatoire)
    est_payant (booleen, obligatoire)
    tarif_adherent (decimal, conditionnel selon est_payant)
    tarif_non_adherent (decimal, conditionnel selon est_payant)

INSCRIPTION
    id_adherent (FK)
    id_evenement (FK)
    date_inscription (date, obligatoire)
    statut (code parmi inscrit, present, absent, desinscrit)
    montant_paye (decimal, facultatif si gratuit)
    mode_paiement (code parmi especes, cheque, virement, facultatif si gratuit)

COTISATION
    id_cotisation (PK artificielle) ou (id_adherent, annee_periode)
    id_adherent (FK)
    annee_debut_periode (entier, par ex. 2024 pour 2024-2025)
    montant (decimal, obligatoire)
    date_paiement (date, obligatoire)
    mode_paiement (code, obligatoire)

ANIMATION
    id_adherent (FK)
    id_evenement (FK)
    role (chaine ou code, facultatif)
```

### Clés candidates et choix des clés primaires

ADHERENT : clé candidate naturelle email (unique), clé candidate artificielle id_adherent. Choix retenu : id_adherent (artificielle), pour les raisons habituelles de performance et de stabilité. L'email reste contrainte d'unicité.

EVENEMENT : aucune clé candidate naturelle solide. Le couple (titre, date) pourrait sembler unique mais rien n'empêche deux événements identiques le même jour à des lieux différents. Choix retenu : id_evenement artificielle obligatoire.

INSCRIPTION : clé primaire composée (id_adherent, id_evenement), qui exprime qu'un adhérent ne peut s'inscrire qu'une seule fois à un même événement.

COTISATION : clé primaire composée (id_adherent, annee_debut_periode), qui exprime qu'un adhérent paie au plus une cotisation par année. Alternativement, une PK artificielle id_cotisation est acceptable.

ANIMATION : clé primaire composée (id_adherent, id_evenement).

### Règles de gestion repérées

```text
RG1 : La categorie tarifaire de l adherent est determinee par son age
      et son statut professionnel a la date de cotisation.
RG2 : Cotisation : 25 euros adulte, 15 euros etudiant ou demandeur,
      0 euro pour les moins de 16 ans.
RG3 : Une cotisation est valable du 1er septembre au 31 aout.
RG4 : Un adherent ne peut s inscrire qu une seule fois a un meme evenement.
RG5 : Le nombre d inscriptions a un evenement ne peut depasser
      le nombre_max_inscrits.
RG6 : Pour un evenement payant, le montant paye depend du fait que
      l inscrit est adherent ou non.
RG7 : Pour un evenement gratuit, montant_paye et mode_paiement
      sont vides.
RG8 : Le statut d une inscription evolue dans le temps :
      inscrit puis present ou absent apres l evenement.
```

### Schéma global synthétique

```mermaid
classDiagram
    class ADHERENT {
        +id_adherent
        nom, prenom, adresse
        telephone, email
        date_adhesion
        date_naissance
        categorie_tarifaire
    }
    class EVENEMENT {
        +id_evenement
        titre, type
        date_evenement, heure_debut
        duree_prevue, lieu
        nombre_max_inscrits
        est_payant
        tarif_adherent, tarif_non_adherent
    }
    class INSCRIPTION {
        date_inscription
        statut
        montant_paye
        mode_paiement
    }
    class COTISATION {
        annee_debut_periode
        montant
        date_paiement
        mode_paiement
    }
    class ANIMATION {
        role
    }
    ADHERENT "1" -- "0..*" INSCRIPTION
    EVENEMENT "1" -- "0..*" INSCRIPTION
    ADHERENT "1" -- "0..*" COTISATION
    ADHERENT "1" -- "0..*" ANIMATION
    EVENEMENT "1" -- "0..*" ANIMATION
```

### Identification des niveaux d'abstraction

L'identification de l'entité ADHERENT et de ses propriétés relève du niveau conceptuel. C'est l'analyse du métier, indépendante de toute technologie.

Le choix d'utiliser un identifiant auto-incrémenté plutôt que l'email comme clé primaire relève du niveau logique. On y formalise les choix d'implémentation dans le modèle relationnel, sans encore choisir un SGBD précis.

Le choix du type VARCHAR(100) pour l'email relève du niveau physique. C'est un détail technique qui dépend du SGBD cible (la limite peut différer entre MySQL et PostgreSQL).

La règle métier sur les tarifs différenciés relève du niveau conceptuel. C'est une règle de gestion du métier qui sera ensuite traduite en contraintes au niveau logique et physique.

La création d'une table de jonction entre ADHERENT et EVENEMENT pour gérer les inscriptions relève du niveau logique. La table de jonction est un mécanisme propre au modèle relationnel ; au niveau conceptuel, on parlait simplement d'association porteuse de propriétés.

L'indexation des dates d'événement pour accélérer les requêtes statistiques relève du niveau physique. C'est une décision d'optimisation propre à un SGBD donné, qui n'a pas de pertinence au niveau logique ou conceptuel.

### Note de synthèse type à destination du président

Monsieur le Président,

Suite à notre entretien sur l'informatisation de la gestion de l'association, je vous présente les premiers éléments d'analyse.

Cinq concepts structurent votre activité et seront représentés dans la future application : les adhérents, les événements, les inscriptions des adhérents aux événements, les cotisations annuelles, et les animations bénévoles. Cette séparation, qui peut paraître théorique, est en réalité la clé des bénéfices attendus.

En séparant les adhérents des inscriptions, chaque adhérent n'existera qu'une seule fois dans le système. Modifier son adresse sera une opération unique, contrairement à votre situation actuelle où l'information est dupliquée dans plusieurs tableurs. Le suivi de la cotisation année par année sera également possible, ce qui vous permettra d'identifier facilement les adhérents en retard ou non renouvelés.

En séparant les événements de leurs inscriptions, vous pourrez à tout moment connaître la liste des participants d'un événement, le taux de remplissage, les recettes générées, sans manipulation manuelle. Les statistiques que vous avez évoquées (participation par tranche d'âge, ventilation des recettes) deviendront disponibles automatiquement.

Quelques choix méritent votre arbitrage. Premièrement, la gestion des animateurs : faut-il leur attribuer un statut particulier dans l'association, ou simplement les enregistrer comme adhérents jouant occasionnellement ce rôle ? Deuxièmement, la tarification : la règle actuelle (25 / 15 / 0 euros) est-elle susceptible d'évoluer avec d'autres catégories ? Troisièmement, l'historisation : souhaitez-vous conserver les données des adhérents qui ne renouvellent pas leur cotisation, ou les supprimer après un certain délai ?

Une fois ces points précisés, nous pourrons aborder la phase suivante, qui consiste à formaliser ce schéma sous forme d'un modèle conceptuel détaillé, puis à le traduire dans une base de données opérationnelle.

Je reste à votre disposition pour échanger.

Conclusion. Ce TP vous a fait parcourir, sur un cas réaliste, l'ensemble de la démarche d'analyse préalable à la modélisation MERISE. Vous avez extrait les données d'un énoncé, identifié les entités, distingué entités et propriétés, choisi des clés primaires, repéré des règles de gestion, et communiqué vos choix à un non-technicien. Tous ces réflexes seront mis en pratique dans les modules suivants avec des outils formels (dictionnaire de données structuré, matrice des dépendances fonctionnelles, MCD graphique). Mais le fond du travail, vous l'avez déjà fait.

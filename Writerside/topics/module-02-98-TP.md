# TP : Dictionnaire de données d'une bibliothèque municipale

## Introduction

### Contexte du TP

La mairie de Saint-Florent vient de remporter un appel à projets
régional pour moderniser sa bibliothèque municipale. Le système
informatique actuel, vieux d'une vingtaine d'années, ne répond plus
aux besoins : impossible de gérer les emprunts en ligne, pas de
réservation à distance, pas de statistiques fiables, interface
obsolète pour le personnel. La direction culturelle de la mairie a
mandaté un cabinet de conseil dont vous faites partie pour
reconcevoir l'ensemble du système d'information.

Votre rôle dans le projet consiste à produire le dictionnaire de
données qui servira de base à la modélisation MERISE complète. Le
chef de projet vous a remis un compte-rendu rédigé à partir de
plusieurs entretiens avec la directrice de la bibliothèque, le
responsable du fonds documentaire et deux usagers de longue date.

Le compte-rendu est volontairement rédigé en langage naturel, avec
les imperfections, redondances et imprécisions typiques d'un
document métier. À vous d'en tirer un dictionnaire propre,
exploitable, qui servira de référence pour toute la suite du projet.

### Objectifs du TP

À l'issue de ce TP vous aurez :

- Extrait une liste brute complète à partir d'un document métier
- Résolu les synonymes et homonymes présents dans le texte
- Identifié et écarté les données parasites
- Produit un dictionnaire structuré et épuré
- Rédigé un catalogue des règles de gestion associées

### Durée estimée

Trois heures, en autonomie ou en binôme.

### Prérequis techniques

- Un éditeur de texte ou de tableur (LibreOffice Calc, Excel, ou
  simplement un fichier Markdown)
- Connaissance du formalisme du dictionnaire (parties 1 à 3 du
  module assimilées)

## Énoncé : compte-rendu d'entretiens

Voici le compte-rendu intégral remis par le chef de projet. Lisez-le
attentivement avant de commencer.

> La bibliothèque municipale de Saint-Florent gère une collection
> d'environ 25 000 documents répartis entre des livres, des bandes
> dessinées, des revues, des DVD et des livres audio. Chaque document
> est identifié par une cote unique et possède un titre, un ou
> plusieurs auteurs, un éditeur, une année de publication. Les
> livres et BD ont en plus un ISBN. Les DVD ont une durée. Les revues
> ont un numéro de parution et une date de parution.
>
> Un document existe parfois en plusieurs exemplaires. Chaque
> exemplaire a un numéro d'inventaire unique, un état (neuf, bon,
> usé, à retirer) et une date d'entrée dans le fonds. Quand un
> exemplaire est trop abîmé, il est retiré de la circulation, sa
> date de retrait étant alors enregistrée.
>
> Les usagers de la bibliothèque sont des adhérents qui ont payé
> une cotisation annuelle. Chaque adhérent a un nom, un prénom, une
> date de naissance, une adresse postale complète, un numéro de
> téléphone, une adresse mail, et une date d'adhésion. Les usagers
> mineurs ne peuvent s'inscrire qu'avec l'autorisation d'un parent,
> dont le nom et le téléphone sont alors notés. Pour les
> professionnels travaillant en lien avec la bibliothèque
> (instituteurs, animateurs), une cotisation réduite existe.
>
> Un adhérent peut emprunter jusqu'à cinq documents simultanément,
> pour une durée de trois semaines maximum. Chaque emprunt enregistre
> la date d'emprunt, la date de retour prévue, et la date de retour
> effective quand le document est rapporté. En cas de retard, une
> pénalité de 0,10 euro par jour et par document s'applique. La
> bibliothèque édite chaque mois la liste des retards.
>
> Les adhérents peuvent également réserver des documents actuellement
> empruntés. La réservation enregistre la date de demande, le rang
> dans la file d'attente, et la date de mise à disposition une fois
> le document revenu. Une réservation expire si l'adhérent ne vient
> pas chercher son document dans les sept jours suivant sa mise à
> disposition.
>
> Le personnel de la bibliothèque comprend des bibliothécaires
> (cadres) et des agents (assistants). Chaque membre du personnel a
> un nom, prénom, un matricule, une fonction, et un mail
> professionnel. Les acquisitions de nouveaux documents sont
> décidées par les bibliothécaires, qui les achètent auprès de
> libraires partenaires. Chaque acquisition donne lieu à un bon de
> commande avec une référence, une date, un libraire concerné, et
> les documents commandés avec leur prix unitaire et leur quantité.
>
> La bibliothèque organise par ailleurs des animations
> (lectures publiques, ateliers, rencontres d'auteurs) à dates
> régulières. Chaque animation a un titre, une description, une
> date, un horaire, une salle, un nombre maximum de participants et
> un animateur principal qui est généralement un bibliothécaire.
> Les adhérents peuvent s'inscrire à ces animations dans la limite
> des places disponibles.

## Étape 1 : Lecture active et surlignage

### 1.1 Premier parcours

Lisez intégralement le compte-rendu une première fois sans rien
noter. Cherchez à comprendre le périmètre global et les grands
acteurs du système (qui fait quoi, sur quels objets).

### 1.2 Surlignage systématique

Reprenez le texte phrase par phrase. Identifiez avec un code
couleur :

- Les **entités probables** (objets ou personnes manipulés par le
  système)
- Les **propriétés** (caractéristiques de ces entités)
- Les **règles de gestion** (contraintes, formules de calcul)

À ce stade, n'éliminez rien et ne tranchez pas les ambiguïtés.
Notez juste tout ce qui ressemble à de l'information manipulable.

## Étape 2 : Production de la liste brute

### 2.1 Extraction tabulaire

Construisez un tableau de quatre colonnes : terme extrait, mention
dans le texte, catégorie supposée (entité, propriété, règle), note.
Reportez-y tous les éléments surlignés à l'étape précédente, dans
l'ordre où vous les avez rencontrés.

Vous devriez aboutir à une cinquantaine d'entrées brutes. Ne vous
inquiétez pas du volume : c'est attendu à ce stade.

### 2.2 Identification des règles de gestion

Mettez de côté toutes les phrases qui expriment des contraintes ou
des formules. Vous les retrouverez ainsi à l'étape 4 lorsque vous
construirez le catalogue des règles.

## Étape 3 : Détection des synonymes, homonymes et parasites

### 3.1 Repérage des synonymes

Parcourez votre liste brute et regroupez les termes qui semblent
désigner la même réalité. Le compte-rendu contient plusieurs cas
explicites. À titre d'exemple, "usager" et "adhérent" méritent d'être
examinés ensemble.

### 3.2 Repérage des homonymes potentiels

Cherchez les termes qui pourraient avoir plusieurs significations.
Le mot "date" apparaît dans une dizaine de contextes différents.
Toutes ces dates sont-elles bien des données distinctes ? La
réponse est ici positive, mais l'exercice de la question est
essentiel.

### 3.3 Élimination des parasites

Identifiez les éléments du texte qui ressemblent à des données mais
n'en sont pas : nombres mentionnés dans des règles ("25 000",
"cinq", "trois semaines"), descriptions du contexte général,
références qualitatives.

## Étape 4 : Construction du dictionnaire structuré

### 4.1 Choix des conventions

Avant de remplir, fixez votre convention de nommage :

- Snake_case en minuscules
- Suffixe par entité d'appartenance (`_doc`, `_exp`, `_adh`, `_emp`,
  `_resv`, `_pers`, `_anim`, etc.)
- Longueur maximale raisonnable (idéalement 20 caractères)

### 4.2 Remplissage du tableau

Pour chaque donnée retenue, complétez les six colonnes : code,
désignation, type, taille, nature, observations. Une entrée par
ligne. Soyez rigoureux sur la cohérence du vocabulaire et des
formats.

### 4.3 Catalogue des règles de gestion

En annexe du dictionnaire, dressez la liste numérotée des règles de
gestion identifiées. Chaque règle commence par un identifiant
(RG-01, RG-02, etc.), une formulation claire, et la mention des
données concernées.

## Étape 5 : Épuration et finalisation

### 5.1 Vérification des doublons résiduels

Relisez votre dictionnaire en cherchant les doublons subtils qui
auraient pu échapper aux étapes précédentes.

### 5.2 Traitement final des données calculées

Pour chaque donnée calculée, tranchez explicitement : conservée ou
écartée ? Si conservée, justifiez en observations. Si écartée,
assurez-vous que la règle de calcul figure bien dans le catalogue.

### 5.3 Validation par auto-relecture

Imaginez que vous transmettiez votre dictionnaire à un développeur
qui n'a pas assisté aux entretiens. Comprendra-t-il chaque entrée
sans poser de question ? Si un doute subsiste sur une entrée,
enrichissez les observations.

## Correction du TP {collapsible="true"}

Voici une correction de référence. La vôtre peut différer sur
certains choix de découpage ou de nommage : ce qui compte est la
cohérence interne et la rigueur méthodologique.

### Liste brute extraite (résumé)

Une cinquantaine de termes apparaissent dans le compte-rendu. Parmi
les plus notables : document, livre, BD, revue, DVD, livre audio,
cote, titre, auteur, éditeur, année, ISBN, durée, numéro de
parution, exemplaire, numéro d'inventaire, état, date d'entrée,
date de retrait, usager, adhérent, cotisation, nom, prénom, date de
naissance, adresse, téléphone, mail, date d'adhésion, parent,
professionnel, cotisation réduite, emprunt, date d'emprunt, date de
retour prévue, date de retour effective, pénalité, réservation, date
de demande, rang, date de mise à disposition, personnel,
bibliothécaire, agent, matricule, fonction, mail professionnel,
acquisition, bon de commande, libraire, prix unitaire, quantité,
animation, salle, animateur principal, nombre maximum de
participants.

### Synonymes et homonymes traités

- **Usager / adhérent** → synonymes. Nom canonique retenu :
  **adhérent**.
- **Document / livre / BD / revue / DVD / livre audio** → "document"
  est le terme générique, les autres sont des **types de document**.
  Pas de fusion, mais une typologie à introduire (attribut ou
  héritage selon la modélisation finale).
- **Personnel / bibliothécaire / agent** → personnel est le terme
  générique, bibliothécaire et agent sont des fonctions. Modélisable
  par un attribut "fonction" ou par héritage.
- **Mail / mail professionnel** → désignent deux mails distincts
  pour des entités distinctes (adhérent et personnel), donc pas
  synonymes mais à coder distinctement.
- **Date** sous toutes ses formes → ne pas confondre, ce sont des
  données distinctes (date d'adhésion, date d'emprunt, date de
  retour, etc.).

### Données parasites écartées

- "25 000" (nombre indicatif de documents)
- "cinq" (limite d'emprunts, devient une règle de gestion)
- "trois semaines" (durée d'emprunt, règle de gestion)
- "0,10 euro" (taux de pénalité, règle de gestion)
- "sept jours" (durée de mise à disposition, règle de gestion)

### Dictionnaire final structuré

**Entité Document**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| cote_doc | Cote du document | Alphanumérique | 20 | Élémentaire | Identifiant unique |
| titre_doc | Titre du document | Alphanumérique | 200 | Signalétique | Obligatoire |
| type_doc | Type de document | Alphanumérique | 20 | Signalétique | Valeurs : livre, BD, revue, DVD, audio |
| editeur_doc | Éditeur du document | Alphanumérique | 100 | Signalétique | - |
| annee_pub_doc | Année de publication | Numérique | 4 | Signalétique | - |
| isbn_doc | ISBN du document | Alphanumérique | 13 | Signalétique | Pour livres et BD uniquement |
| duree_doc | Durée du document | Numérique | 4 | Signalétique | En minutes, pour DVD et audio |
| num_parution_doc | Numéro de parution | Numérique | 5 | Signalétique | Pour revues uniquement |
| dat_parution_doc | Date de parution | Date | - | Signalétique | Pour revues uniquement |

**Entité Auteur**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| nom_aut | Nom de l'auteur | Alphanumérique | 100 | Signalétique | - |

Note : un document peut avoir plusieurs auteurs, l'association sera
modélisée au MCD.

**Entité Exemplaire**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_inv_exp | Numéro d'inventaire | Alphanumérique | 15 | Élémentaire | Identifiant unique |
| etat_exp | État de l'exemplaire | Alphanumérique | 15 | Situation | Valeurs : neuf, bon, usé, à retirer |
| dat_entree_exp | Date d'entrée au fonds | Date | - | Mouvement | - |
| dat_retrait_exp | Date de retrait | Date | - | Mouvement | Optionnelle, voir RG-05 |

**Entité Adhérent**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_adh | Numéro d'adhérent | Numérique | 8 | Élémentaire | Identifiant unique |
| nom_adh | Nom de l'adhérent | Alphanumérique | 50 | Signalétique | Obligatoire |
| prenom_adh | Prénom de l'adhérent | Alphanumérique | 50 | Signalétique | Obligatoire |
| dat_naiss_adh | Date de naissance | Date | - | Signalétique | Voir RG-01 |
| num_rue_adh | Numéro de rue | Alphanumérique | 10 | Élémentaire | - |
| rue_adh | Rue | Alphanumérique | 100 | Élémentaire | - |
| cp_adh | Code postal | Alphanumérique | 5 | Élémentaire | - |
| ville_adh | Ville | Alphanumérique | 50 | Élémentaire | - |
| tel_adh | Téléphone | Alphanumérique | 15 | Signalétique | - |
| mail_adh | Adresse mail | Alphanumérique | 100 | Signalétique | Unique |
| dat_adh | Date d'adhésion | Date | - | Mouvement | - |
| type_adh | Type d'adhérent | Alphanumérique | 15 | Signalétique | Valeurs : standard, mineur, professionnel |
| nom_parent | Nom du parent | Alphanumérique | 50 | Signalétique | Obligatoire si mineur, voir RG-02 |
| tel_parent | Téléphone du parent | Alphanumérique | 15 | Signalétique | Obligatoire si mineur |

**Entité Emprunt**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_emp | Numéro d'emprunt | Numérique | 10 | Élémentaire | Identifiant unique |
| dat_emp | Date d'emprunt | Date | - | Mouvement | - |
| dat_ret_prev_emp | Date de retour prévue | Date | - | Mouvement | Voir RG-03 |
| dat_ret_eff_emp | Date de retour effective | Date | - | Mouvement | Optionnelle |

**Entité Réservation**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_resv | Numéro de réservation | Numérique | 10 | Élémentaire | Identifiant unique |
| dat_dem_resv | Date de demande | Date | - | Mouvement | - |
| rang_resv | Rang dans la file | Numérique | 3 | Situation | - |
| dat_dispo_resv | Date de mise à disposition | Date | - | Mouvement | Optionnelle, voir RG-06 |

**Entité Personnel**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| mat_pers | Matricule du personnel | Alphanumérique | 10 | Élémentaire | Identifiant unique |
| nom_pers | Nom du personnel | Alphanumérique | 50 | Signalétique | - |
| prenom_pers | Prénom du personnel | Alphanumérique | 50 | Signalétique | - |
| fonction_pers | Fonction | Alphanumérique | 30 | Signalétique | Valeurs : bibliothécaire, agent |
| mail_pro_pers | Mail professionnel | Alphanumérique | 100 | Signalétique | - |

**Entité Acquisition (bon de commande)**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| ref_bc | Référence du bon de commande | Alphanumérique | 15 | Élémentaire | Identifiant unique |
| dat_bc | Date du bon de commande | Date | - | Mouvement | - |
| pu_lig_bc | Prix unitaire ligne | Monétaire | (6,2) | Élémentaire | Par document commandé |
| qte_lig_bc | Quantité ligne | Numérique | 4 | Élémentaire | Par document commandé |

**Entité Libraire**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_lib | Numéro du libraire | Numérique | 6 | Élémentaire | Identifiant unique |
| nom_lib | Nom du libraire | Alphanumérique | 100 | Signalétique | - |

**Entité Animation**

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_anim | Numéro d'animation | Numérique | 8 | Élémentaire | Identifiant unique |
| titre_anim | Titre de l'animation | Alphanumérique | 100 | Signalétique | - |
| desc_anim | Description | Alphanumérique | 500 | Signalétique | - |
| dat_anim | Date de l'animation | Datetime | - | Mouvement | Date et heure combinées |
| salle_anim | Salle | Alphanumérique | 30 | Signalétique | - |
| max_part_anim | Nombre maximum de participants | Numérique | 4 | Élémentaire | Voir RG-07 |

### Catalogue des règles de gestion

- **RG-01** : L'âge d'un adhérent est calculé à partir de
  `dat_naiss_adh` par rapport à la date courante. Non stocké.
- **RG-02** : Si le `type_adh` vaut "mineur", les champs `nom_parent`
  et `tel_parent` sont obligatoires.
- **RG-03** : La `dat_ret_prev_emp` est calculée comme `dat_emp` plus
  21 jours.
- **RG-04** : Un adhérent ne peut avoir plus de cinq emprunts en
  cours simultanément.
- **RG-05** : Un exemplaire dont l'`etat_exp` vaut "à retirer" doit
  voir sa `dat_retrait_exp` renseignée et ne peut plus être emprunté.
- **RG-06** : Une réservation expire et est annulée si l'adhérent
  ne retire pas le document dans les 7 jours suivant
  `dat_dispo_resv`.
- **RG-07** : Le nombre d'inscriptions à une animation ne peut pas
  excéder `max_part_anim`.
- **RG-08** : Une pénalité de 0,10 euro par jour et par document
  s'applique en cas de retard. Calculée à partir de la différence
  entre `dat_ret_eff_emp` et `dat_ret_prev_emp`.

### Diagramme de synthèse des entités identifiées

Pour aider à visualiser la complétude du dictionnaire, voici le
schéma des entités identifiées et de leurs liens implicites :

```mermaid
flowchart TD
    DOC[Document] -->|existe en| EXP[Exemplaire]
    DOC -->|ecrit par| AUT[Auteur]
    ADH[Adherent] -->|effectue| EMP[Emprunt]
    EMP -->|porte sur| EXP
    ADH -->|effectue| RES[Reservation]
    RES -->|porte sur| DOC
    ADH -->|s_inscrit| ANIM[Animation]
    PERS[Personnel] -->|anime| ANIM
    PERS -->|decide| ACQ[Acquisition]
    ACQ -->|aupres de| LIB[Libraire]
    ACQ -->|porte sur| DOC
```

### Bilan du TP

Le dictionnaire final comporte environ 60 entrées réparties sur 10
entités, accompagné de 8 règles de gestion. Ce niveau de détail est
représentatif d'un projet de taille moyenne. Le passage à la matrice
des dépendances fonctionnelles puis au MCD pourra se faire
sereinement, chaque donnée ayant été précisément définie.

Quelques points de vigilance pour la suite :

- La typologie des documents (livre, BD, revue, DVD, audio) avec
  ses attributs spécifiques (ISBN, durée, etc.) appellera une
  réflexion d'héritage au stade du MCD.
- Le cas des adhérents mineurs avec leurs parents est un exemple
  typique de contrainte conditionnelle à gérer.
- La distinction entre Document et Exemplaire est cruciale et
  conditionne tout le reste du modèle.

Si votre dictionnaire diffère du nôtre, ne le considérez pas
nécessairement comme erroné. Vérifiez plutôt qu'il est cohérent,
complet, lisible, et qu'il permettrait de construire un MCD sans
ambiguïté. C'est cela, un dictionnaire utile.

# Structure et épuration du dictionnaire de données

## Introduction

Vous avez collecté vos données, écarté les parasites, résolu les
synonymes et les homonymes. Reste à donner à cet ensemble une forme
exploitable. Une liste de mots sur un coin de page ne vous mènera
nulle part. Il vous faut une structure normalisée, des colonnes
définies, des conventions de remplissage. C'est l'objet de cette
troisième partie.

Pensez au format d'une fiche d'identité. Nom, prénom, date de
naissance, lieu de naissance, nationalité : chaque champ a sa place,
son format, sa raison d'être. Un État qui accepterait des fiches
d'identité en texte libre serait incapable d'identifier ses citoyens.
Un dictionnaire de données qui se contenterait d'une liste de mots
sans structure serait tout aussi inexploitable pour la suite du
projet.

Vous verrez successivement comment structurer chaque entrée de
dictionnaire avec les colonnes indispensables, comment associer
les règles de gestion aux données concernées, et enfin comment
épurer l'ensemble pour produire un livrable propre, prêt à servir
de base aux étapes suivantes.

### Composantes d'une entrée de dictionnaire

Quand vous remplissez un formulaire administratif, chaque case
demande une information précise dans un format précis. Que se
passerait-il si chacun y inscrivait ce qu'il veut comme il veut ?
Le formulaire perdrait toute utilité. Pour le dictionnaire, le même
principe s'applique : chaque entrée doit suivre un gabarit
parfaitement défini.

Une entrée bien formée comporte au minimum six colonnes :

```mermaid
flowchart TD
    A[Entree du dictionnaire] --> B[Code mnemonique]
    A --> C[Designation]
    A --> D[Type]
    A --> E[Taille / Precision]
    A --> F[Nature]
    A --> G[Regles de gestion]
    A --> H[Observations]
```

Le **code mnémonique** est un identifiant court de la donnée, utilisé
en interne dans les schémas et les documents techniques. Il doit être
unique au sein du dictionnaire et sans ambiguïté. Quelques conventions
courantes : tout en minuscules, séparation par underscore, abréviation
explicite. Préférez `dat_naiss_cli` à `dnc` (trop court) et à
`date_de_naissance_du_client` (trop long). L'équilibre entre brièveté
et lisibilité demande un peu de pratique.

La **désignation** est le libellé en clair de la donnée, exprimé dans
le vocabulaire métier validé. C'est ce que verront les utilisateurs et
les rédacteurs de documentation. "Date de naissance du client" est une
bonne désignation ; "DNC" n'en est pas une.

Le **type** précise la nature technique de la donnée. Les principaux
types rencontrés sont : alphanumérique (texte), numérique entier,
numérique décimal, monétaire, date, heure, datetime, booléen. Certains
projets précisent en outre des types spécialisés : code postal,
adresse email, téléphone, URL. Ces sous-types ne sont pas
universellement reconnus mais clarifient le sens.

La **taille** ou **précision** dépend du type. Pour un alphanumérique,
c'est le nombre maximal de caractères. Pour un numérique décimal,
c'est la précision et l'échelle, par exemple (10,2) pour un montant
ayant 10 chiffres au total dont 2 après la virgule. Les types
intrinsèquement de taille fixe (date, booléen) n'ont pas de taille à
préciser.

La **nature** classe la donnée selon son comportement dans le système.
On distingue généralement :

<deflist>
<def title="Élémentaire">
Donnée atomique saisie ou produite directement, non décomposable.
Exemple : nom_client, prix_unitaire.
</def>
<def title="Calculée">
Donnée obtenue par calcul à partir d'autres données du système.
Exemple : montant_total_commande calculé comme somme des lignes.
</def>
<def title="Concaténée">
Donnée résultant de l'assemblage de plusieurs autres. Exemple :
adresse_complete formée du numéro, de la rue, du code postal et de
la ville.
</def>
<def title="Signalétique">
Donnée descriptive et stable d'une entité, peu sujette à variation.
Exemple : nom, prénom, date de naissance d'un client.
</def>
<def title="Situation">
Donnée qui décrit l'état actuel d'une entité, susceptible d'évoluer.
Exemple : statut_commande, disponibilite_produit.
</def>
<def title="Mouvement">
Donnée représentant un événement ou une opération dans le temps.
Exemple : date_commande, montant_versement.
</def>
</deflist>

Cette typologie a une conséquence directe sur la modélisation. Les
données calculées et concaténées sont **généralement écartées** du
dictionnaire final, car elles peuvent être reconstruites à partir
d'autres. Garder le calcul plutôt que le résultat évite les
incohérences. La nature aide aussi à classer mentalement les données
lors du passage au MCD.

Les **observations** rassemblent toute remarque utile : origine de la
donnée, contraintes spéciales, exemples de valeur, références
réglementaires. Cette colonne est libre mais précieuse.

#### Exemple pratique {id="exemple-pratique-5"}

Voici un extrait formellement structuré de dictionnaire pour une
application de gestion de commandes en ligne :

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_cli | Numéro client | Numérique | 6 | Élémentaire | Auto-incrémenté |
| nom_cli | Nom du client | Alphanumérique | 50 | Signalétique | Obligatoire |
| email_cli | Adresse email du client | Alphanumérique | 100 | Signalétique | Unique, format à valider |
| dat_naiss_cli | Date de naissance | Date | - | Signalétique | Optionnelle |
| num_cmd | Numéro de commande | Numérique | 8 | Élémentaire | Auto-incrémenté |
| dat_cmd | Date de commande | Datetime | - | Mouvement | Date système |
| statut_cmd | Statut de la commande | Alphanumérique | 20 | Situation | Valeurs : en attente, validée, livrée, annulée |
| qte_lig | Quantité commandée | Numérique | 4 | Élémentaire | Strictement positive |
| pu_lig | Prix unitaire ligne | Monétaire | (8,2) | Élémentaire | Figé au moment de la commande |
| montant_tot | Montant total commande | Monétaire | (10,2) | Calculée | Somme des lignes |

Notez l'entrée `montant_tot`. Marquée comme **calculée**, elle pourrait
être écartée du dictionnaire final. La décision de la conserver ou non
dépendra du contexte : si la base sert à du reporting fréquent sur
les chiffres d'affaires, on peut choisir de la matérialiser pour la
performance. Sinon, on la laissera être recalculée au vol.

#### Exercice 6

Pour une plateforme de location de voitures, structurez les entrées
de dictionnaire correspondant aux données suivantes, en complétant
toutes les colonnes (code, désignation, type, taille, nature,
observations) :

- Numéro client
- Permis de conduire
- Marque du véhicule
- Kilométrage actuel
- Tarif journalier
- Statut du véhicule (disponible, loué, en maintenance)
- Date de début de location
- Coût total de la location

##### Correction exercice 6 {collapsible="true"}

Proposition de dictionnaire structuré :

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| num_cli | Numéro client | Numérique | 6 | Élémentaire | Identifiant unique, auto-incrémenté |
| permis_cli | Numéro de permis de conduire | Alphanumérique | 15 | Signalétique | Obligatoire, format à valider selon pays |
| marq_vhc | Marque du véhicule | Alphanumérique | 30 | Signalétique | Renault, Peugeot, etc. |
| km_vhc | Kilométrage actuel | Numérique | 7 | Situation | Évolue à chaque retour de location |
| tarif_jr_vhc | Tarif journalier du véhicule | Monétaire | (6,2) | Élémentaire | En euros |
| statut_vhc | Statut du véhicule | Alphanumérique | 15 | Situation | Valeurs : disponible, loué, maintenance |
| dat_deb_loc | Date de début de location | Date | - | Mouvement | Saisie lors de la création |
| cout_tot_loc | Coût total de la location | Monétaire | (8,2) | Calculée | Tarif journalier × nombre de jours |

Points d'attention dans la correction :

- Le kilométrage est classé **situation** plutôt qu'élémentaire car
  il évolue dans le temps. C'est typique d'une donnée d'état.
- Le coût total est **calculé**. Selon les choix de l'équipe, il
  pourra être stocké pour figer le prix au moment de la location, ou
  recalculé au vol. La règle de gestion correspondante doit alors
  apparaître dans la colonne observations.
- Le statut du véhicule est de nature **situation** avec énumération
  contrôlée. Il pourrait justifier la création d'une table de
  référence des statuts au stade du MLD.

### Règles de gestion et données calculées

Imaginons que vous lisiez la fiche technique d'un médicament. Vous y
trouvez la composition, mais aussi les contre-indications, les
posologies, les interactions. Sans ces règles, la composition seule
serait dangereuse. Pour les données métier, c'est pareil : connaître
leur format ne suffit pas, encore faut-il connaître les **règles** qui
s'appliquent à elles.

Une **règle de gestion** est une contrainte ou une logique métier
attachée à une ou plusieurs données. Elle exprime ce qui est permis,
interdit, obligatoire ou calculé dans l'usage des données. Quelques
exemples typiques :

- "L'âge minimum d'un client pour ouvrir un compte est de 18 ans"
- "Une commande ne peut pas être annulée plus de 24 heures après
  son passage"
- "Le montant total d'une commande est la somme des lignes plus
  les frais de port"
- "Un produit en rupture de stock ne peut pas être ajouté à une
  commande"

Ces règles ne sont pas elles-mêmes des données, mais elles
**conditionnent les données**. Elles influencent l'implémentation
(contraintes CHECK en base, validations applicatives), le MCD
(cardinalités, contraintes d'intégrité), et la documentation.

Le dictionnaire conserve une référence à chaque règle de gestion
applicable à une donnée. Plusieurs approches sont possibles :

1. **Référence par numéro** : les règles sont numérotées dans un
   document à part, et la colonne observations renvoie au numéro
   correspondant. Lisible et compact.
2. **Description brève en ligne** : la règle est résumée dans la
   colonne observations. Pratique pour les règles simples.
3. **Annexe dédiée** : un document séparé liste toutes les règles,
   chacune référencée depuis le dictionnaire. Recommandé pour les
   projets complexes.

```mermaid
flowchart LR
    A[Dictionnaire] -->|Reference| B[Catalogue des regles]
    B --> C[Implementation BD]
    B --> D[Validations applicatives]
    B --> E[Tests fonctionnels]
```

Concernant les **données calculées**, vous avez vu qu'elles sont
généralement écartées du dictionnaire final, mais leur règle de
calcul, elle, doit absolument être tracée. C'est là toute la
différence : on écarte la donnée stockée redondante, on conserve la
règle qui permet de la reconstruire. La règle survit, la donnée
disparaît au profit de son calcul à la volée.

Trois critères principaux guident la décision de stocker ou non une
donnée calculée :

- **Coût de calcul** : si le calcul est lourd et frequent, on peut
  stocker le résultat
- **Stabilité** : si les données sources peuvent changer et que l'on
  veut figer la valeur (prix au moment de la commande), on stocke
- **Cohérence** : si une donnée stockée risque de diverger des données
  sources, on préfère le calcul à la volée

#### Exemple pratique {id="exemple-pratique-6"}

Reprenons un extrait de dictionnaire avec règles de gestion
référencées :

| Code | Désignation | Type | Nature | Observations |
|------|-------------|------|--------|--------------|
| age_cli | Âge du client | Numérique | Calculée | Voir RG-01 |
| montant_tot_cmd | Montant total commande | Monétaire | Calculée | Voir RG-02 |
| statut_cmd | Statut de la commande | Alphanumérique | Situation | Voir RG-03 |

Et le catalogue des règles correspondant :

- **RG-01** : L'âge du client est calculé à partir de la date de
  naissance par rapport à la date courante. Non stocké en base,
  calculé à l'affichage.

- **RG-02** : Le montant total d'une commande est égal à la somme
  des prix unitaires multipliés par les quantités de chaque ligne,
  augmentée des frais de port. Stocké en base pour figer la valeur
  au moment de la validation de la commande.

- **RG-03** : Le statut d'une commande suit le cycle de vie :
  Brouillon → Validée → Préparation → Expédiée → Livrée. Une
  commande peut être Annulée depuis Brouillon ou Validée. Aucune
  régression de statut autorisée.

#### Exercice 7

Pour une application de réservation de salles de réunion, identifiez
au moins quatre règles de gestion à associer aux données suivantes,
et indiquez pour chaque règle quelle donnée elle concerne :

- num_resv (numéro de réservation)
- dat_deb_resv (date de début)
- dat_fin_resv (date de fin)
- nb_pers_resv (nombre de personnes)
- num_salle (identifiant de la salle)
- statut_resv (statut de la réservation)

##### Correction exercice 7 {collapsible="true"}

Plusieurs règles de gestion légitimes peuvent être proposées :

**RG-A** (concerne dat_deb_resv et dat_fin_resv) : la date de fin
d'une réservation doit être strictement postérieure à la date de
début. Une réservation de durée nulle ou négative est interdite.

**RG-B** (concerne dat_deb_resv) : une réservation ne peut être
créée que pour un créneau futur. Toute date de début antérieure à
la date courante est refusée.

**RG-C** (concerne num_salle, dat_deb_resv, dat_fin_resv) : deux
réservations sur la même salle ne peuvent pas se chevaucher
temporellement. La règle implique une vérification croisée.

**RG-D** (concerne nb_pers_resv et num_salle) : le nombre de
personnes d'une réservation ne peut pas excéder la capacité maximale
de la salle réservée. La donnée capacité doit donc également exister
en dictionnaire pour rendre cette règle applicable.

**RG-E** (concerne statut_resv) : le statut suit le cycle Prévue →
Confirmée → Honorée ou Prévue → Annulée. Aucune autre transition
n'est autorisée.

Notez qu'une règle peut faire intervenir plusieurs données (RG-C,
RG-D) ou même introduire la nécessité d'une nouvelle donnée non
prévue initialement (RG-D introduit la capacité de salle). Le travail
sur les règles enrichit donc le dictionnaire de façon récursive.

### Épuration du dictionnaire

Vous arrivez en fin de parcours. Votre dictionnaire est rempli, mais
sans doute imparfait : des doublons subsistent, des libellés ne
respectent pas les conventions, certaines données calculées encombrent
le tableau. L'épuration est l'étape finale qui transforme un brouillon
en livrable.

L'épuration se déroule en quatre passes successives :

```mermaid
flowchart TD
    A[Dictionnaire brut] --> B[Passe 1: doublons<br/>et synonymes]
    B --> C[Passe 2: donnees<br/>calculees et concatenees]
    C --> D[Passe 3: normalisation<br/>des libelles]
    D --> E[Passe 4: validation<br/>par les pairs]
    E --> F[Dictionnaire final]
```

**Passe 1 : élimination des derniers doublons**. Même après le travail
sur les synonymes vu dans la partie précédente, des doublons subtils
peuvent persister. Une donnée enregistrée sous deux codes différents
(par exemple `nom_cli` et `lib_cli`), des entrées qui se recouvrent
partiellement (`adresse_cli` et `adresse_fact_cli` qui s'avèrent
identiques dans les faits). Une relecture systématique permet de les
détecter.

**Passe 2 : traitement des données calculées et concaténées**. Pour
chaque donnée de nature calculée ou concaténée, on tranche : conserver
ou écarter ? Le critère général est de **conserver la règle de
calcul** dans le catalogue des règles, et d'**écarter la donnée**
elle-même sauf justification explicite (stabilité, performance,
historique). En cas de conservation, la justification est notée en
observations.

**Passe 3 : normalisation des libellés et des codes**. Les codes
mnémoniques doivent respecter une convention unique (par exemple
snake_case, longueur maximale, abréviations standardisées). Les
désignations doivent utiliser un vocabulaire cohérent (toujours "date
de" et jamais alternativement "jour de" ou "moment de"). Cette
uniformisation paraît cosmétique, mais elle facilite considérablement
la lecture et la maintenance.

<note>
Adopter une convention de nommage en début de projet et la suivre
strictement ensuite est plus efficace que d'essayer de choisir "la
meilleure" convention. Toutes ont des défauts, l'important est la
cohérence dans la durée.
</note>

**Passe 4 : validation par les pairs**. Aucun dictionnaire bien fait
n'est le produit d'une seule personne. Une relecture croisée par un
autre analyste ou par un développeur expérimenté révèle souvent des
incohérences invisibles à son auteur. Une présentation au commanditaire
métier confirme par ailleurs que le vocabulaire choisi lui parle.

Le résultat de l'épuration est un document court, propre, sans
ambiguïté, qui tient idéalement sur quelques pages. Si votre
dictionnaire fait dix pages denses, soit le projet est volumineux,
soit l'épuration n'a pas été menée à terme.

#### Exemple pratique {id="exemple-pratique-7"}

Voici un avant/après illustrant les quatre passes sur un mini-extrait :

**Avant épuration** :

| Code | Désignation | Type | Taille | Nature |
|------|-------------|------|--------|--------|
| NomClient | Nom du Client | Alphanumérique | 50 | Signalétique |
| nom_cl | Nom Client | Texte | 50 | Élémentaire |
| ADR_COMPL | Adresse complète | Alphanumérique | 200 | Concaténée |
| age_client | Age client | Numérique | 3 | Calculée |
| email | Mail du client | Alphanumérique | 100 | Élémentaire |

**Après épuration** :

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| nom_cli | Nom du client | Alphanumérique | 50 | Signalétique | - |
| email_cli | Adresse email du client | Alphanumérique | 100 | Signalétique | Unique |

Détail des actions menées :

- `NomClient` et `nom_cl` étaient des doublons : fusion en `nom_cli`,
  convention snake_case adoptée
- `ADR_COMPL` (concaténée) écartée : sera reconstruite à partir des
  composants num_rue, rue, cp, ville
- `age_client` (calculée) écartée : règle RG-01 conservée pour
  rappeler le calcul à partir de la date de naissance
- `email` renommé en `email_cli` pour respecter la convention de
  suffixation par l'entité d'appartenance

L'extrait passe de 5 entrées à 2 entrées nettes. Tout ce qui a été
retiré n'est pas perdu : les règles de calcul rejoignent le catalogue,
les composants de l'adresse seront listés séparément.

## Exercice final

Vous récupérez le dictionnaire brut suivant produit par un stagiaire
sur un projet de gestion d'un cabinet de kinésithérapie. Réalisez
les quatre passes d'épuration et produisez le dictionnaire final
attendu, en justifiant chaque décision.

| Code | Désignation | Type | Taille | Nature |
|------|-------------|------|--------|--------|
| nom_pat | Nom patient | Alphanumérique | 50 | Signalétique |
| nomPatient | Nom du patient | Texte | 50 | Signalétique |
| prenom_pat | Prénom patient | Alphanumérique | 50 | Signalétique |
| DNAISS | Date Naissance | Date | - | Signalétique |
| age | Âge | Numérique | 3 | Calculée |
| adresse | Adresse | Alphanumérique | 200 | Concaténée |
| num_rue | Numéro de rue | Numérique | 5 | Élémentaire |
| rue | Rue | Alphanumérique | 100 | Élémentaire |
| cp | Code postal | Alphanumérique | 5 | Élémentaire |
| ville | Ville | Alphanumérique | 50 | Élémentaire |
| dat_sce | Date séance | Date | - | Mouvement |
| heure_sce | Heure séance | Heure | - | Mouvement |
| duree | Durée | Numérique | 3 | Élémentaire |
| nbSeances | Nb séances | Numérique | 3 | Calculée |
| montant | Montant | Monétaire | (6,2) | Élémentaire |
| total_paye | Total payé | Monétaire | (8,2) | Calculée |
| kiné | Kiné | Alphanumérique | 50 | Signalétique |
| praticien | Praticien | Alphanumérique | 50 | Signalétique |

### Correction exercice final {collapsible="true"}

Voici l'épuration menée passe par passe.

**Passe 1 — Doublons et synonymes**

- `nom_pat` et `nomPatient` désignent la même donnée → fusion en
  `nom_pat`
- `kiné` et `praticien` semblent désigner le même professionnel →
  fusion en `nom_prat` (nom du praticien, terme plus neutre)

**Passe 2 — Données calculées et concaténées**

- `age` (calculée) → écartée, règle de calcul RG-01 conservée
- `adresse` (concaténée) → écartée, ses composants (num_rue, rue, cp,
  ville) sont déjà présents et suffisent
- `nbSeances` (calculée) → écartée, calculable par comptage des
  séances, règle RG-02 conservée
- `total_paye` (calculée) → écartée si recalculable, ou conservée
  avec justification si l'on souhaite figer le total payé à un
  instant donné. Décision retenue : écartée, calcul à la volée.

**Passe 3 — Normalisation des libellés et codes**

- Convention de codes : snake_case, minuscules, suffixe `_pat`,
  `_prat`, `_sce` selon l'entité d'appartenance
- `DNAISS` → renommé en `dat_naiss_pat`
- `dat_sce`, `heure_sce` → on peut envisager de les fusionner en
  `dat_sce` de type datetime pour simplifier le modèle
- `duree` → renommé en `duree_sce` pour préciser l'appartenance
- `montant` → renommé en `montant_sce`

**Passe 4 — Validation**

Une revue par un collègue ou par le praticien commanditaire serait
réalisée à ce stade. Question typique à poser : "votre logiciel doit-il
mémoriser le tarif appliqué à chaque séance, ou un tarif standard
suffit-il ?". La réponse oriente la conservation ou non du tarif par
séance.

**Dictionnaire final** :

| Code | Désignation | Type | Taille | Nature | Observations |
|------|-------------|------|--------|--------|--------------|
| nom_pat | Nom du patient | Alphanumérique | 50 | Signalétique | - |
| prenom_pat | Prénom du patient | Alphanumérique | 50 | Signalétique | - |
| dat_naiss_pat | Date de naissance du patient | Date | - | Signalétique | Voir RG-01 pour le calcul de l'âge |
| num_rue_pat | Numéro de rue du patient | Numérique | 5 | Élémentaire | - |
| rue_pat | Rue du patient | Alphanumérique | 100 | Élémentaire | - |
| cp_pat | Code postal du patient | Alphanumérique | 5 | Élémentaire | - |
| ville_pat | Ville du patient | Alphanumérique | 50 | Élémentaire | - |
| dat_sce | Date et heure de la séance | Datetime | - | Mouvement | Voir RG-02 pour comptage |
| duree_sce | Durée de la séance en minutes | Numérique | 3 | Élémentaire | - |
| montant_sce | Montant de la séance | Monétaire | (6,2) | Élémentaire | En euros |
| nom_prat | Nom du praticien | Alphanumérique | 50 | Signalétique | - |

Catalogue des règles associées :

- **RG-01** : L'âge du patient est calculé à partir de
  `dat_naiss_pat` par rapport à la date courante. Non stocké.
- **RG-02** : Le nombre total de séances d'un patient est calculé
  par comptage des occurrences dans la table des séances.

Le dictionnaire est passé de 18 entrées hétéroclites à 11 entrées
propres, avec un catalogue de règles distinct. Le projet est prêt
pour les étapes suivantes de MERISE.

## Conclusion de la partie

Vous disposez maintenant de la structure complète d'un dictionnaire
de données professionnel. Vous savez ce que doit contenir chaque
entrée (code, désignation, type, taille, nature, observations),
comment associer les règles de gestion sans les confondre avec les
données elles-mêmes, et comment épurer méthodiquement votre
production avant livraison.

Le module se conclut maintenant par un TP de synthèse : produire de
A à Z le dictionnaire d'une bibliothèque municipale à partir d'un
cahier des charges réaliste. C'est l'occasion d'enchaîner toutes les
techniques apprises et de produire un livrable comme on en attend
dans un contexte professionnel.

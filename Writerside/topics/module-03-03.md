# La matrice et le graphe des dépendances fonctionnelles

## Introduction

Quand votre ensemble de DF dépasse la dizaine, comment garder une vue
d'ensemble claire ? Comment repérer les attributs qui structurent
vraiment votre domaine, et ceux qui ne sont que des dépendants ? Les
listes textuelles montrent vite leurs limites : trop linéaires, elles
ne révèlent pas les motifs visuels qui sautent aux yeux dès qu'on passe
à une représentation tabulaire ou graphique.

Imaginez un tableau de bord d'avion. Le pilote ne lit pas chaque cadran
un par un dans l'ordre ; il scanne l'ensemble en quelques secondes et
repère immédiatement les anomalies. La **matrice des dépendances
fonctionnelles** joue exactement ce rôle pour le concepteur de base de
données : un coup d'œil, et l'on identifie les clés candidates, les
regroupements naturels d'attributs, les futures entités du MCD. Le
**graphe des DF** complète l'outil : il révèle visuellement les
chaînes de transitivité et les structures cachées.

Dans cette partie, vous apprendrez à construire pas à pas une matrice
des DF à partir d'un dictionnaire de données. Vous découvrirez comment
l'interpréter pour identifier les entités potentielles. Vous
construirez ensuite le graphe des DF, alternative visuelle à la
matrice, et apprendrez à repérer les pièges classiques (cycles,
redondances). Ces deux outils sont la passerelle directe vers le MCD
du Module 4.

### Construction de la matrice des dépendances fonctionnelles

Comment représente-t-on visuellement un grand nombre de DF ? L'une des
approches les plus efficaces consiste à les ranger dans un tableau à
double entrée, où chaque cellule indique si tel attribut détermine tel
autre. C'est le principe de la **matrice des DF**.

#### Convention de construction

La convention MERISE est la suivante :

- **En colonnes** : les attributs candidats comme **sources**
  (déterminants)
- **En lignes** : les attributs **dépendants** (buts)
- Dans une cellule (colonne C, ligne L), on coche (X ou 1) si **C → L**

Cela peut sembler contre-intuitif (les sources en colonnes plutôt qu'en
lignes) mais cette convention est largement adoptée dans la
littérature MERISE.

#### Démarche pas à pas

Voici la procédure complète pour construire une matrice :

<procedure>
<step>Lister tous les attributs du dictionnaire de données</step>
<step>Placer ces attributs à la fois en colonnes (sources) et en lignes
(buts)</step>
<step>Pour chaque DF identifiée X → Y, cocher la cellule (colonne X,
ligne Y)</step>
<step>Pour les DF composées (XY → Z), créer une colonne supplémentaire
pour la combinaison XY</step>
<step>Lire la matrice : les colonnes "riches" (beaucoup de croix)
signalent les attributs sources, candidats à être identifiants
d'entités</step>
<step>Regrouper les attributs déterminés par une même source : ils
forment une entité potentielle</step>
</procedure>

#### Exemple pratique {id="exemple-pratique-matrice-1"}

Reprenons l'exemple de la bibliothèque municipale.

Attributs :

- CodeAdherent, NomAdherent, PrenomAdherent, AdresseAdherent
- ISBN, TitreLivre, NomAuteur
- DateEmprunt

DF identifiées :

```
CodeAdherent → NomAdherent, PrenomAdherent, AdresseAdherent
ISBN → TitreLivre, NomAuteur
CodeAdherent, ISBN → DateEmprunt
```

Matrice des DF :

| Buts \ Sources | CodeAdherent | ISBN | CodeAdh + ISBN |
|---|---|---|---|
| CodeAdherent | — | | |
| NomAdherent | X | | |
| PrenomAdherent | X | | |
| AdresseAdherent | X | | |
| ISBN | | — | |
| TitreLivre | | X | |
| NomAuteur | | X | |
| DateEmprunt | | | X |

**Interprétation :**

- La colonne `CodeAdherent` couvre 3 attributs : NomAdherent,
  PrenomAdherent, AdresseAdherent. Ces 4 attributs (avec
  CodeAdherent) forment ensemble une entité candidate : **ADHERENT**.
- La colonne `ISBN` couvre TitreLivre, NomAuteur. Ces 3 attributs
  forment l'entité candidate **LIVRE**.
- La colonne composée `CodeAdherent + ISBN` n'est pas une entité, mais
  une **association** entre ADHERENT et LIVRE, portant la propriété
  DateEmprunt.

```mermaid
graph TB
    subgraph ADHERENT
        A1[CodeAdherent] --> A2[NomAdherent]
        A1 --> A3[PrenomAdherent]
        A1 --> A4[AdresseAdherent]
    end
    subgraph LIVRE
        B1[ISBN] --> B2[TitreLivre]
        B1 --> B3[NomAuteur]
    end
    subgraph EMPRUNT
        C1["CodeAdherent + ISBN"] --> C2[DateEmprunt]
    end
```

#### Identification des entités

Comment repérer une entité dans une matrice ? Suivez cette règle
pratique :

> Une **entité candidate** est un groupe d'attributs déterminés par
> une **même source simple** (une seule colonne).

Et pour les associations :

> Une **association candidate** apparaît lorsqu'une **colonne
> composée** (plusieurs attributs en source) détermine un ou plusieurs
> attributs.

<tip>
La matrice ne fournit qu'une proposition d'entités et d'associations.
Vous devrez ensuite valider sémantiquement ces regroupements lors de
la construction du MCD (Module 4). Un attribut peut "déménager" entre
entités selon le sens métier.
</tip>

#### Exercice 1

Vous travaillez sur une application de gestion d'une salle de sport.
Voici le dictionnaire de données épuré et les DF identifiées.

Attributs :

- `NumAdherent`, `NomAdherent`, `EmailAdherent`, `DateNaissance`
- `CodeAbonnement`, `LibelleAbonnement`, `PrixAbonnement`,
  `DureeAbonnement`
- `NumSeance`, `DateSeance`, `HeureSeance`
- `CodeActivite`, `LibelleActivite`, `Difficulte`
- `NumCoach`, `NomCoach`, `Specialite`
- `DatePresence`

DF identifiées :

```
NumAdherent → NomAdherent, EmailAdherent, DateNaissance,
              CodeAbonnement
CodeAbonnement → LibelleAbonnement, PrixAbonnement,
                 DureeAbonnement
NumSeance → DateSeance, HeureSeance, CodeActivite, NumCoach
CodeActivite → LibelleActivite, Difficulte
NumCoach → NomCoach, Specialite
NumAdherent, NumSeance → DatePresence
```

Construisez la matrice des DF et identifiez les entités candidates.

##### Correction exercice 1 {collapsible="true"}

**Matrice des DF (extrait synthétique) :**

| Buts \ Sources | NumAdh | CodeAbo | NumSeance | CodeActiv | NumCoach | NumAdh + NumSeance |
|---|---|---|---|---|---|---|
| NomAdherent | X | | | | | |
| EmailAdherent | X | | | | | |
| DateNaissance | X | | | | | |
| CodeAbonnement | X | | | | | |
| LibelleAbonnement | | X | | | | |
| PrixAbonnement | | X | | | | |
| DureeAbonnement | | X | | | | |
| DateSeance | | | X | | | |
| HeureSeance | | | X | | | |
| CodeActivite | | | X | | | |
| NumCoach | | | X | | | |
| LibelleActivite | | | | X | | |
| Difficulte | | | | X | | |
| NomCoach | | | | | X | |
| Specialite | | | | | X | |
| DatePresence | | | | | | X |

**Entités candidates identifiées :**

1. **ADHERENT** : NumAdherent, NomAdherent, EmailAdherent,
   DateNaissance
2. **ABONNEMENT** : CodeAbonnement, LibelleAbonnement, PrixAbonnement,
   DureeAbonnement
3. **SEANCE** : NumSeance, DateSeance, HeureSeance
4. **ACTIVITE** : CodeActivite, LibelleActivite, Difficulte
5. **COACH** : NumCoach, NomCoach, Specialite

**Association candidate :**

- **PRESENCE** : entre ADHERENT et SEANCE, porte la propriété
  DatePresence

```mermaid
graph TB
    A[ADHERENT] -->|souscrit| B[ABONNEMENT]
    A -->|participe| C[SEANCE]
    C -->|concerne| D[ACTIVITE]
    C -->|encadré par| E[COACH]
```

### Le graphe des dépendances fonctionnelles (GDF)

Pourquoi un graphe en plus de la matrice ? Parce que le cerveau humain
repère mieux les structures dans une représentation visuelle continue
que dans un tableau dense. Le **graphe des DF** est l'alternative
visuelle à la matrice, particulièrement efficace pour révéler les
chaînes de transitivité et les cycles.

#### Principe de construction

Le graphe des DF est un **graphe orienté** où :

- Les **nœuds** sont les attributs (simples ou composés)
- Les **arcs** orientés représentent les DF (de la source vers le but)

#### Démarche

<procedure>
<step>Placer les attributs comme nœuds</step>
<step>Pour chaque DF X → Y, tracer un arc orienté de X vers Y</step>
<step>Regrouper visuellement les nœuds reliés par les mêmes sources</step>
<step>Identifier les "sources principales" : nœuds qui ne sont
déterminés par rien et qui déterminent beaucoup d'autres</step>
<step>Repérer les chaînes : ce sont les transitivités</step>
<step>Repérer les sources composées : ce sont les futures
associations</step>
</procedure>

#### Exemple pratique {id="exemple-pratique-matrice-2"}

Reprenons l'exemple de la salle de sport :

```mermaid
graph TB
    NA[NumAdherent] --> NomA[NomAdherent]
    NA --> EM[EmailAdherent]
    NA --> DN[DateNaissance]
    NA --> CA[CodeAbonnement]
    CA --> LA[LibelleAbonnement]
    CA --> PA[PrixAbonnement]
    CA --> DA[DureeAbonnement]
    NS[NumSeance] --> DS[DateSeance]
    NS --> HS[HeureSeance]
    NS --> CAC[CodeActivite]
    NS --> NCo[NumCoach]
    CAC --> LAc[LibelleActivite]
    CAC --> Dif[Difficulte]
    NCo --> NoC[NomCoach]
    NCo --> Sp[Specialite]
    NANS["NumAdherent + NumSeance"] --> DP[DatePresence]
```

À la lecture du graphe, certaines structures apparaissent
immédiatement :

- `NumAdherent → CodeAbonnement → LibelleAbonnement` : c'est une
  **chaîne transitive**
- `NumSeance → CodeActivite → LibelleActivite` : autre chaîne
  transitive
- `NumSeance → NumCoach → NomCoach` : autre chaîne transitive

Ces transitivités signalent que les attributs `LibelleAbonnement`,
`LibelleActivite`, `NomCoach` ne devront **pas** être stockés dans la
table principale, mais dans leurs tables respectives, reliées par
clés étrangères.

#### Cas particuliers et anomalies

Plusieurs configurations méritent une attention particulière.

**Le cycle**

Un cycle apparaît quand `A → B` et `B → A`. Cela signifie que A et B
sont des **clés candidates équivalentes** (un cas légitime : par
exemple, dans une table Utilisateur, l'identifiant numérique et
l'email peuvent se déterminer mutuellement si l'email est unique).

```mermaid
graph LR
    A[IdUtilisateur] -->|détermine| E[Email]
    E -->|détermine| A
```

**Sources multiples vers un même but**

Quand deux sources distinctes déterminent le même but, deux
interprétations :

- Sémantiquement légitime : deux clés alternatives existent
- Sémantiquement suspect : revérifier les DF, l'une est peut-être
  fausse

**Attribut isolé**

Si un attribut n'est ni source ni but, c'est probablement une donnée
orpheline. Soit elle a été mal identifiée, soit elle dépend en réalité
d'une combinaison qu'on n'a pas vue.

#### Exercice 2

Vous disposez de l'ensemble de DF suivant pour un système de gestion
de commandes :

```
NumCommande → DateCommande, NumClient
NumClient → NomClient, AdresseClient, CodePostalClient
CodePostalClient → VilleClient
NumProduit → LibelleProduit, PrixUnitaire, CodeCategorie
CodeCategorie → LibelleCategorie
NumCommande, NumProduit → QuantiteCommandee, RemiseLigne
```

1. Construisez le graphe des DF
2. Identifiez toutes les chaînes de transitivité
3. Listez les entités candidates et les associations candidates

##### Correction exercice 2 {collapsible="true"}

**Graphe des DF :**

```mermaid
graph TB
    NC[NumCommande] --> DC[DateCommande]
    NC --> NCl[NumClient]
    NCl --> NomCl[NomClient]
    NCl --> AdCl[AdresseClient]
    NCl --> CPCl[CodePostalClient]
    CPCl --> VCl[VilleClient]
    NP[NumProduit] --> LP[LibelleProduit]
    NP --> PU[PrixUnitaire]
    NP --> CC[CodeCategorie]
    CC --> LC[LibelleCategorie]
    NCNP["NumCommande + NumProduit"] --> QC[QuantiteCommandee]
    NCNP --> RL[RemiseLigne]
```

**Chaînes de transitivité :**

1. `NumCommande → NumClient → NomClient` (et idem AdresseClient,
   CodePostalClient)
2. `NumCommande → NumClient → CodePostalClient → VilleClient` (chaîne
   triple)
3. `NumProduit → CodeCategorie → LibelleCategorie`

**Entités candidates :**

| Entité | Attributs |
|---|---|
| COMMANDE | NumCommande, DateCommande |
| CLIENT | NumClient, NomClient, AdresseClient, CodePostalClient |
| LOCALITE | CodePostalClient, VilleClient |
| PRODUIT | NumProduit, LibelleProduit, PrixUnitaire |
| CATEGORIE | CodeCategorie, LibelleCategorie |

**Associations candidates :**

- **PASSE** : entre CLIENT et COMMANDE (via la DF `NumCommande →
  NumClient`)
- **APPARTIENT** : entre PRODUIT et CATEGORIE
- **EST_SITUE** : entre CLIENT et LOCALITE (via le code postal)
- **CONTIENT** : entre COMMANDE et PRODUIT, portant
  QuantiteCommandee et RemiseLigne

Notez que la chaîne transitive `NumCommande → NumClient →
CodePostalClient → VilleClient` ne crée pas d'entité supplémentaire :
`VilleClient` appartient à `LOCALITE`, et la transitivité s'expliquera
naturellement par les clés étrangères en cascade lors du MLD.

## Exercice final

Une compagnie aérienne souhaite modéliser son système de réservation.
Vous disposez du dictionnaire suivant :

- `NumPassager`, `NomPassager`, `PrenomPassager`, `EmailPassager`,
  `NumeroPasseport`
- `CodeVol`, `DateVol`, `HeureDepart`, `HeureArrivee`,
  `CodeAeroportDepart`, `CodeAeroportArrivee`, `CodeAvion`
- `CodeAeroport`, `NomAeroport`, `VilleAeroport`, `PaysAeroport`
- `CodeAvion`, `ModeleAvion`, `CapaciteAvion`, `CodeCompagnie`
- `CodeCompagnie`, `NomCompagnie`
- `NumReservation`, `DateReservation`, `NumSiege`, `Classe`,
  `PrixBillet`

Règles de gestion :

- Un passager possède un numéro unique et un numéro de passeport unique
- Un vol est identifié par un code (incluant le numéro et la date)
- Une réservation associe un passager à un vol pour un siège donné

Travail demandé :

1. Listez toutes les DF identifiables
2. Construisez la matrice des DF (présentation synthétique acceptée)
3. Construisez le graphe des DF
4. Identifiez les entités et associations candidates
5. Repérez les chaînes de transitivité significatives

### Correction exercice final {collapsible="true"}

**1. Liste des DF**

```
NumPassager → NomPassager, PrenomPassager, EmailPassager,
              NumeroPasseport
NumeroPasseport → NumPassager (clé candidate)
EmailPassager → NumPassager (clé candidate)
CodeVol → DateVol, HeureDepart, HeureArrivee, CodeAeroportDepart,
          CodeAeroportArrivee, CodeAvion
CodeAeroport → NomAeroport, VilleAeroport, PaysAeroport
CodeAvion → ModeleAvion, CapaciteAvion, CodeCompagnie
CodeCompagnie → NomCompagnie
NumReservation → DateReservation, NumPassager, CodeVol, NumSiege,
                 Classe, PrixBillet
```

**2. Matrice des DF (extrait synthétique)**

| Buts \ Sources | NumPass | CodeVol | CodeAero | CodeAvion | CodeCie | NumRes |
|---|---|---|---|---|---|---|
| NomPassager | X | | | | | |
| PrenomPassager | X | | | | | |
| EmailPassager | X | | | | | |
| NumeroPasseport | X | | | | | |
| DateVol | | X | | | | |
| HeureDepart | | X | | | | |
| HeureArrivee | | X | | | | |
| CodeAeroportDepart | | X | | | | |
| CodeAeroportArrivee | | X | | | | |
| CodeAvion | | X | | | | |
| NomAeroport | | | X | | | |
| VilleAeroport | | | X | | | |
| PaysAeroport | | | X | | | |
| ModeleAvion | | | | X | | |
| CapaciteAvion | | | | X | | |
| CodeCompagnie | | | | X | | |
| NomCompagnie | | | | | X | |
| DateReservation | | | | | | X |
| NumSiege | | | | | | X |
| Classe | | | | | | X |
| PrixBillet | | | | | | X |

**3. Graphe des DF**

```mermaid
graph TB
    NP[NumPassager] --> NoP[NomPassager]
    NP --> PrP[PrenomPassager]
    NP --> EmP[EmailPassager]
    NP --> NPa[NumeroPasseport]
    CV[CodeVol] --> DV[DateVol]
    CV --> HD[HeureDepart]
    CV --> HA[HeureArrivee]
    CV --> CAD[CodeAeroportDepart]
    CV --> CAA[CodeAeroportArrivee]
    CV --> CAv[CodeAvion]
    CAe[CodeAeroport] --> NoA[NomAeroport]
    CAe --> VA[VilleAeroport]
    CAe --> PA[PaysAeroport]
    CAv --> MA[ModeleAvion]
    CAv --> CapA[CapaciteAvion]
    CAv --> CC[CodeCompagnie]
    CC --> NoC[NomCompagnie]
    NR[NumReservation] --> DR[DateReservation]
    NR --> NP
    NR --> CV
    NR --> NS[NumSiege]
    NR --> Cl[Classe]
    NR --> PB[PrixBillet]
```

**4. Entités et associations**

| Entité | Identifiant | Propriétés |
|---|---|---|
| PASSAGER | NumPassager | NomPassager, PrenomPassager, EmailPassager, NumeroPasseport |
| VOL | CodeVol | DateVol, HeureDepart, HeureArrivee |
| AEROPORT | CodeAeroport | NomAeroport, VilleAeroport, PaysAeroport |
| AVION | CodeAvion | ModeleAvion, CapaciteAvion |
| COMPAGNIE | CodeCompagnie | NomCompagnie |
| RESERVATION | NumReservation | DateReservation, NumSiege, Classe, PrixBillet |

Associations :

- VOL ↔ AEROPORT (deux fois : départ et arrivée)
- VOL ↔ AVION
- AVION ↔ COMPAGNIE
- RESERVATION reliée à PASSAGER et VOL

**5. Chaînes de transitivité**

- `CodeVol → CodeAeroportDepart → NomAeroport, VilleAeroport,
  PaysAeroport`
- `CodeVol → CodeAvion → ModeleAvion, CapaciteAvion`
- `CodeVol → CodeAvion → CodeCompagnie → NomCompagnie`
- `NumReservation → NumPassager → NomPassager, ...`
- `NumReservation → CodeVol → ...` (toutes les transitivités
  précédentes)

Ces chaînes confirment qu'une seule table englobante serait
catastrophique : la décomposition en 6 entités est indispensable.

## Conclusion de la partie

La matrice et le graphe des DF sont les deux faces d'un même outil :
**rendre visible** ce qui se cache dans le dictionnaire de données. La
matrice, exhaustive et systématique, garantit qu'aucune dépendance n'est
oubliée. Le graphe, plus intuitif visuellement, fait apparaître
immédiatement les structures, les chaînes et les anomalies.

Retenez bien :

- La matrice place les **sources en colonnes**, les **buts en lignes**
- Une **colonne dense** signale une entité candidate ; sa "racine" est
  l'identifiant
- Une **colonne composée** signale une association candidate
- Le graphe rend visibles les **chaînes transitives**, prélude à la
  normalisation
- Ces deux outils sont la passerelle directe vers le **MCD** que vous
  construirez au Module 4

Vous disposez maintenant de toutes les briques pour passer à l'étape
suivante : la traduction de ces dépendances en un modèle conceptuel
formalisé.

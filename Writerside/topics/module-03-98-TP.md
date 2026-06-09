# TP : Cas EventPro : audit complet d'un système

## Contexte

La société **EventPro** organise des événements professionnels
(conférences, séminaires, salons) pour le compte d'entreprises clientes.
Son responsable informatique vous mandate pour auditer le système
existant, encore largement géré sur tableurs, et préparer la conception
d'une base de données relationnelle robuste.

Vous avez recueilli auprès des utilisateurs les informations suivantes,
au terme de plusieurs entretiens.

## Énoncé

### Description du domaine

EventPro organise des **événements** identifiés par un code unique. Chaque
événement possède un libellé, une date de début, une date de fin, une
capacité maximale de participants et un tarif standard. Un événement
porte sur une **thématique** (par exemple : intelligence artificielle,
cybersécurité, marketing digital). Chaque thématique est identifiée par
un code et possède un libellé et un domaine général.

Les événements se déroulent dans des **lieux** (centres de congrès,
hôtels, salles privées). Chaque lieu est identifié par un code, possède
un nom, une adresse, un nombre de salles et une capacité totale d'accueil.
Tout lieu se trouve dans une **ville**, identifiée par son code postal,
avec un nom de ville et un pays.

Chaque événement est animé par un ou plusieurs **intervenants**
(conférenciers, formateurs). Un intervenant est identifié par un matricule,
possède un nom, un prénom, une spécialité, un tarif journalier et un
email. Quand un intervenant anime un événement, on enregistre le rôle
tenu (orateur principal, animateur, expert invité) et le nombre d'heures
prestées sur l'événement.

Les **participants** sont les personnes physiques inscrites aux
événements. Un participant possède un numéro unique, un nom, un prénom,
un email et un téléphone. Tout participant appartient à une
**entreprise** cliente, identifiée par un SIRET, possédant une raison
sociale, une adresse de facturation, un code postal de facturation et un
secteur d'activité.

Une **inscription** matérialise la présence d'un participant à un
événement. Elle est identifiée par un numéro d'inscription, possède une
date d'inscription, un statut (confirmé, en attente, annulé) et un prix
appliqué (qui peut différer du tarif standard en cas de remise).

Enfin, chaque inscription donne lieu à une **facture** émise à
l'entreprise du participant. Une facture est identifiée par un numéro,
possède une date d'émission, un montant HT, un taux de TVA, un montant
TTC et un statut de paiement.

### Règles de gestion supplémentaires

- Un événement se déroule dans un seul lieu
- Un participant peut s'inscrire à plusieurs événements
- Un même intervenant peut animer plusieurs événements
- Un événement peut avoir plusieurs intervenants
- Une facture correspond à une et une seule inscription
- L'email d'un intervenant et l'email d'un participant sont uniques
- Le SIRET identifie strictement une entreprise

### Travail demandé

1. Constituez le **dictionnaire des données** complet
2. Listez toutes les **dépendances fonctionnelles** identifiables
3. Calculez la **fermeture** des attributs suivants :
    - `{NumInscription}⁺`
    - `{CodeEvenement, MatriculeIntervenant}⁺`
    - `{NumFacture}⁺`
4. Construisez la **matrice des DF**
5. Construisez le **graphe des DF**
6. Identifiez les **entités** et **associations** candidates
7. Repérez les **chaînes de transitivité** significatives et expliquez
   leur impact sur la future modélisation

Prenez le temps de travailler sans regarder la correction. Ce TP simule
exactement ce que l'on attendra de vous lors d'une mission réelle.

## Correction complète {collapsible="true"}

### 1. Dictionnaire des données

| Code | Désignation | Type | Taille |
|---|---|---|---|
| CodeEvenement | Identifiant événement | Alphanum | 8 |
| LibelleEvenement | Libellé événement | Texte | 100 |
| DateDebut | Date de début | Date | — |
| DateFin | Date de fin | Date | — |
| CapaciteMax | Capacité maximale | Entier | — |
| TarifStandard | Tarif standard HT | Décimal | 8,2 |
| CodeThematique | Identifiant thématique | Alphanum | 5 |
| LibelleThematique | Libellé thématique | Texte | 80 |
| DomaineGeneral | Domaine général | Texte | 50 |
| CodeLieu | Identifiant lieu | Alphanum | 6 |
| NomLieu | Nom du lieu | Texte | 80 |
| AdresseLieu | Adresse du lieu | Texte | 150 |
| NombreSalles | Nombre de salles | Entier | — |
| CapaciteTotale | Capacité d'accueil totale | Entier | — |
| CodePostal | Code postal de la ville | Alphanum | 10 |
| NomVille | Nom de la ville | Texte | 60 |
| Pays | Pays | Texte | 50 |
| MatriculeInterv | Matricule intervenant | Alphanum | 8 |
| NomIntervenant | Nom de l'intervenant | Texte | 50 |
| PrenomIntervenant | Prénom de l'intervenant | Texte | 50 |
| Specialite | Spécialité de l'intervenant | Texte | 80 |
| TarifJournalier | Tarif journalier HT | Décimal | 8,2 |
| EmailInterv | Email de l'intervenant | Texte | 100 |
| RoleAnime | Rôle tenu sur l'événement | Texte | 50 |
| HeuresPrestees | Heures prestées | Décimal | 5,2 |
| NumParticipant | Numéro participant | Entier | — |
| NomParticipant | Nom du participant | Texte | 50 |
| PrenomParticipant | Prénom du participant | Texte | 50 |
| EmailPart | Email du participant | Texte | 100 |
| TelephonePart | Téléphone du participant | Texte | 20 |
| Siret | SIRET de l'entreprise | Alphanum | 14 |
| RaisonSociale | Raison sociale | Texte | 100 |
| AdresseFacturation | Adresse de facturation | Texte | 150 |
| CodePostalFact | Code postal facturation | Alphanum | 10 |
| SecteurActivite | Secteur d'activité | Texte | 80 |
| NumInscription | Numéro d'inscription | Entier | — |
| DateInscription | Date de l'inscription | Date | — |
| StatutInscription | Statut de l'inscription | Texte | 20 |
| PrixApplique | Prix appliqué HT | Décimal | 8,2 |
| NumFacture | Numéro de facture | Alphanum | 12 |
| DateFacture | Date d'émission | Date | — |
| MontantHT | Montant hors taxes | Décimal | 10,2 |
| TauxTVA | Taux de TVA | Décimal | 4,2 |
| MontantTTC | Montant toutes taxes | Décimal | 10,2 |
| StatutPaiement | Statut de paiement | Texte | 20 |

### 2. Liste des dépendances fonctionnelles

**DF des événements et thématiques :**

```
CodeEvenement → LibelleEvenement, DateDebut, DateFin, CapaciteMax,
                TarifStandard, CodeThematique, CodeLieu
CodeThematique → LibelleThematique, DomaineGeneral
```

**DF des lieux et villes :**

```
CodeLieu → NomLieu, AdresseLieu, NombreSalles, CapaciteTotale,
           CodePostal
CodePostal → NomVille, Pays
```

**DF des intervenants :**

```
MatriculeInterv → NomIntervenant, PrenomIntervenant, Specialite,
                  TarifJournalier, EmailInterv
EmailInterv → MatriculeInterv (clé candidate)
```

**DF de l'animation (association ternaire ou binaire avec attributs) :**

```
CodeEvenement, MatriculeInterv → RoleAnime, HeuresPrestees
```

**DF des participants et entreprises :**

```
NumParticipant → NomParticipant, PrenomParticipant, EmailPart,
                 TelephonePart, Siret
EmailPart → NumParticipant (clé candidate)
Siret → RaisonSociale, AdresseFacturation, CodePostalFact,
        SecteurActivite
CodePostalFact → NomVille, Pays
```

**DF des inscriptions et factures :**

```
NumInscription → DateInscription, StatutInscription, PrixApplique,
                 NumParticipant, CodeEvenement
NumFacture → DateFacture, MontantHT, TauxTVA, MontantTTC,
             StatutPaiement, NumInscription
NumInscription → NumFacture (relation 1-1)
```

> **Remarque** : `CodePostal` et `CodePostalFact` désignent tous deux
> un code postal de la même nomenclature géographique. Lors de la
> conception du MCD, on identifiera une seule entité VILLE référencée
> par deux clés étrangères distinctes.

### 3. Calcul des fermetures

**Fermeture `{NumInscription}⁺`**

```
Étape 0 : X = {NumInscription}
Étape 1 : NumInscription → DateInscription, StatutInscription,
          PrixApplique, NumParticipant, CodeEvenement, NumFacture
          X = {NumInscription, DateInscription, StatutInscription,
               PrixApplique, NumParticipant, CodeEvenement, NumFacture}
Étape 2 : NumParticipant → NomParticipant, PrenomParticipant,
          EmailPart, TelephonePart, Siret
          CodeEvenement → LibelleEvenement, DateDebut, DateFin,
                          CapaciteMax, TarifStandard, CodeThematique,
                          CodeLieu
          NumFacture → DateFacture, MontantHT, TauxTVA, MontantTTC,
                       StatutPaiement
          X s'enrichit de tous ces attributs
Étape 3 : Siret → RaisonSociale, AdresseFacturation, CodePostalFact,
                  SecteurActivite
          CodeThematique → LibelleThematique, DomaineGeneral
          CodeLieu → NomLieu, AdresseLieu, NombreSalles, CapaciteTotale,
                     CodePostal
          X s'enrichit de tous ces attributs
Étape 4 : CodePostal → NomVille, Pays
          CodePostalFact → NomVille, Pays
          X s'enrichit de NomVille, Pays
Étape 5 : Stabilité, X⁺ contient quasiment tout sauf MatriculeInterv,
          NomIntervenant, ..., RoleAnime, HeuresPrestees
```

**Conclusion** : `NumInscription` ne détermine pas les intervenants, ce
qui est logique puisqu'une inscription concerne un participant, pas un
intervenant.

**Fermeture `{CodeEvenement, MatriculeInterv}⁺`**

```
Étape 0 : X = {CodeEvenement, MatriculeInterv}
Étape 1 : CodeEvenement → LibelleEvenement, DateDebut, DateFin,
                          CapaciteMax, TarifStandard, CodeThematique,
                          CodeLieu
          MatriculeInterv → NomIntervenant, PrenomIntervenant,
                            Specialite, TarifJournalier, EmailInterv
          CodeEvenement + MatriculeInterv → RoleAnime, HeuresPrestees
Étape 2 : CodeThematique → LibelleThematique, DomaineGeneral
          CodeLieu → NomLieu, AdresseLieu, NombreSalles, CapaciteTotale,
                     CodePostal
Étape 3 : CodePostal → NomVille, Pays
Étape 4 : Stabilité
```

`{CodeEvenement, MatriculeInterv}⁺` contient tout ce qui touche à
l'événement, à son lieu, à sa thématique, à l'intervenant et à sa
prestation, mais ne touche pas aux participants ni aux factures.

**Fermeture `{NumFacture}⁺`**

```
Étape 0 : X = {NumFacture}
Étape 1 : NumFacture → DateFacture, MontantHT, TauxTVA, MontantTTC,
                       StatutPaiement, NumInscription
Étape 2 : NumInscription → DateInscription, StatutInscription,
                           PrixApplique, NumParticipant, CodeEvenement
          (cascade identique à la fermeture précédente)
Étape 3+ : tous les attributs des participants, entreprises,
           événements, lieux et villes sont inclus
```

`NumFacture` détermine donc tout sauf les intervenants et leurs
attributs : `NumFacture` est en fait équivalent à `NumInscription` en
termes de pouvoir déterminant.

### 4. Matrice des DF (présentation synthétique)

| Buts \ Sources | CodeEv | CodeTh | CodeLieu | CP | MatInt | NumPart | Siret | NumInsc | NumFact | CP_Fact | CodeEv+MatInt |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LibelleEvenement | X | | | | | | | | | | |
| DateDebut | X | | | | | | | | | | |
| DateFin | X | | | | | | | | | | |
| CapaciteMax | X | | | | | | | | | | |
| TarifStandard | X | | | | | | | | | | |
| CodeThematique | X | | | | | | | | | | |
| CodeLieu | X | | | | | | | | | | |
| LibelleThematique | | X | | | | | | | | | |
| DomaineGeneral | | X | | | | | | | | | |
| NomLieu | | | X | | | | | | | | |
| AdresseLieu | | | X | | | | | | | | |
| NombreSalles | | | X | | | | | | | | |
| CapaciteTotale | | | X | | | | | | | | |
| CodePostal | | | X | | | | | | | | |
| NomVille | | | | X | | | | | | X | |
| Pays | | | | X | | | | | | X | |
| NomIntervenant | | | | | X | | | | | | |
| PrenomIntervenant | | | | | X | | | | | | |
| Specialite | | | | | X | | | | | | |
| TarifJournalier | | | | | X | | | | | | |
| EmailInterv | | | | | X | | | | | | |
| RoleAnime | | | | | | | | | | | X |
| HeuresPrestees | | | | | | | | | | | X |
| NomParticipant | | | | | | X | | | | | |
| PrenomParticipant | | | | | | X | | | | | |
| EmailPart | | | | | | X | | | | | |
| TelephonePart | | | | | | X | | | | | |
| Siret | | | | | | X | | | | | |
| RaisonSociale | | | | | | | X | | | | |
| AdresseFacturation | | | | | | | X | | | | |
| CodePostalFact | | | | | | | X | | | | |
| SecteurActivite | | | | | | | X | | | | |
| DateInscription | | | | | | | | X | | | |
| StatutInscription | | | | | | | | X | | | |
| PrixApplique | | | | | | | | X | | | |
| NumParticipant | | | | | | | | X | | | |
| CodeEvenement | | | | | | | | X | | | |
| NumFacture | | | | | | | | X | | | |
| DateFacture | | | | | | | | | X | | |
| MontantHT | | | | | | | | | X | | |
| TauxTVA | | | | | | | | | X | | |
| MontantTTC | | | | | | | | | X | | |
| StatutPaiement | | | | | | | | | X | | |

### 5. Graphe des DF

```mermaid
graph TB
    CE[CodeEvenement] --> LE[LibelleEvenement]
    CE --> DD[DateDebut]
    CE --> DF1[DateFin]
    CE --> CM[CapaciteMax]
    CE --> TS[TarifStandard]
    CE --> CT[CodeThematique]
    CE --> CL[CodeLieu]
    CT --> LT[LibelleThematique]
    CT --> DG[DomaineGeneral]
    CL --> NL[NomLieu]
    CL --> AL[AdresseLieu]
    CL --> NS[NombreSalles]
    CL --> CTo[CapaciteTotale]
    CL --> CP[CodePostal]
    CP --> NV[NomVille]
    CP --> Pa[Pays]
    MI[MatriculeInterv] --> NI[NomIntervenant]
    MI --> PI[PrenomIntervenant]
    MI --> Sp[Specialite]
    MI --> TJ[TarifJournalier]
    MI --> EI[EmailInterv]
    CEMI["CodeEvenement + MatriculeInterv"] --> RA[RoleAnime]
    CEMI --> HP[HeuresPrestees]
    NP[NumParticipant] --> NPa[NomParticipant]
    NP --> PPa[PrenomParticipant]
    NP --> EP[EmailPart]
    NP --> TP[TelephonePart]
    NP --> Si[Siret]
    Si --> RS[RaisonSociale]
    Si --> AF[AdresseFacturation]
    Si --> CPF[CodePostalFact]
    Si --> SA[SecteurActivite]
    CPF --> NV
    CPF --> Pa
    NIn[NumInscription] --> DIn[DateInscription]
    NIn --> SIn[StatutInscription]
    NIn --> PA[PrixApplique]
    NIn --> NP
    NIn --> CE
    NIn --> NF[NumFacture]
    NF --> DFa[DateFacture]
    NF --> MH[MontantHT]
    NF --> TV[TauxTVA]
    NF --> MT[MontantTTC]
    NF --> SP[StatutPaiement]
```

### 6. Entités et associations candidates

**Entités :**

| Entité | Identifiant | Propriétés |
|---|---|---|
| EVENEMENT | CodeEvenement | LibelleEvenement, DateDebut, DateFin, CapaciteMax, TarifStandard |
| THEMATIQUE | CodeThematique | LibelleThematique, DomaineGeneral |
| LIEU | CodeLieu | NomLieu, AdresseLieu, NombreSalles, CapaciteTotale |
| VILLE | CodePostal | NomVille, Pays |
| INTERVENANT | MatriculeInterv | NomIntervenant, PrenomIntervenant, Specialite, TarifJournalier, EmailInterv |
| PARTICIPANT | NumParticipant | NomParticipant, PrenomParticipant, EmailPart, TelephonePart |
| ENTREPRISE | Siret | RaisonSociale, AdresseFacturation, SecteurActivite |
| INSCRIPTION | NumInscription | DateInscription, StatutInscription, PrixApplique |
| FACTURE | NumFacture | DateFacture, MontantHT, TauxTVA, MontantTTC, StatutPaiement |

**Associations :**

| Association | Entités reliées | Attributs portés |
|---|---|---|
| TRAITE_DE | EVENEMENT — THEMATIQUE | — |
| SE_TIENT_A | EVENEMENT — LIEU | — |
| EST_SITUE | LIEU — VILLE | — |
| TRAVAILLE_POUR | PARTICIPANT — ENTREPRISE | — |
| EST_FACTUREE_A | ENTREPRISE — VILLE | — |
| ANIME | EVENEMENT — INTERVENANT | RoleAnime, HeuresPrestees |
| CONCERNE_PARTICIPANT | INSCRIPTION — PARTICIPANT | — |
| CONCERNE_EVENEMENT | INSCRIPTION — EVENEMENT | — |
| DONNE_LIEU_A | INSCRIPTION — FACTURE | — |

Notez que **INSCRIPTION** est une entité à part entière et non une simple
association, car elle porte un identifiant propre (`NumInscription`) et
sera référencée par la facture. C'est un choix de conception classique
quand la relation entre deux entités doit elle-même être identifiée et
référencée ailleurs.

### 7. Chaînes de transitivité significatives

**Chaîne 1 — Localisation géographique des lieux**

```
CodeEvenement → CodeLieu → CodePostal → NomVille, Pays
```

Impact : la ville d'un événement n'est jamais stockée directement dans
EVENEMENT. Cette chaîne justifie la création d'une entité VILLE
indépendante, évitant la redondance massive (la même ville se retrouvant
sur des centaines de lieux et des milliers d'événements).

**Chaîne 2 — Thématique des événements**

```
CodeEvenement → CodeThematique → LibelleThematique, DomaineGeneral
```

Impact : sans extraction de la thématique, le libellé serait dupliqué sur
chaque événement traitant le même sujet. Une thématique pour des
centaines d'événements justifie pleinement l'entité dédiée.

**Chaîne 3 — Entreprise du participant**

```
NumParticipant → Siret → RaisonSociale, AdresseFacturation, ...
```

Impact : une entreprise emploie typiquement plusieurs collaborateurs
participant aux événements. Stocker les données entreprise sur chaque
participant créerait une redondance massive et un cauchemar de mise à
jour en cas de changement d'adresse de facturation.

**Chaîne 4 — Cascade complète depuis l'inscription**

```
NumInscription → CodeEvenement → CodeLieu → CodePostal → NomVille, Pays
NumInscription → NumParticipant → Siret → CodePostalFact → NomVille
NumInscription → CodeEvenement → CodeThematique → DomaineGeneral
```

Impact : c'est la chaîne la plus impressionnante. Une seule inscription
détermine, par transitivité, des dizaines d'attributs. Sans normalisation,
une table INSCRIPTION serait pléthorique et redondante. La cascade
illustre la puissance de la modélisation entité-association : 9 entités
distinctes valent mieux qu'une table monstre.

**Chaîne 5 — Facturation**

```
NumFacture → NumInscription → CodeEvenement → ...
NumFacture → NumInscription → NumParticipant → Siret → ...
```

Impact : la facture hérite de toute la chaîne de l'inscription. Cela
confirme le choix de séparer FACTURE et INSCRIPTION en deux entités
distinctes plutôt que de fusionner.

## Synthèse du TP

À travers ce cas EventPro, vous avez exercé l'ensemble du chaînage
méthodologique du module :

1. Construction d'un dictionnaire complet à partir d'un cahier des charges
   narratif
2. Identification systématique des DF élémentaires et composées
3. Calcul de fermetures sur trois identifiants stratégiques
4. Matrice synthétique mettant en évidence les sources structurantes
5. Graphe des DF visualisant la totalité des dépendances et chaînes
6. Identification de 9 entités et 9 associations candidates
7. Analyse des chaînes transitives, prélude direct à la normalisation et
   au MCD

C'est très exactement ce travail qu'un consultant en conception de bases
de données réalise lors de la phase d'analyse d'un projet. Au Module 4,
vous transformerez ces résultats en MCD formalisé en formalisme
entité-association.

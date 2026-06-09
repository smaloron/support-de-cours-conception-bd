# Notion de dépendance fonctionnelle et typologie

## Introduction

Comment savoir si une donnée en "détermine" une autre ? Quand vous voyez
deux colonnes dans un tableur, comment décider si la première implique
mécaniquement la seconde, ou si leur lien n'est qu'une coïncidence des
données présentes ? Cette intuition, le métier la possède, mais elle
reste fragile et subjective tant qu'on ne la formalise pas.

Imaginez le service d'état civil d'une mairie. Lorsqu'un agent saisit un
numéro de Sécurité sociale, le logiciel doit pouvoir retrouver de manière
certaine la personne associée. Pas approximativement, pas avec une
probabilité : de manière exacte et unique. Ce numéro **détermine
fonctionnellement** l'identité. À l'inverse, si l'agent saisit un nom de
famille, il peut tomber sur plusieurs personnes : "Dupont" ne détermine
pas une identité unique. La nuance est cruciale, et c'est exactement ce
que les dépendances fonctionnelles vont nous permettre de formaliser,
puis de visualiser, puis d'exploiter pour construire un schéma de
données propre.

Dans cette partie, vous découvrirez d'abord la définition rigoureuse
d'une DF, sa notation, et le vocabulaire associé. Vous explorerez ensuite
la typologie des DF : élémentaire, directe, transitive, composée,
multivaluée. Chaque type a son rôle, et apprendre à les distinguer est la
clé d'une analyse correcte.

### Définition d'une dépendance fonctionnelle

Imaginez un facteur qui distribue le courrier. Pour chaque adresse
postale, il existe une et une seule rue, une et une seule ville, un seul
code postal. Si vous donnez au facteur une adresse complète, il vous
restitue sans hésitation ces informations dérivées. À l'inverse, si vous
lui donnez juste un code postal, plusieurs rues sont possibles : le code
postal ne détermine pas une adresse précise. Voilà, exprimé
naturellement, le concept central de la dépendance fonctionnelle.

Une **dépendance fonctionnelle** entre deux attributs (ou ensembles
d'attributs) A et B, notée :

```
A → B
```

signifie que **à toute valeur de A correspond une et une seule valeur de
B**. On lit "A détermine B" ou "B dépend fonctionnellement de A". A est
appelé la **source** (ou **déterminant**), B est appelé le **but** (ou
**dépendant**).

Voici quelques exemples concrets tirés du quotidien :

- `NumeroSecu → NomPrenom, DateNaissance` : un numéro de Sécurité sociale
  détermine sans ambiguïté l'identité du titulaire
- `ISBN → Titre, Editeur, AnneePublication` : un code ISBN détermine les
  caractéristiques d'un livre
- `Immatriculation → Marque, Modele, ProprietaireActuel` :
  l'immatriculation détermine le véhicule et son propriétaire

<warning>
La DF est une **règle de gestion**, pas un simple constat sur des
données présentes. Si dans votre tableur, deux clients différents
s'appellent tous "Dupont", cela ne signifie pas que `Nom → Adresse` est
fausse : il faut analyser la **sémantique métier**, pas la coïncidence
d'un échantillon.
</warning>

Voici la représentation graphique standard d'une dépendance fonctionnelle
simple :

```mermaid
graph TB
    A[NumeroSecu] --> B[NomPrenom]
    A --> C[DateNaissance]
    A --> D[LieuNaissance]
```

La notation textuelle conventionnelle permet de regrouper les buts ayant
la même source :

```
NumeroSecu → NomPrenom, DateNaissance, LieuNaissance
```

Cette notation se lit : "le numéro de Sécurité sociale détermine
fonctionnellement le nom et prénom, la date de naissance et le lieu de
naissance".

#### Exemple pratique {id="exemple-pratique-df-1"}

Considérons une bibliothèque municipale. Voici un extrait de dictionnaire
de données :

- `CodeAdherent` : code unique de l'adhérent
- `NomAdherent` : nom de l'adhérent
- `PrenomAdherent` : prénom de l'adhérent
- `AdresseAdherent` : adresse de l'adhérent
- `ISBN` : identifiant du livre
- `TitreLivre` : titre du livre
- `NomAuteur` : nom de l'auteur
- `DateEmprunt` : date à laquelle un livre a été emprunté

Identifions les dépendances fonctionnelles :

```
CodeAdherent → NomAdherent, PrenomAdherent, AdresseAdherent
ISBN → TitreLivre, NomAuteur
```

En revanche, `DateEmprunt` ne dépend ni de `CodeAdherent` seul, ni de
`ISBN` seul : c'est la combinaison **(CodeAdherent, ISBN)** qui détermine
la date d'emprunt (en supposant qu'un adhérent ne peut emprunter le même
livre qu'une fois à une date donnée) :

```
CodeAdherent, ISBN → DateEmprunt
```

Voici la visualisation :

```mermaid
graph TB
    A[CodeAdherent] --> B[NomAdherent]
    A --> C[PrenomAdherent]
    A --> D[AdresseAdherent]
    E[ISBN] --> F[TitreLivre]
    E --> G[NomAuteur]
    H["CodeAdherent + ISBN"] --> I[DateEmprunt]
```

#### Exercice 1

À partir du contexte suivant, identifiez les dépendances fonctionnelles.

Une école gère ses cours. Chaque cours possède un code, un libellé, un
volume horaire et est dispensé par un seul enseignant. Chaque enseignant
a un matricule, un nom et un grade. Un étudiant possède un numéro
étudiant, un nom et une promotion. Un étudiant peut suivre plusieurs
cours, et un cours peut être suivi par plusieurs étudiants. Pour chaque
inscription d'un étudiant à un cours, on enregistre une note finale.

Listez toutes les DF que vous pouvez extraire de cet énoncé.

##### Correction exercice 1 {collapsible="true"}

Analysons méthodiquement chaque entité décrite.

Pour le cours :

```
CodeCours → LibelleCours, VolumeHoraire, MatriculeEnseignant
```

Le code identifie un seul cours, qui a un seul libellé, un seul volume et
un seul enseignant (énoncé : "un seul enseignant").

Pour l'enseignant :

```
MatriculeEnseignant → NomEnseignant, GradeEnseignant
```

Pour l'étudiant :

```
NumEtudiant → NomEtudiant, Promotion
```

Pour l'inscription (note) :

```
NumEtudiant, CodeCours → NoteFinale
```

La note dépend du couple (étudiant, cours) : on ne peut pas la déduire
d'un seul des deux.

Visualisation :

```mermaid
graph TB
    A[CodeCours] --> B[LibelleCours]
    A --> C[VolumeHoraire]
    A --> D[MatriculeEnseignant]
    D --> F[NomEnseignant]
    D --> G[GradeEnseignant]
    H[NumEtudiant] --> I[NomEtudiant]
    H --> J[Promotion]
    K["NumEtudiant + CodeCours"] --> L[NoteFinale]
```

**Point d'attention** : remarquez que `MatriculeEnseignant` apparaît à la
fois comme but (depuis `CodeCours`) et comme source (vers
`NomEnseignant`). C'est typique d'une **dépendance transitive**, que
nous allons étudier juste après.

### Typologie des dépendances fonctionnelles

Pourquoi distinguer plusieurs types de DF ? Parce que toutes n'ont pas la
même valeur pour la modélisation. Certaines sont fondamentales et
structurent votre schéma. D'autres sont redondantes : elles découlent
d'autres DF déjà connues. D'autres encore sont trompeuses : elles
ressemblent à des DF mais ne sont que des coïncidences. Apprendre à les
classer, c'est apprendre à filtrer le signal utile du bruit.

#### Dépendance fonctionnelle élémentaire

Une DF est **élémentaire** lorsqu'elle est **irréductible** : on ne peut
retirer aucun attribut de sa source sans qu'elle cesse d'être vraie.

Par exemple, `NumEtudiant, CodeCours → NoteFinale` est élémentaire si la
note ne peut pas être déterminée par `NumEtudiant` seul, ni par
`CodeCours` seul. Si en revanche `CodeCours → NoteFinale` était vraie
(cas absurde mais illustratif), alors la DF initiale ne serait pas
élémentaire.

<tip>
Règle pratique : une DF est élémentaire si chaque attribut de la source
est strictement nécessaire pour déterminer le but.
</tip>

#### Dépendance fonctionnelle directe

Une DF `A → B` est **directe** lorsqu'il n'existe **aucun attribut
intermédiaire** C tel que `A → C → B`. Cette notion s'oppose à la
dépendance transitive.

#### Dépendance fonctionnelle transitive

Une DF est **transitive** lorsqu'elle passe par un attribut
intermédiaire. Si `A → B` et `B → C`, alors par transitivité, `A → C`.
Cette dernière DF est dite transitive.

Reprenons l'exemple précédent :

```
CodeCours → MatriculeEnseignant
MatriculeEnseignant → NomEnseignant
```

Par transitivité :

```
CodeCours → NomEnseignant (DF transitive)
```

```mermaid
graph TB
    A[CodeCours] -->|directe| B[MatriculeEnseignant]
    B -->|directe| C[NomEnseignant]
    A -.->|transitive| C
```

**Pourquoi cette distinction est-elle capitale ?** Parce que les DF
transitives sont sources de **redondance** dans une base de données mal
conçue. Si vous mettez le nom de l'enseignant dans la table des cours,
vous le répéterez à chaque cours, et toute modification devra être faite
à plusieurs endroits. La 3FN (que vous verrez en Module 6) consiste
précisément à éliminer ces transitivités.

#### Dépendance fonctionnelle composée

Une DF est **composée** lorsque sa source comporte plusieurs attributs.
Exemple :

```
NumEtudiant, CodeCours → NoteFinale
```

Les DF composées correspondent typiquement aux associations entre
plusieurs entités, et donneront lieu à des **tables de jonction** lors
du passage au MLD.

#### Dépendance fonctionnelle multivaluée

Une DF **multivaluée** (notée `A →→ B`) signifie qu'à une valeur de A
correspond un **ensemble** de valeurs de B, indépendamment des autres
attributs. C'est une notion plus avancée, liée à la **4FN**, qu'il
suffit pour l'instant de reconnaître.

Par exemple, un employé peut avoir plusieurs langues parlées et
plusieurs diplômes, indépendamment les uns des autres :

```
MatriculeEmploye →→ LangueParlee
MatriculeEmploye →→ Diplome
```

Cette construction conduit habituellement à créer des tables séparées
pour éviter une explosion combinatoire.

#### Pseudo-dépendances à écarter

Attention aux **fausses DF** ! Le piège classique consiste à considérer
une corrélation observée dans les données comme une dépendance
fonctionnelle. Exemple :

> "Dans ma base, tous les clients de Paris ont le même livreur."

Est-ce que `Ville → Livreur` ? Probablement non : c'est une coïncidence
du jeu de données actuel, pas une règle de gestion. Demandez-vous
toujours : "Cette règle restera-t-elle vraie demain, pour tout nouveau
client ?"

#### Exercice 2

Considérez les attributs suivants pour une gestion de commandes en
ligne :

- `NumCommande`, `DateCommande`, `NumClient`, `NomClient`, `EmailClient`
- `NumProduit`, `LibelleProduit`, `PrixUnitaire`
- `QuantiteCommandee`

Pour chacune des affirmations suivantes, indiquez si la DF est :

1. Élémentaire ou non
2. Directe ou transitive
3. Vraie ou suspecte (pseudo-DF)

a) `NumCommande → DateCommande`
b) `NumCommande → NomClient`
c) `NumClient → EmailClient`
d) `NumCommande, NumProduit → QuantiteCommandee`
e) `LibelleProduit → PrixUnitaire`

##### Correction exercice 2 {collapsible="true"}

**a) `NumCommande → DateCommande`**

- Élémentaire : oui (un seul attribut source)
- Directe : oui (pas d'intermédiaire évident)
- Vraie : oui, le numéro de commande détermine sa date

**b) `NumCommande → NomClient`**

- Élémentaire : oui
- **Transitive** : oui, car `NumCommande → NumClient → NomClient`
- Vraie : oui, mais transitive donc à éviter dans le schéma final

**c) `NumClient → EmailClient`**

- Élémentaire : oui
- Directe : oui
- Vraie : oui, à condition qu'un email soit attribué à un seul client

**d) `NumCommande, NumProduit → QuantiteCommandee`**

- Élémentaire : oui (les deux attributs sont nécessaires)
- Directe : oui
- Vraie : oui, c'est la quantité d'un produit dans une commande donnée

**e) `LibelleProduit → PrixUnitaire`**

- **Suspecte** : le libellé n'est généralement pas unique (deux produits
  différents peuvent avoir le même libellé), et le prix peut évoluer
  dans le temps. C'est plutôt `NumProduit → PrixUnitaire` qui est la
  vraie DF, et encore, sous condition de prix fixe.

```mermaid
graph TB
    A[NumCommande] --> B[DateCommande]
    A --> C[NumClient]
    C --> D[NomClient]
    C --> E[EmailClient]
    A -.->|transitive| D
    F[NumProduit] --> G[LibelleProduit]
    F --> H[PrixUnitaire]
    I["NumCommande + NumProduit"] --> J[QuantiteCommandee]
```

## Exercice final

Une plateforme de cours en ligne souhaite modéliser ses données. Voici
les éléments du métier.

Chaque utilisateur dispose d'un identifiant unique, d'un email (unique
également), d'un nom et d'un mot de passe haché. Les cours possèdent un
code unique, un titre, une description et appartiennent à une catégorie.
Chaque catégorie a un code et un libellé. Un cours est créé par un seul
formateur (qui est un utilisateur particulier). Les cours sont composés
de plusieurs leçons numérotées de 1 à N à l'intérieur d'un cours, chaque
leçon ayant un titre, une durée et un contenu textuel. Un utilisateur
peut s'inscrire à plusieurs cours, et pour chaque inscription on
enregistre la date d'inscription ainsi qu'un pourcentage de progression.
Un utilisateur peut laisser un avis (note de 1 à 5 et commentaire) sur
un cours auquel il est inscrit.

Travail demandé :

1. Listez toutes les dépendances fonctionnelles que vous pouvez extraire
2. Classez-les en : élémentaires/non, directes/transitives,
   simples/composées
3. Repérez les éventuelles DF transitives à signaler

### Correction exercice final {collapsible="true"}

**Étape 1 : extraction des DF brutes**

Pour les utilisateurs :

```
IdUtilisateur → Email, NomUtilisateur, MotDePasseHache
Email → IdUtilisateur, NomUtilisateur, MotDePasseHache
```

L'email étant unique, il constitue aussi une clé candidate, donc il est
aussi déterminant.

Pour les catégories :

```
CodeCategorie → LibelleCategorie
```

Pour les cours :

```
CodeCours → TitreCours, Description, CodeCategorie, IdFormateur
```

Pour les leçons (identifiant relatif : numéro à l'intérieur d'un cours) :

```
CodeCours, NumLecon → TitreLecon, DureeLecon, ContenuLecon
```

Pour les inscriptions :

```
IdUtilisateur, CodeCours → DateInscription, PourcentageProgression
```

Pour les avis :

```
IdUtilisateur, CodeCours → NoteAvis, CommentaireAvis
```

(On suppose qu'un utilisateur laisse au plus un avis par cours.)

**Étape 2 : classification**

| DF | Élémentaire | Type | Forme |
|---|---|---|---|
| `IdUtilisateur → Email, Nom, MotDePasse` | Oui | Directe | Simple |
| `Email → IdUtilisateur, Nom, MotDePasse` | Oui | Directe | Simple (clé alt) |
| `CodeCategorie → LibelleCategorie` | Oui | Directe | Simple |
| `CodeCours → TitreCours, Description, ...` | Oui | Directe | Simple |
| `CodeCours, NumLecon → TitreLecon, ...` | Oui | Directe | **Composée** |
| `IdUtilisateur, CodeCours → DateInscr, ...` | Oui | Directe | **Composée** |
| `IdUtilisateur, CodeCours → NoteAvis, ...` | Oui | Directe | **Composée** |

**Étape 3 : DF transitives**

Plusieurs transitivités existent :

```
CodeCours → CodeCategorie → LibelleCategorie
   ⇒ transitive : CodeCours → LibelleCategorie

CodeCours → IdFormateur → Email, NomUtilisateur
   ⇒ transitives
```

Ces transitivités sont **normales** et **souhaitables** : elles indiquent
que dans le futur MLD, on aura des clés étrangères, et que le
`LibelleCategorie` ne devra **pas** être stocké dans la table `Cours`
(sinon on viole la 3FN).

```mermaid
graph TB
    A[IdUtilisateur] --> B[Email]
    A --> C[NomUtilisateur]
    D[CodeCategorie] --> E[LibelleCategorie]
    F[CodeCours] --> G[TitreCours]
    F --> D
    F --> H[IdFormateur]
    H --> A
    I["CodeCours + NumLecon"] --> J[TitreLecon]
    K["IdUtilisateur + CodeCours"] --> L[DateInscription]
    K --> M[Progression]
```

## Conclusion de la partie

Vous savez désormais reconnaître et classer les dépendances
fonctionnelles. Cette compétence est la **brique fondamentale** sur
laquelle vous allez construire tout votre raisonnement de modélisation.
Une DF correctement identifiée est une promesse de cohérence : elle
traduit une règle de gestion vérifiable, durable, sur laquelle vous
pourrez vous appuyer.

Retenez les points clés :

- Une DF traduit une règle métier, pas une coïncidence d'échantillon
- La typologie (élémentaire, directe, transitive, composée, multivaluée)
  guide vos décisions de modélisation
- Les DF transitives sont des signaux : elles annoncent une décomposition
  à venir
- Une source composée annonce souvent une future table de jonction

Dans la partie suivante, vous découvrirez les **axiomes d'Armstrong**,
qui formalisent les règles de manipulation des DF et vous permettront
de raisonner rigoureusement sur des ensembles de dépendances.

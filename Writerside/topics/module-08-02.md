# La notation Crow's Foot (pattes de corbeau)

## Introduction

Connaissez-vous le pictogramme universel des toilettes qu'on
retrouve dans tous les aéroports du monde, quel que soit le pays ?
La notation Crow's Foot, c'est l'équivalent pour les bases de
données. Partout dans le monde, dans tous les outils, sur tous les
schémas techniques, vous reconnaîtrez ces petits symboles qui se
ressemblent comme deux gouttes d'eau : un trait, une fourche à trois
branches comme une patte d'oiseau, un cercle, parfois une petite
barre.

Cette notation, apparue dans les années 1980 avec les travaux de
Gordon Everest et popularisée par Charles Bachman puis Richard
Barker, s'est imposée pour une raison simple : elle est ultra
compacte et lisible à grande échelle. Là où Chen utilise trois
formes géométriques différentes (rectangle, losange, ovale),
Crow's Foot n'en utilise qu'une seule : le rectangle. Là où MERISE
écrit `(0, n)` en toutes lettres, Crow's Foot dessine deux petits
symboles à l'extrémité du trait. Le résultat tient sur beaucoup
moins d'espace et permet de visualiser des bases de cent tables sur
un seul écran. C'est exactement ce dont a besoin un développeur en
2026 lorsqu'il rétro-modélise une base de production.

### Les symboles fondamentaux et leur sens

Pourquoi des « pattes de corbeau » ? Tout simplement parce que le
symbole signifiant « plusieurs » ressemble visuellement à
l'empreinte laissée par une patte d'oiseau à trois doigts. Ce n'est
pas plus mystérieux que cela. La force pédagogique de cette
notation, c'est que chaque symbole exprime à lui seul deux
informations : la cardinalité minimale **et** la cardinalité
maximale, fusionnées en une seule icône.

Voici le quartet de symboles à mémoriser absolument :

```plantuml
@startuml
skinparam linetype ortho
left to right direction

rectangle "Un et un seul\n(1, 1)\n|| (deux traits)" as a #LightYellow
rectangle "Zéro ou un\n(0, 1)\no| (cercle + trait)" as b #LightYellow
rectangle "Un ou plusieurs\n(1, n)\n|{ (trait + patte)" as c #LightBlue
rectangle "Zéro ou plusieurs\n(0, n)\no{ (cercle + patte)" as d #LightBlue

@enduml
```

La logique est mécanique et géniale. Chaque extrémité d'un trait
porte **deux** marques superposées :

- La marque la plus **proche** de l'entité indique la cardinalité
  maximale : un trait `|` = un seul, une patte `{` = plusieurs.
- La marque la plus **éloignée** de l'entité indique la cardinalité
  minimale : un trait `|` = obligatoire (1 minimum), un cercle
  `o` = facultatif (0 minimum).

Voici un diagramme qui illustre la lecture des quatre combinaisons
sur des exemples concrets :

```mermaid
erDiagram
    PERSONNE ||--|| PASSEPORT : possede
    PERSONNE ||--o| VOITURE : possede_eventuellement
    AUTEUR ||--|{ LIVRE : ecrit
    CLIENT ||--o{ COMMANDE : passe
```

Lecture détaillée de ce diagramme, ligne par ligne :

1. **Personne ↔ Passeport** : `||--||` signifie qu'une personne a
   exactement un passeport, et qu'un passeport appartient à
   exactement une personne. Relation obligatoire des deux côtés.

2. **Personne ↔ Voiture** : `||--o|` signifie qu'une personne
   possède au plus une voiture (zéro ou une), et qu'une voiture
   appartient à exactement une personne. Le cercle `o` autorise
   l'absence.

3. **Auteur ↔ Livre** : `||--|{` signifie qu'un auteur a écrit au
   moins un livre (sinon ce n'est pas un auteur), et qu'un livre
   est écrit par exactement un auteur (modèle simplifié sans
   co-auteur).

4. **Client ↔ Commande** : `||--o{` signifie qu'un client a passé
   zéro ou plusieurs commandes (un client tout neuf peut n'avoir
   rien commandé), et qu'une commande appartient à exactement un
   client.

#### Exemple pratique {id="exemple-pratique-1"}

Modélisons un blog avec auteurs, articles et catégories. Voici les
règles : un auteur écrit plusieurs articles (au minimum un, sinon
il n'est pas auteur), chaque article a un seul auteur, chaque
article appartient à une seule catégorie, et une catégorie peut
contenir plusieurs articles, voire aucun (catégorie créée mais
encore vide).

```mermaid
erDiagram
    AUTEUR ||--|{ ARTICLE : ecrit
    CATEGORIE ||--o{ ARTICLE : classe

    AUTEUR {
        int id_auteur PK
        string nom
        string email
    }
    ARTICLE {
        int id_article PK
        string titre
        string contenu
        int id_auteur FK
        int id_categorie FK
    }
    CATEGORIE {
        int id_categorie PK
        string libelle
    }
```

Trois observations importantes sur ce diagramme :

- Les **attributs** sont notés à l'intérieur des entités, avec leur
  type et un marqueur `PK` (Primary Key) ou `FK` (Foreign Key). On
  bascule ici du conceptuel pur vers une vision plus proche du
  relationnel.
- Le marqueur `FK` (clé étrangère) apparaît **explicitement** dans
  l'entité du côté de la cardinalité unique. C'est une différence
  majeure avec MERISE où la clé étrangère n'apparaît qu'au passage
  au MLD.
- Les associations sont **verbalisées** sur le trait (`ecrit`,
  `classe`), comme dans MERISE.

#### Exercice 1

Vous trouvez sur un wiki d'équipe le diagramme suivant. Traduisez
chaque trait en langage naturel, en énonçant la cardinalité
minimale et maximale de chaque côté de chaque association :

```mermaid
erDiagram
    UTILISATEUR ||--o{ COMMENTAIRE : poste
    ARTICLE ||--|{ COMMENTAIRE : recoit
    UTILISATEUR ||--o| PROFIL : possede
```

##### Correction exercice 1 {collapsible="true"}

Traduisons chaque ligne avec précision :

1. **`UTILISATEUR ||--o{ COMMENTAIRE`** :
   - Côté utilisateur : `||` = un et un seul. Donc un commentaire
     est posté par exactement un utilisateur.
   - Côté commentaire : `o{` = zéro ou plusieurs. Donc un
     utilisateur peut poster zéro, un ou plusieurs commentaires.

2. **`ARTICLE ||--|{ COMMENTAIRE`** :
   - Côté article : `||` = un et un seul. Donc un commentaire
     concerne exactement un article.
   - Côté commentaire : `|{` = un ou plusieurs. Donc un article a
     au moins un commentaire (cette règle est suspecte
     sémantiquement : pourquoi un article ne pourrait-il pas être
     sans commentaire ? À discuter avec le métier !).

3. **`UTILISATEUR ||--o| PROFIL`** :
   - Côté utilisateur : `||` = un et un seul. Donc un profil
     appartient à exactement un utilisateur.
   - Côté profil : `o|` = zéro ou un. Donc un utilisateur peut
     avoir un profil détaillé ou ne pas en avoir (typiquement un
     utilisateur qui ne l'a pas encore renseigné).

**Point pédagogique important** : si une cardinalité vous semble
étrange à la lecture, c'est souvent qu'il y a une question à poser
au métier. La cardinalité minimale `1` sur les commentaires d'un
article ressemble à une erreur de modélisation : la plupart des
plateformes acceptent les articles sans commentaire.

### Le piège majeur : l'inversion de lecture par rapport à MERISE

Avez-vous déjà essayé de conduire en Angleterre après des années en
France ? Tout fonctionne comme avant, sauf un détail crucial : le
côté de la route. Au début, vous tournez à droite par réflexe, et
hop, contresens. Le passage de MERISE à Crow's Foot, c'est
exactement la même expérience. Tout est familier, sauf un détail
qui fait trébucher tous les débutants : **la position de la
cardinalité s'inverse**.

En MERISE, vous lisez : « depuis l'entité A, combien d'occurrences
de B ? La réponse se trouve **du côté de B** ». Cardinalité au
plus près du dépendant. En Crow's Foot, c'est l'inverse : la
cardinalité de A est posée **du côté de A**. C'est la même
information, mais physiquement placée à l'envers sur le diagramme.

Voici une illustration visuelle de ce piège, sur le même exemple
« un client passe des commandes » :

```mermaid
flowchart LR
    subgraph MERISE
        direction LR
        M1[CLIENT] ---|0,n| M2{passe}
        M2 ---|1,1| M3[COMMANDE]
    end
```

En MERISE, la cardinalité `0,n` est dessinée **côté association**,
juste après l'entité CLIENT. Elle se lit « un client passe entre 0
et n commandes ». La cardinalité concerne **CLIENT** mais elle est
écrite côté association.

```mermaid
erDiagram
    CLIENT ||--o{ COMMANDE : passe
```

En Crow's Foot, c'est l'inverse. La patte d'oie `o{` est dessinée
**côté COMMANDE**. Elle signifie pourtant la même chose : « un
client peut avoir 0 ou plusieurs commandes ». La cardinalité
concerne **CLIENT**, mais elle est physiquement placée du côté de
**COMMANDE**.

Pour ne plus jamais vous tromper, mémorisez cette règle simple :

<tip>
En Crow's Foot, on dessine **le résultat de la question**, pas
**la source de la question**. La patte d'oie côté COMMANDE répond à
la question « pour un client, combien de commandes ? ». La réponse
(plusieurs) est dessinée côté commandes. Inversement, en MERISE, on
dessine **où on pose la question**, pas où on lit la réponse.
</tip>

Voici un tableau de correspondance directe que vous pouvez imprimer
et garder sous les yeux pendant vos premiers exercices :

| MERISE côté A | Crow's Foot côté B | Sens                          |
|---------------|--------------------|-------------------------------|
| (0,1)         | `o|`               | A possède 0 ou 1 B            |
| (1,1)         | `||`               | A possède exactement 1 B      |
| (0,n)         | `o{`               | A possède 0 à plusieurs B     |
| (1,n)         | `|{`               | A possède 1 à plusieurs B     |

#### Exemple pratique {id="exemple-pratique-2"}

Convertissons un MCD MERISE simple vers Crow's Foot, en explicitant
chaque étape pour ancrer le réflexe d'inversion. Voici le MCD de
départ :

```mermaid
flowchart LR
    A[CLIENT] ---|1,n| B{passe}
    B ---|1,1| C[COMMANDE]
    C ---|1,n| D{contient}
    D ---|0,n| E[PRODUIT]
```

Lecture du MCD MERISE : un client passe **entre 1 et n** commandes
(donc obligatoirement au moins une) ; une commande appartient à
**exactement un** client ; une commande contient **entre 1 et n**
produits ; un produit peut être commandé **0 ou plusieurs** fois.

Voici la conversion en Crow's Foot. Chaque cardinalité change
physiquement de côté :

```mermaid
erDiagram
    CLIENT ||--|{ COMMANDE : passe
    COMMANDE }|--o{ PRODUIT : contient
```

Vérification ligne par ligne :

- MERISE `CLIENT (1,n) -- passe -- (1,1) COMMANDE` devient en
  Crow's Foot `CLIENT ||--|{ COMMANDE`. Le `(1,n)` côté CLIENT
  passe à droite sous forme de `|{`, et le `(1,1)` côté COMMANDE
  passe à gauche sous forme de `||`. **Tout est inversé** par
  rapport à la position d'origine.

- MERISE `COMMANDE (1,n) -- contient -- (0,n) PRODUIT` devient
  `COMMANDE }|--o{ PRODUIT`. Le `(1,n)` côté COMMANDE devient `}|`
  à droite, et le `(0,n)` côté PRODUIT devient `o{` à gauche. Notez
  bien : `}|` du côté COMMANDE signifie « un produit est contenu
  dans 1 ou plusieurs commandes » — la cardinalité de COMMANDE est
  posée côté PRODUIT.

#### Exercice 2

Convertissez le MCD MERISE suivant en notation Crow's Foot. Soyez
particulièrement attentif à l'inversion de chaque cardinalité.

Règles de gestion :

- Une école a plusieurs classes (au moins une), et chaque classe
  appartient à une seule école.
- Une classe est composée de plusieurs élèves (entre 1 et n), et
  un élève appartient à une seule classe à la fois.
- Un élève peut avoir un dossier médical (ou ne pas en avoir), et
  un dossier médical concerne un seul élève.

Produisez le diagramme Crow's Foot complet, puis énoncez à voix
haute chaque cardinalité pour vérifier votre conversion.

##### Correction exercice 2 {collapsible="true"}

Voici la solution complète. Chaque cardinalité a été inversée par
rapport à sa position MERISE.

```mermaid
erDiagram
    ECOLE ||--|{ CLASSE : contient
    CLASSE ||--|{ ELEVE : regroupe
    ELEVE ||--o| DOSSIER_MEDICAL : possede
```

Détail de la conversion pour chaque association :

1. **ECOLE ↔ CLASSE** : MERISE dirait `ECOLE (1,n) -- (1,1)
   CLASSE`. En Crow's Foot, `(1,n)` côté ECOLE devient `|{` à
   droite (côté CLASSE), et `(1,1)` côté CLASSE devient `||` à
   gauche (côté ECOLE). Résultat : `||--|{`.

2. **CLASSE ↔ ELEVE** : exactement le même schéma. Une classe a 1
   à n élèves, un élève appartient à une seule classe. On obtient
   `||--|{`.

3. **ELEVE ↔ DOSSIER_MEDICAL** : MERISE dirait `ELEVE (0,1) -- (1,1)
   DOSSIER_MEDICAL`. Le `(0,1)` côté ELEVE devient `o|` à droite
   (côté DOSSIER_MEDICAL), et le `(1,1)` côté DOSSIER_MEDICAL
   devient `||` à gauche (côté ELEVE). Résultat : `||--o|`.

**Erreur fréquente à éviter** : un débutant écrirait par réflexe
`ELEVE o|--|| DOSSIER_MEDICAL` en mettant les cardinalités du même
côté qu'en MERISE. Cela serait faux : l'élève serait facultatif
pour le dossier (alors qu'un dossier médical doit toujours
concerner un élève), et le dossier serait obligatoire pour l'élève
(alors qu'on dit explicitement que l'élève peut ne pas en avoir).

## Exercice final

Une plateforme de streaming musical vous demande de produire la
documentation technique de sa base de données en notation
Crow's Foot, intégrable à leur wiki Markdown (donc en Mermaid). Le
métier vous a transmis les règles suivantes :

- Un utilisateur a un seul profil personnel (nom, email, date de
  naissance), créé en même temps que son compte donc obligatoire.
- Un utilisateur peut être abonné à un seul plan tarifaire à la
  fois (gratuit, premium, famille). Un plan tarifaire concerne
  forcément plusieurs utilisateurs.
- Un artiste produit plusieurs albums (au moins un, sinon il
  n'apparaît pas dans le catalogue). Un album a un seul artiste
  principal.
- Un album contient plusieurs morceaux (au moins un). Un morceau
  appartient à un seul album.
- Un utilisateur peut écouter un morceau plusieurs fois. Chaque
  écoute est enregistrée avec sa date et le mode d'écoute (en
  ligne, hors-ligne).

Vous devez produire le diagramme Crow's Foot complet en Mermaid,
prêt à coller dans une documentation. Pensez à inclure les
attributs principaux dans les entités (au moins clé primaire,
attribut identifiant lisible, et clés étrangères).

### Correction exercice final {collapsible="true"}

Voici une proposition de diagramme complet et documenté :

```mermaid
erDiagram
    UTILISATEUR ||--|| PROFIL : possede
    PLAN_TARIFAIRE ||--|{ UTILISATEUR : souscrit
    ARTISTE ||--|{ ALBUM : produit
    ALBUM ||--|{ MORCEAU : contient
    UTILISATEUR ||--o{ ECOUTE : effectue
    MORCEAU ||--o{ ECOUTE : concerne

    UTILISATEUR {
        int id_utilisateur PK
        string login
        int id_plan FK
    }
    PROFIL {
        int id_profil PK
        int id_utilisateur FK
        string nom
        string email
        date date_naissance
    }
    PLAN_TARIFAIRE {
        int id_plan PK
        string libelle
        decimal prix_mensuel
    }
    ARTISTE {
        int id_artiste PK
        string nom_scene
    }
    ALBUM {
        int id_album PK
        string titre
        int id_artiste FK
        date date_sortie
    }
    MORCEAU {
        int id_morceau PK
        string titre
        int duree_secondes
        int id_album FK
    }
    ECOUTE {
        int id_ecoute PK
        int id_utilisateur FK
        int id_morceau FK
        datetime date_ecoute
        string mode_ecoute
    }
```

Points de vigilance et justifications pédagogiques :

- **`UTILISATEUR ||--|| PROFIL`** : la double barre des deux côtés
  exprime une association obligatoire et unique des deux côtés.
  Dans une vraie implémentation, on s'interrogerait sur l'intérêt
  d'avoir deux tables séparées plutôt qu'une seule. C'est un cas
  classique de discussion entre conception conceptuelle (où la
  séparation a un sens métier) et conception physique (où la
  fusion peut être plus performante).

- **`PLAN_TARIFAIRE ||--|{ UTILISATEUR`** : le `|{` côté UTILISATEUR
  exprime « un plan a au moins un utilisateur ». C'est une règle
  forte qui dit qu'un plan tarifaire ne peut pas exister sans
  abonné. En production, on assouplirait souvent à `o{` pour
  permettre la création préalable du plan avant sa
  commercialisation.

- **L'entité `ECOUTE`** est une **association porteuse de
  propriétés** transformée en table. C'est typique du passage en
  Crow's Foot où la table de jonction devient une entité de
  premier plan, contrairement à MERISE où l'association reste un
  losange. Cette table peut grossir énormément en production
  (potentiellement des milliards de lignes) : elle exigera des
  index particuliers et possiblement du partitionnement.

- **Vérification de cohérence** : relisez chaque trait et
  prononcez-le à voix haute en français. Si une phrase vous fait
  hésiter (« vraiment ? un album sans aucun morceau, ça n'a pas
  de sens »), votre cardinalité minimale est probablement bien
  posée.

## Conclusion de la partie

Vous savez désormais lire et produire des diagrammes Crow's Foot,
la notation reine de l'industrie moderne. Vous avez intégré le
quartet de symboles fondamentaux (`||`, `o|`, `|{`, `o{`), et
surtout vous avez compris le piège majeur de l'inversion par
rapport à MERISE.

Cette compétence vous rend immédiatement opérationnel face aux
outils les plus répandus : MySQL Workbench, DBeaver, pgAdmin,
dbdiagram.io affichent tous les schémas en Crow's Foot par défaut.
Vous saurez désormais lire un schéma de base de données existant
sans hésitation, ce qui est l'une des premières tâches que vous
confiera n'importe quel employeur lors de votre prise de poste.

Prochaine étape : la notation UML, utilisée par les architectes
logiciels et omniprésente dans les environnements orientés objet.

# TP : Modélisation multi-notation d'une plateforme événementielle

## Introduction

### Contexte du TP

Vous avez été recruté comme stagiaire concepteur dans une jeune
entreprise nommée **EventConnect**, qui développe une plateforme de
gestion d'événements professionnels (conférences, salons,
hackathons). La plateforme permet aux organisateurs de créer des
événements et aux participants de s'inscrire, gérer leur agenda
personnel et noter les sessions auxquelles ils ont assisté.

Votre première mission est délicate : trois interlocuteurs vous
demandent la même information dans trois formats différents.

- Le **product owner** (issu d'un master MIAGE français) veut un
  MCD MERISE classique pour valider la conception avec l'équipe
  métier.
- Les **développeurs backend Java** demandent un diagramme de
  classes UML pour servir de référence à l'implémentation JPA.
- Les **DBA et l'équipe DevOps** veulent un schéma Crow's Foot
  dans dbdiagram.io pour générer le DDL et alimenter la
  documentation de la base.

Vous allez donc produire le même modèle de données dans ces trois
notations, et le valider en générant un script SQL exécutable.

### Objectifs du TP

- Concevoir un MCD MERISE complet à partir de règles de gestion
  exprimées en français
- Convertir ce MCD en notation Crow's Foot (Mermaid) sans erreur
  d'inversion des cardinalités
- Produire le même modèle en diagramme de classes UML
- Générer un script DDL compatible MySQL et PostgreSQL à partir du
  modèle final
- Comparer les trois notations sur un cas concret et identifier
  leurs forces et limites respectives

### Durée estimée

Entre **3 et 4 heures** selon votre familiarité avec les outils.

### Prérequis techniques

- Modules 1 à 7 du présent cours
- Un éditeur de texte ou IDE supportant le Markdown (VS Code,
  Obsidian, ou éditeur en ligne supportant Mermaid)
- Un compte gratuit sur **dbdiagram.io** (optionnel mais
  recommandé)
- Une base de données locale **MySQL ou PostgreSQL** pour tester
  le DDL généré
- Pour les diagrammes UML : MagicDraw, StarUML, ou simplement
  Mermaid `classDiagram`

## Cahier des charges fonctionnel

Après plusieurs entretiens avec la directrice produit, vous avez
recueilli les règles de gestion suivantes. C'est sur cette base
que vous devez modéliser.


Utilisateurs
: La plateforme distingue deux profils : organisateurs et
  participants. Un utilisateur peut être les deux à la fois.
  Chaque utilisateur a un identifiant unique, un email (unique),
  un nom complet, et une date d'inscription.

Événements
: Un événement a un titre, une description, une date de début,
  une date de fin, un lieu (texte libre pour l'instant), et un
  type (conférence, salon, hackathon). Un événement est organisé
  par un et un seul utilisateur. Un utilisateur peut organiser
  zéro ou plusieurs événements.

Sessions
: Un événement est découpé en sessions (talks, ateliers,
  pauses). Chaque session a un titre, une description, un horaire
  de début, une durée en minutes, et une salle (chaîne de
  caractères). Un événement contient au moins une session. Une
  session appartient à exactement un événement.

Intervenants
: Une session peut avoir un ou plusieurs intervenants. Un
  intervenant est un utilisateur de la plateforme (pas une entité
  séparée). Un utilisateur peut intervenir dans plusieurs
  sessions (potentiellement zéro).

Inscriptions
: Un participant peut s'inscrire à un événement. Pour chaque
  inscription, on enregistre la date d'inscription et le statut
  (en attente, confirmée, annulée). Un participant ne peut
  s'inscrire qu'une seule fois à un même événement. Un événement
  peut avoir zéro ou plusieurs inscriptions.

Présences aux sessions
: Un participant inscrit à un événement peut indiquer son
  intention de présence à des sessions précises de cet événement.
  On enregistre alors un statut (intéressé, présent confirmé,
  absent). Une session peut être suivie par zéro à plusieurs
  participants.

Notes et avis
: Après une session, un participant qui y a assisté peut laisser
  une note (entre 1 et 5) et un commentaire textuel. Un même
  participant ne peut noter qu'une seule fois la même session.

Tags d'événement
: Un événement peut être marqué par plusieurs tags (mots-clés)
  pour faciliter la recherche : par exemple « IA »,
  « cybersécurité », « DevOps ». Un tag peut être appliqué à
  plusieurs événements. Le système gère un catalogue global de
  tags réutilisables.


## Étape 1 : Conception du MCD MERISE

### 1.1 Analyse et dictionnaire de données

Avant de dessiner quoi que ce soit, vous devez produire le
dictionnaire de données complet à partir des règles de gestion.
Pour chaque donnée identifiée, listez son code mnémonique, son
libellé, son type (alphanumérique, numérique, date, énumération…)
et son éventuelle taille.

**Livrable attendu** : un tableau Markdown du dictionnaire de
données complet, avec au minimum 20 entrées (vous devriez en
trouver entre 25 et 35 selon votre granularité).

Pour vous aider à démarrer, voici les trois premières lignes :

| Code            | Libellé             | Type         | Taille    |
|-----------------|---------------------|--------------|-----------|
| id_user         | Identifiant user    | Numérique    | -         |
| email           | Adresse email       | Alphanum     | 255       |
| nom_complet     | Nom complet         | Alphanum     | 100       |
| ...             | ...                 | ...          | ...       |

### 1.2 Identification des entités

À partir du dictionnaire, identifiez les entités candidates.
Souvenez-vous : une entité regroupe des propriétés qui partagent
un identifiant commun, et qui ont du sens ensemble dans le monde
réel.

**Livrable attendu** : une liste numérotée des entités identifiées,
avec leurs propriétés rattachées. Indiquez clairement
l'identifiant de chaque entité.

### 1.3 Identification des associations et cardinalités

Pour chaque paire d'entités, déterminez s'il existe une
association entre elles et quel est son nom (verbe ou nom
signifiant). Posez ensuite les cardinalités MERISE format
`(min, max)` de chaque côté de chaque association.

**Livrable attendu** : un diagramme MCD MERISE complet en
Mermaid ou en image, faisant apparaître :

- Toutes les entités avec leurs propriétés et leur identifiant
- Toutes les associations avec leur verbalisation
- Toutes les cardinalités `(min, max)`
- Les associations porteuses de propriétés (notamment
  `Inscription`, `Presence`, `Note`)

### 1.4 Validation du MCD

Relisez votre MCD en énonçant à voix haute chaque cardinalité.
Vérifiez que toutes les règles de gestion sont bien couvertes.
Posez-vous les questions critiques suivantes :

- Une session sans aucun intervenant est-elle possible ? Mon
  modèle l'autorise-t-il ?
- Un utilisateur peut-il intervenir dans une session d'un
  événement auquel il n'est pas inscrit ?
- Un participant peut-il noter une session sans avoir indiqué sa
  présence au préalable ?

Documentez les choix que vous avez faits sur ces points
ambigus en quelques lignes.

## Étape 2 : Conversion en notation Crow's Foot

### 2.1 Conversion mécanique des cardinalités

Reprenez votre MCD et convertissez chaque association en
notation Crow's Foot. **Attention à l'inversion** : la
cardinalité côté entité A en MERISE se dessine côté entité B en
Crow's Foot.

**Livrable attendu** : un diagramme Mermaid `erDiagram` complet,
avec :

- Toutes les entités, leurs attributs et leurs types
- Les marqueurs `PK` (clé primaire) et `FK` (clé étrangère)
- Les marqueurs `UK` (clé unique) sur l'email et le libellé de tag
- La verbalisation de chaque association

### 2.2 Vérification croisée

Pour chaque association de votre diagramme Crow's Foot, énoncez
en français la règle qu'elle exprime et comparez-la à la règle
de gestion d'origine. Notez les éventuels écarts ou
simplifications.

**Livrable attendu** : un tableau de vérification avec trois
colonnes : association, règle exprimée par le diagramme, règle
d'origine. Identifiez les éventuelles incohérences.

## Étape 3 : Conversion en diagramme de classes UML

### 3.1 Production du diagramme UML

À partir du même modèle, produisez maintenant un diagramme de
classes UML en Mermaid `classDiagram` ou avec un outil UML dédié.
Pensez à :

- Utiliser la visibilité privée (`-`) pour tous les attributs
- Préciser les types riches (Long, String, LocalDateTime,
  BigDecimal, énumérations)
- Représenter les énumérations (Statut, Type d'événement) avec
  le stéréotype `<<enumeration>>` si votre outil le permet
- Préciser toutes les multiplicités (`1`, `0..1`, `*`, `1..*`,
  `0..*`)

**Livrable attendu** : un diagramme de classes UML complet.

### 3.2 Comparaison des trois notations

Produisez un tableau comparatif synthétique des trois notations
sur ce cas concret, selon les critères suivants :

- Lisibilité pour un non-technique
- Lisibilité pour un développeur
- Compacité (nombre de lignes / surface du diagramme)
- Capacité à exprimer les contraintes métier fines (ex. : note
  entre 1 et 5, statut limité à une liste)
- Intégration outillage moderne

**Livrable attendu** : un tableau comparatif et une conclusion
de 10 à 15 lignes recommandant une notation pour la
documentation finale du projet, en justifiant ce choix.

## Étape 4 : Génération du DDL et test

### 4.1 Production du script SQL

À partir de votre modèle Crow's Foot, produisez le script DDL
complet de création de la base. Le script doit être compatible
**MySQL ET PostgreSQL**. Si des syntaxes diffèrent, fournissez
les deux versions séparément.

**Livrable attendu** : un script `.sql` contenant :

- Toutes les instructions `CREATE TABLE` avec types adaptés
- Toutes les contraintes : `PRIMARY KEY`, `FOREIGN KEY`,
  `UNIQUE`, `NOT NULL`, `CHECK` (pour les notes 1 à 5 et les
  statuts énumérés)
- Au moins un index supplémentaire que vous jugez pertinent pour
  les performances en lecture (justifiez en commentaire)

### 4.2 Test sur une base réelle

Exécutez votre script sur une instance locale de MySQL ou
PostgreSQL. Insérez ensuite un jeu de données de test :

- 3 utilisateurs
- 2 événements (organisés par des utilisateurs différents)
- 5 sessions réparties entre les deux événements
- 4 tags
- Des liaisons événement-tag (au moins 6 lignes)
- 3 inscriptions de participants
- 2 présences à des sessions
- 1 note avec commentaire

**Livrable attendu** : un script `.sql` d'insertion (`INSERT
INTO`), accompagné de captures d'écran ou d'une trace texte
montrant que l'exécution s'est déroulée sans erreur.

### 4.3 Requêtes de validation

Écrivez au moins **trois requêtes SELECT** qui valident
l'intégrité du modèle :

1. Lister tous les événements avec le nombre de participants
   inscrits (incluant les événements à zéro inscrit).
2. Lister les sessions d'un événement donné avec leurs
   intervenants et la note moyenne reçue.
3. Détecter d'éventuels participants qui ont noté des sessions
   sans s'être inscrits à l'événement (anomalie d'intégrité
   métier que votre modèle devrait empêcher).

**Livrable attendu** : trois requêtes SQL fonctionnelles avec
leur résultat sur votre jeu de test.

## Synthèse finale attendue

Le rendu de ce TP est un dossier comportant :


Dossier de modélisation
: 1. Dictionnaire de données complet (.md)
: 2. MCD MERISE (.md avec Mermaid, ou export PNG)
: 3. Diagramme Crow's Foot (.md avec Mermaid)
: 4. Diagramme UML (.md avec Mermaid classDiagram)
: 5. Tableau de comparaison des notations
: 6. Script DDL compatible MySQL ET PostgreSQL (.sql)
: 7. Script d'insertion de jeu de test (.sql)
: 8. Requêtes de validation et résultats (.sql + .md)
: 9. Note de synthèse (1-2 pages) sur les choix de modélisation
    et les questions ouvertes à clarifier avec le métier


## Correction du TP {collapsible="true"}

La correction complète de ce TP est volumineuse. Vous trouverez
ci-dessous les éléments structurants ; la grille d'évaluation
détaillée sera distribuée séparément en classe.

### Éléments attendus dans le MCD MERISE

Le modèle complet doit comporter au moins les entités suivantes :

- `UTILISATEUR` (id_user, email, nom_complet, date_inscription)
- `EVENEMENT` (id_evt, titre, description, date_debut, date_fin,
  lieu, type)
- `SESSION` (id_session, titre, description, horaire_debut,
  duree_minutes, salle)
- `TAG` (id_tag, libelle)

Et les associations principales :

- `organise` : UTILISATEUR (0,n) — EVENEMENT (1,1)
- `contient` : EVENEMENT (1,n) — SESSION (1,1)
- `intervient` : UTILISATEUR (0,n) — SESSION (0,n)
- `inscription` (porteuse) : UTILISATEUR (0,n) — EVENEMENT (0,n)
  avec attributs `date_inscription`, `statut`
- `presence` (porteuse) : UTILISATEUR (0,n) — SESSION (0,n) avec
  attribut `statut_presence`
- `note` (porteuse) : UTILISATEUR (0,n) — SESSION (0,n) avec
  attributs `note`, `commentaire`
- `marque` : EVENEMENT (0,n) — TAG (0,n)

### Diagramme Crow's Foot complet attendu

```mermaid
erDiagram
    UTILISATEUR ||--o{ EVENEMENT : organise
    EVENEMENT ||--|{ SESSION : contient
    UTILISATEUR }o--o{ SESSION : intervient
    UTILISATEUR ||--o{ INSCRIPTION : effectue
    EVENEMENT ||--o{ INSCRIPTION : recoit
    UTILISATEUR ||--o{ PRESENCE : declare
    SESSION ||--o{ PRESENCE : recoit
    UTILISATEUR ||--o{ NOTE : attribue
    SESSION ||--o{ NOTE : recoit
    EVENEMENT }o--o{ TAG : marque_par
```

### Extrait du DDL compatible

Voici un extrait illustratif du DDL attendu, montrant le
traitement des contraintes critiques :

```sql
-- Compatible MySQL 8+ et PostgreSQL 12+
CREATE TABLE utilisateur (
    id_user SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    nom_complet VARCHAR(100) NOT NULL,
    date_inscription TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE evenement (
    id_evt SERIAL PRIMARY KEY,
    titre VARCHAR(200) NOT NULL,
    description TEXT,
    date_debut TIMESTAMP NOT NULL,
    date_fin TIMESTAMP NOT NULL,
    lieu VARCHAR(255),
    type_evt VARCHAR(20) NOT NULL,
    id_organisateur INTEGER NOT NULL,
    CONSTRAINT fk_evt_organisateur
        FOREIGN KEY (id_organisateur)
        REFERENCES utilisateur(id_user),
    CONSTRAINT chk_type_evt
        CHECK (type_evt IN ('conference', 'salon', 'hackathon')),
    CONSTRAINT chk_dates
        CHECK (date_fin >= date_debut)
);

CREATE TABLE note (
    id_user INTEGER NOT NULL,
    id_session INTEGER NOT NULL,
    note_value INTEGER NOT NULL,
    commentaire TEXT,
    date_note TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_user, id_session),
    CONSTRAINT fk_note_user
        FOREIGN KEY (id_user)
        REFERENCES utilisateur(id_user),
    CONSTRAINT fk_note_session
        FOREIGN KEY (id_session)
        REFERENCES session_evt(id_session),
    CONSTRAINT chk_note_range
        CHECK (note_value BETWEEN 1 AND 5)
);
```

Remarquez les contraintes `CHECK` qui implémentent les règles
métier exprimées par le UML mais non transcriptibles directement
en DDL standard : plage de notes, énumération de types. Ces
contraintes sont **portables** entre MySQL 8+ et PostgreSQL.

### Points d'évaluation principaux


Rigueur de modélisation (40%)
: Couverture complète des règles de gestion, cardinalités
  correctes, identifiants pertinents.

Conversion entre notations (25%)
: Inversion correcte des cardinalités MERISE/Crow's Foot,
  équivalence sémantique des trois diagrammes.

Qualité du DDL (20%)
: Compatibilité MySQL/PostgreSQL effective, contraintes
  d'intégrité, choix de types adaptés.

Synthèse et recul professionnel (15%)
: Identification des ambiguïtés, justification des choix,
  recommandation argumentée.


### Variantes de modélisation acceptables

Plusieurs modélisations sont défendables. Notamment :

- La distinction entre **organisateur** et **participant** peut
  être traitée par un attribut booléen (`is_organisateur`), une
  table de rôles séparée, ou une simple absence de modélisation
  explicite (un utilisateur est tout ce qu'il fait).

- La gestion des **tags** peut être unifiée à un catalogue global
  partagé (choix retenu ici) ou propre à chaque organisateur. Le
  second choix multiplie les doublons et est généralement
  déconseillé pour la recherche transversale.

- La notation des **sessions** peut être étendue à un suivi par
  intervenant (chaque intervenant noté individuellement) plutôt
  qu'une note globale par session. C'est plus complexe mais plus
  riche.

Toute modélisation cohérente, justifiée et complète sera valorisée.

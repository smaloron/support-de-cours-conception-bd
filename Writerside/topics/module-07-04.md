# Considérations transverses

## Introduction

Construire une base, c'est important. La faire vivre dans la
durée, c'est un autre métier. Une base de production n'est jamais
figée : le schéma évolue, les données grossissent, les équipes
changent, les serveurs tombent en panne. Cette partie vous prépare
à la vraie vie professionnelle, celle où la base ne sert pas qu'à
un exercice de cours mais alimente une application réelle, vingt-
quatre heures sur vingt-quatre, sept jours sur sept.

Imaginez que vous êtes pilote d'avion. Savoir décoller et atterrir
ne suffit pas. Il faut aussi entretenir l'appareil, anticiper les
pannes, naviguer en conditions changeantes, coordonner avec
l'équipage. Pour une base de données, c'est pareil. Nous allons
parler sauvegarde, versionnement de schéma et migrations.

### Sauvegarde et plan de reprise

Que feriez-vous si demain matin, la base de production de votre
client était corrompue par une fausse manipulation ? Vous chercheriez
la sauvegarde. Si elle date d'il y a deux semaines, vous êtes mal.
Si elle date d'il y a deux heures, vous respirez. La sauvegarde est
votre filet de sécurité, et c'est elle qui détermine la quantité de
données que vous êtes prêt à perdre.

On distingue plusieurs types de sauvegardes selon ce qu'elles
contiennent :

- **Sauvegarde logique** : un export sous forme de script SQL
  (`mysqldump`, `pg_dump`). Lisible, portable, mais lente sur de
  gros volumes.
- **Sauvegarde physique** : copie des fichiers du SGBD au niveau
  binaire. Beaucoup plus rapide, mais liée à la version exacte du
  SGBD.
- **Sauvegarde incrémentale** : seules les modifications depuis la
  dernière sauvegarde sont enregistrées.

Deux indicateurs essentiels pilotent la stratégie de sauvegarde :

- **RPO** (Recovery Point Objective) : quelle quantité de données
  peut-on se permettre de perdre ? Une heure ? Une journée ? Cinq
  minutes ?
- **RTO** (Recovery Time Objective) : combien de temps faut-il
  pour remettre la base en service après un incident ?

```mermaid
graph LR
    A[Incident] -->|RTO court| B[Reprise rapide]
    A -->|RTO long| C[Reprise lente]
    D[Dernière sauvegarde] -->|RPO court| E[Peu de pertes]
    D -->|RPO long| F[Beaucoup de pertes]
```

Une bonne pratique professionnelle est la règle dite **3-2-1** :
trois copies de chaque donnée, sur deux supports différents, dont
au moins une hors site (cloud, autre datacenter, support
physique).

```sql
-- Exemple : commande shell pour exporter une base MySQL
-- mysqldump -u user -p library > library_backup.sql

-- Exemple : commande shell pour PostgreSQL
-- pg_dump -U user library > library_backup.sql
```

> **Warning** : une sauvegarde qui n'est jamais testée n'est pas
> une sauvegarde. Au moins une fois par trimestre, restaurer la
> sauvegarde sur un environnement de test pour vérifier qu'elle
> est exploitable. C'est une discipline élémentaire trop souvent
> négligée.

### Migrations et versionnement de schéma

Quand vous changez le schéma de votre base après la mise en
production, comment faites-vous ? Vous ouvrez phpMyAdmin et vous
cliquez ? Vous lancez un `ALTER TABLE` à la main sur la base
prod ? Mauvaise idée. Une migration de schéma doit être tracée,
versionnée, reproductible. C'est le rôle des outils de migration.

Un outil de migration de schéma permet d'appliquer et de défaire
des modifications du schéma de manière contrôlée. Chaque
modification est représentée par un fichier (souvent SQL ou un
langage dédié) numéroté ou daté, qui décrit ce qu'il faut faire et
ce qu'il faut défaire.

Les outils les plus répandus :

- **Flyway** (Java, multi-langages) : fichiers SQL versionnés
  (`V1__create_book.sql`, `V2__add_isbn_index.sql`...).
- **Liquibase** (Java) : description en XML, YAML ou JSON, plus
  riche mais plus verbeux.
- **Doctrine Migrations** (PHP/Symfony) : fichiers PHP générés
  automatiquement à partir des entités.
- **Alembic** (Python/SQLAlchemy) : similaire à Doctrine pour
  Python.
- **Knex / TypeORM / Prisma** (JavaScript/TypeScript) : intégrés
  aux frameworks Node.

```mermaid
graph LR
    A[V1 : init] --> B[V2 : add index]
    B --> C[V3 : add author table]
    C --> D[V4 : rename column]
    D --> E[V5 : add comment table]
```

Chaque environnement (développeur local, intégration,
préproduction, production) garde une trace de la dernière migration
appliquée, généralement dans une table spéciale (`schema_version`,
`flyway_schema_history`). Quand on relance le déploiement, l'outil
applique uniquement les migrations manquantes.

#### Exemple pratique {id="exemple-pratique-migration"}

Voici à quoi ressemblerait une migration Flyway pour ajouter une
colonne `genre` à notre table `book` :

Fichier `V3__add_book_genre.sql` :

```sql
ALTER TABLE book
    ADD COLUMN genre VARCHAR(50) NULL;

CREATE INDEX idx_book_genre ON book (genre);
```

L'équipe entière utilise désormais ce fichier. Chaque membre
applique la migration sur sa propre base. Quand on déploie en
production, Flyway l'applique automatiquement. Aucune divergence
n'est possible entre environnements.

> **Tip** : ne JAMAIS modifier une migration déjà appliquée. Si
> vous voulez revenir en arrière ou corriger, créer une nouvelle
> migration `V4__fix_book_genre.sql`. Modifier une migration
> existante désynchronise les environnements et casse l'outil.

### Versionnement et travail en équipe

Vous travaillez à cinq développeurs sur un projet. Chacun a sa
propre base locale. Comment garantir que tout le monde a le même
schéma ? Comment intégrer les modifications des collègues sans
écraser les vôtres ? La réponse est dans l'intégration des
migrations au workflow Git.

Les fichiers de migration sont versionnés dans Git comme n'importe
quel code. Quand un développeur ajoute une migration, il la pousse
sur la branche commune. Les autres développeurs récupèrent la
modification et l'appliquent localement. Le schéma est ainsi
synchronisé en permanence avec le code.

Quelques règles d'or à respecter en équipe :

- **Une migration par fonctionnalité** : éviter les fichiers
  fourre-tout qui regroupent dix changements sans rapport.
- **Migrations idempotentes ou clairement non idempotentes** :
  documenter le comportement.
- **Toujours tester en local avant de pousser** sur la branche
  commune.
- **Coordonner les renommages et suppressions** : ce sont les
  migrations les plus risquées.
- **Penser à la production** : une migration qui prend 30 minutes
  sur une grosse table peut bloquer le déploiement.

```mermaid
sequenceDiagram
    participant Dev as Développeur
    participant Git as Dépôt Git
    participant CI as Intégration continue
    participant Prod as Production
    Dev->>Git: Pousse migration V4
    Git->>CI: Déclenche pipeline
    CI->>CI: Applique migrations sur base de test
    CI->>Prod: Déploiement validé
    Prod->>Prod: Applique migration V4
```

#### Exercice 1

Vous travaillez sur un projet existant, dont la migration la plus
récente est `V12__add_loan_table.sql`. Votre tâche est d'ajouter
une colonne `phone_number` à la table `member`, indexée pour
permettre des recherches rapides. Décrivez précisément la marche à
suivre, étape par étape, et écrivez le contenu du fichier de
migration.

##### Correction exercice 1 {collapsible="true"}

Démarche professionnelle complète :

1. **Récupérer la dernière version du code** depuis Git, sur la
   branche principale.
2. **Créer une nouvelle branche** pour le développement, par
   exemple `feature/member-phone`.
3. **Créer le fichier de migration** numéroté à la suite, ici
   `V13__add_member_phone.sql`.
4. **Rédiger le contenu** en pensant à la fois à MySQL et à
   PostgreSQL si le projet est portable.
5. **Tester localement** : appliquer la migration sur sa base de
   développement, vérifier la structure, faire quelques tests
   fonctionnels.
6. **Committer et pousser** la branche.
7. **Ouvrir une pull request** pour revue par un pair.
8. **Fusionner** après validation et laisser l'intégration continue
   appliquer la migration sur les environnements suivants.

Contenu du fichier `V13__add_member_phone.sql` :

```sql
-- Ajout d'un numéro de téléphone aux membres
ALTER TABLE member
    ADD COLUMN phone_number VARCHAR(20) NULL;

-- Index pour permettre la recherche rapide par téléphone
CREATE INDEX idx_member_phone_number
    ON member (phone_number);
```

Points d'attention :

- Le champ est NULL au départ : on n'a pas encore les numéros des
  membres existants, on ne peut pas imposer NOT NULL d'emblée.
- Le nom de l'index suit la convention `idx_<table>_<colonne>`.
- Pas de DROP ni de RENAME : ce sont des opérations risquées qui
  méritent leur propre migration et une coordination spéciale.

## Exercice final

Vous reprenez en main un projet où le précédent prestataire n'avait
mis en place ni sauvegarde régulière, ni outil de migration. Le
schéma est modifié à la main directement en production. Votre
mission : proposer un plan d'amélioration des pratiques en quatre
axes, avec pour chacun une justification métier (que va-t-on
éviter ou gagner) et une première action concrète à mettre en
oeuvre dans la semaine.

### Correction exercice final {collapsible="true"}

**Axe 1 : mise en place d'une sauvegarde automatisée.**

*Justification* : sans sauvegarde, une erreur humaine ou une panne
matérielle peut faire perdre toutes les données du client. Aucune
entreprise sérieuse ne peut accepter ce risque.

*Action* : configurer un script `pg_dump` ou `mysqldump` quotidien
qui sauvegarde la base sur un stockage distinct du serveur de
production. Ajouter une rotation pour conserver une semaine de
sauvegardes quotidiennes et quatre semaines de sauvegardes
hebdomadaires. Tester immédiatement une restauration sur un
environnement de test.

**Axe 2 : introduction d'un outil de migration de schéma.**

*Justification* : modifier le schéma à la main directement en
production est extrêmement risqué et impossible à tracer. On ne
sait jamais dans quel état exact se trouve la base.

*Action* : choisir un outil adapté à la stack technique (Flyway,
Liquibase, Doctrine selon le langage). Créer une première
migration `V1__baseline.sql` qui reflète le schéma actuel. Toute
modification future passe par un nouveau fichier de migration
versionné.

**Axe 3 : versionnement du schéma dans Git.**

*Justification* : le schéma est aussi du code. Le tracer dans Git
permet l'historique, la revue par les pairs et la collaboration en
équipe.

*Action* : créer un dossier `db/migrations/` à la racine du
projet, y placer les fichiers de migration et le commiter avec le
reste du code. Documenter la procédure dans un fichier README pour
les futurs intervenants.

**Axe 4 : mise en place d'un environnement de préproduction.**

*Justification* : tester les migrations directement en production
est dangereux. Un environnement de préproduction permet de
détecter les problèmes (temps d'exécution, conflits de données)
avant l'impact réel.

*Action* : provisionner un serveur identique en miniature à la
production, restaurer une sauvegarde anonymisée des données, et
y rejouer toutes les migrations avant chaque déploiement.

Synthèse en tableau :

| Axe                        | Risque évité                | Délai     |
|----------------------------|------------------------------|-----------|
| Sauvegarde automatisée     | Perte de données             | 2 jours   |
| Outil de migration         | Schéma incohérent            | 1 semaine |
| Versionnement Git          | Pas de traçabilité           | 2 jours   |
| Préproduction              | Bug en prod                  | 2 semaines|

## Conclusion de la partie

Vous avez maintenant une vision complète du cycle de vie d'une
base de données en production. Sauvegarde, migration, versionnement
ne sont pas des sujets glamour, mais ils font la différence entre
un projet qui dure et un projet qui s'effondre au premier incident.
La maturité technique d'une équipe se mesure beaucoup à la qualité
de ses processus autour de la base, pas seulement au schéma lui-
même.

Vous êtes maintenant prêt à passer à la pratique. Le TP final vous
mettra dans la peau d'un développeur qui doit livrer une base
complète, fonctionnelle, optimisée, sur deux SGBD différents.

# Les trois niveaux d'abstraction

## Introduction

Quand un architecte conçoit un immeuble, il ne dessine pas un seul plan. Il en produit plusieurs : un plan masse qui situe le bâtiment sur le terrain, un plan par étage qui détaille les pièces, un plan électrique, un plan de plomberie, des plans de coupe. Chaque plan répond à une question différente, s'adresse à un interlocuteur différent, et reste cohérent avec les autres. Personne n'imaginerait fusionner tous ces plans en un seul, qui serait illisible.

MERISE applique exactement la même logique aux données. Plutôt que de produire un unique schéma qui mélangerait considérations métier, choix logiques et détails techniques, la méthode impose trois niveaux d'abstraction successifs : conceptuel, logique, physique. Cette séparation est l'une des contributions les plus durables de MERISE à la discipline, et vous la retrouverez dans la plupart des méthodes modernes, sous des noms parfois différents. Cette partie est centrale : maîtriser ces trois niveaux, c'est posséder la grille de lecture qui structurera tout le reste de votre formation et de votre pratique professionnelle.

### Le niveau conceptuel : le quoi

Avez-vous remarqué que lorsqu'un boulanger parle de pâte, de four et de cuisson, il ne se préoccupe pas immédiatement de la marque de son pétrin ni de la puissance électrique de son four ? Il pense d'abord en termes métier : les ingrédients, les étapes, les durées. Ce n'est qu'ensuite, lorsqu'il aménage sa boulangerie, qu'il choisit le matériel qui mettra en œuvre ses recettes. Cette séparation entre le quoi (le métier) et le comment (la mise en œuvre) est exactement celle qu'opère le niveau conceptuel en MERISE.

Le niveau conceptuel décrit les données telles qu'elles existent dans le monde réel du métier, indépendamment de toute technologie. Il répond à la question : quelles informations manipule l'entreprise, et comment ces informations sont-elles reliées entre elles ? À ce niveau, on ne parle ni de table, ni de SQL, ni de SGBD. On parle d'entités du monde réel, comme un client, une commande, un produit, et des relations entre elles. Le vocabulaire utilisé est celui du métier : on évite les termes techniques qui pourraient brouiller la communication avec les utilisateurs.

Cette indépendance technologique est précieuse. Un MCD bien construit aujourd'hui sera encore valide dans dix ans, même si la technologie de stockage a complètement changé. Si l'entreprise décide demain de migrer d'une base relationnelle vers une base orientée document, le MCD reste pertinent comme description du métier. Seuls les niveaux logique et physique seront refaits. Cette pérennité est l'un des arguments forts en faveur de l'investissement dans une modélisation conceptuelle soignée.

Le livrable de ce niveau est le Modèle Conceptuel de Données, ou MCD. Il prend la forme d'un schéma graphique composé d'entités, d'associations et de cardinalités. C'est ce schéma qui sera détaillé tout au long du Module 4 du cours.

```mermaid
flowchart TD
    A[Monde reel metier] --> B[Niveau conceptuel MCD]
    B --> C[Niveau logique MLD]
    C --> D[Niveau physique MPD]
    B -. independant techno .-> B
    C -. independant SGBD .-> C
    D -. specifique SGBD .-> D
    style B fill:#e8f4f8
    style C fill:#fff4e8
    style D fill:#f8e8e8
```

#### Exemple pratique {id="exemple-pratique-conceptuel"}

Pour une plateforme de location de véhicules, le niveau conceptuel pourrait identifier les entités suivantes : CLIENT, VEHICULE, LOCATION, AGENCE. Les associations exprimeraient qu'un client effectue des locations, qu'une location concerne un véhicule, qu'un véhicule appartient à une agence. À ce stade, aucune décision technique n'est prise : ni le SGBD, ni les types de données précis, ni les noms exacts des tables. Le schéma pourrait être présenté tel quel à un responsable d'agence, qui validerait que la représentation correspond bien à son métier. C'est l'objet du dialogue conceptuel.

#### Exercice 1

Une bibliothèque municipale souhaite informatiser le prêt de livres à ses adhérents. À votre avis, quelles sont les trois ou quatre entités principales qu'il faudra représenter au niveau conceptuel ? Pour chacune, citez deux ou trois propriétés métier sans vous préoccuper des types techniques.

##### Correction exercice 1 {collapsible="true"}

L'exercice vise à vous faire raisonner en termes métier, pas techniques. Voici une réponse type qui couvre les principales entités attendues.

L'entité ADHERENT, qui représente les personnes inscrites à la bibliothèque. Ses propriétés métier sont par exemple le nom, le prénom, la date d'inscription, l'adresse, le numéro de téléphone. Notez qu'à ce stade on ne se demande pas si la date sera stockée en DATE ou DATETIME, ni quelle sera la longueur maximale du nom. Ces décisions appartiennent au niveau logique ou physique.

L'entité LIVRE, qui représente les ouvrages de la bibliothèque. Ses propriétés sont le titre, l'auteur, l'année de publication, l'éditeur. À ce stade, on peut hésiter sur le statut de l'auteur : doit-il être une simple propriété du livre, ou une entité à part ? La question relève déjà de la modélisation conceptuelle et se tranchera au moment de construire le MCD.

L'entité EMPRUNT, qui représente l'acte de prêt. Ses propriétés sont la date d'emprunt, la date prévue de retour, la date effective de retour. C'est une entité qui relie un adhérent à un livre, et qui porte des informations propres à l'événement de prêt.

L'entité EXEMPLAIRE serait pertinente si la bibliothèque possède plusieurs copies du même livre. Ses propriétés seraient le numéro d'exemplaire, l'état physique, la date d'acquisition. Cette distinction entre LIVRE comme œuvre intellectuelle et EXEMPLAIRE comme objet physique est typique d'une modélisation soignée.

Le fait de raisonner ainsi, sans aucune préoccupation technique, est exactement le réflexe à acquérir pour le niveau conceptuel.

### Le niveau logique : le comment, indépendamment du SGBD

Si vous savez ce que vous voulez cuisiner et avec quels ingrédients, vous devez ensuite décider comment vous organisez votre cuisine pour préparer le plat efficacement : dans quel ordre vous coupez les légumes, dans quelle casserole vous faites revenir l'oignon, quelle planche vous utilisez pour la viande. Ces décisions concernent l'organisation, pas encore le matériel précis. Le niveau logique en MERISE joue ce rôle : il décrit comment les données du niveau conceptuel seront organisées dans un modèle technique précis, sans encore fixer le SGBD spécifique.

Le niveau logique traduit le MCD dans un formalisme directement implémentable. Dans la pratique actuelle, cela signifie presque toujours le modèle relationnel : on parle alors de Modèle Logique de Données relationnel, ou MLD. Les entités deviennent des tables, les propriétés deviennent des colonnes, les associations sont traduites selon des règles précises en clés étrangères ou en tables associatives. À ce niveau, on introduit le vocabulaire technique : relation, attribut, clé primaire, clé étrangère, tuple.

Cependant, le niveau logique reste indépendant du SGBD spécifique. Un MLD relationnel est exploitable indifféremment par MySQL, PostgreSQL, Oracle, SQL Server ou SQLite. Les types de données utilisés à ce niveau sont des types abstraits comme entier, chaîne de caractères, date, booléen. Les particularités syntaxiques propres à chaque SGBD seront ajoutées au niveau physique.

Notez qu'il existe d'autres formalismes logiques que le modèle relationnel. Si vous ciblez une base orientée document comme MongoDB, le niveau logique sera un schéma documentaire avec ses propres règles. Si vous ciblez une base orientée graphe comme Neo4j, le niveau logique exprimera nœuds et relations typées. Le Module 9 du cours traitera de ces alternatives. Pour l'instant, retenez que le MLD relationnel est le cas le plus fréquent.

```mermaid
flowchart LR
    A[Entite MCD] --> B[Table MLD]
    C[Propriete MCD] --> D[Colonne MLD]
    E[Identifiant MCD] --> F[Cle primaire MLD]
    G[Association MCD] --> H[Cle etrangere MLD]
    G --> I[Table de jonction MLD]
```

#### Exemple pratique {id="exemple-pratique-logique"}

Reprenons l'exemple de la location de véhicules. Le MCD identifiait CLIENT et VEHICULE liés par une association LOCATION. Au niveau logique, cela se traduit ainsi en notation textuelle MERISE :

```text
CLIENT (#id_client, nom, prenom, email, telephone)
VEHICULE (#immatriculation, marque, modele, annee)
LOCATION (#id_location, date_debut, date_fin,
          %id_client, %immatriculation)
```

Le dièse signale la clé primaire, le pourcentage signale une clé étrangère. Ce MLD est encore indépendant du SGBD : aucune mention de VARCHAR, de INT, de UNSIGNED. Il pourrait être implémenté tel quel sur n'importe quel SGBD relationnel, moyennant le choix des types appropriés à chaque colonne.

#### Exercice 2

Dans une école de musique, on souhaite gérer les ELEVES et leurs INSCRIPTIONS à des COURS. Un élève peut être inscrit à plusieurs cours, et un cours accueille plusieurs élèves. À partir de cette description conceptuelle, esquissez le MLD relationnel correspondant en notation textuelle MERISE.

##### Correction exercice 2 {collapsible="true"}

L'énoncé décrit une association de type plusieurs à plusieurs entre ELEVE et COURS, ce qui impose la création d'une table de jonction au niveau logique. Voici le MLD attendu en notation textuelle MERISE :

```text
ELEVE (#id_eleve, nom, prenom, date_naissance, email)
COURS (#id_cours, intitule, niveau, instrument, jour, heure)
INSCRIPTION (#id_eleve, #id_cours, date_inscription)
```

Plusieurs points méritent attention dans cette correction.

La table INSCRIPTION résulte de la traduction de l'association plusieurs à plusieurs. Sa clé primaire est composée des deux identifiants id_eleve et id_cours, ce qui garantit qu'un même couple élève-cours ne peut être inséré deux fois. Les deux colonnes id_eleve et id_cours sont à la fois clés primaires et clés étrangères, ce qui est noté ici simplement par le dièse devant chacune.

La propriété date_inscription a été ajoutée à la table INSCRIPTION. Elle représente une information propre à l'acte d'inscription, qui n'aurait sa place ni dans ELEVE ni dans COURS. Si l'énoncé n'avait pas suggéré cette information, on aurait pu ne créer la table INSCRIPTION qu'avec les deux clés. Mais en pratique, on documente toujours au moins la date d'enregistrement de la relation.

Les autres propriétés ont été placées dans les entités auxquelles elles appartiennent naturellement : nom et prénom de l'élève dans ELEVE, intitulé et horaires du cours dans COURS. On évitera de mettre l'instrument dans ELEVE même si chaque élève suit en général un seul instrument : cette information appartient au cours, et l'élève en hérite via l'inscription.

Vous remarquerez qu'à aucun moment dans ce MLD on ne mentionne MySQL, PostgreSQL ou un type SQL précis. C'est l'objet du niveau physique de spécifier ces détails.

### Le niveau physique : le comment, sur un SGBD précis

Lorsque vous achetez enfin votre matériel de cuisine, vous choisissez une marque, un modèle, une puissance, des dimensions. Ces décisions dépendent de votre budget, de votre cuisine, de vos habitudes. Deux personnes ayant pourtant le même projet culinaire peuvent faire des choix matériels très différents. Le niveau physique en MERISE joue ce rôle final : il spécifie précisément comment le modèle logique sera implémenté sur un SGBD particulier, avec ses contraintes techniques, ses optimisations, et ses spécificités.

Le niveau physique produit le Modèle Physique de Données, ou MPD. Il prend la forme de scripts SQL DDL (Data Definition Language), exécutables sur le SGBD cible pour créer effectivement la base. À ce niveau, on choisit les types exacts en fonction des particularités du SGBD : VARCHAR(50) ou TEXT pour MySQL, VARCHAR(50) ou TEXT pour PostgreSQL avec des comportements légèrement différents, NUMBER pour Oracle. On choisit aussi les contraintes précises, les comportements référentiels (CASCADE, SET NULL, RESTRICT), les index, les vues, les partitions, les tablespaces.

Les considérations qui guident ces choix au niveau physique sont multiples. La performance attendue dicte la stratégie d'indexation. La fréquence des lectures par rapport aux écritures peut justifier des vues matérialisées ou des index composés. La taille prévue des données conditionne le choix entre INT et BIGINT. L'encodage des caractères, longtemps source de difficultés, doit être fixé explicitement, généralement en utf8mb4 pour MySQL ou UTF8 pour PostgreSQL. La politique de sauvegarde et de migration de schéma fait également partie des préoccupations physiques.

Notez qu'un même MLD peut donner naissance à plusieurs MPD différents selon le SGBD cible. Le passage du logique au physique est donc une étape de spécialisation, là où le passage du conceptuel au logique était une étape de formalisation.

```mermaid
flowchart TD
    A[MLD relationnel] --> B[MPD MySQL]
    A --> C[MPD PostgreSQL]
    A --> D[MPD Oracle]
    A --> E[MPD SQL Server]
    B --> F[CREATE TABLE MySQL specifique]
    C --> G[CREATE TABLE Postgres specifique]
    D --> H[CREATE TABLE Oracle specifique]
    E --> I[CREATE TABLE SQL Server specifique]
```

#### Exemple pratique {id="exemple-pratique-physique"}

Reprenons l'entité CLIENT du MLD vu plus haut. Le passage au MPD pour MySQL et PostgreSQL produit ces scripts SQL très proches mais non identiques :

```sql
-- MySQL
CREATE TABLE client (
    id_client INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    telephone VARCHAR(20)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

```sql
-- PostgreSQL
CREATE TABLE client (
    id_client SERIAL PRIMARY KEY,
    nom VARCHAR(50) NOT NULL,
    prenom VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    telephone VARCHAR(20)
);
```

Notez les différences spécifiques à chaque SGBD : l'AUTO_INCREMENT de MySQL devient SERIAL en PostgreSQL, le UNSIGNED n'existe pas en PostgreSQL, le moteur InnoDB et l'encodage sont des préoccupations propres à MySQL. Ces détails sont absents au niveau logique car ils ne concernent qu'un SGBD particulier.

> Une bonne pratique consiste à conserver le MLD comme document de référence partagé, et à versionner les MPD spécifiques à chaque environnement. Si la base de développement est en SQLite et la production en PostgreSQL, vous aurez deux MPD à maintenir, mais un seul MLD à valider avec le métier.
{style="tip"}

## Exercice final

Une PME française développe en interne une application de gestion des notes de frais pour ses commerciaux. Le chef de projet vous transmet la description suivante du besoin : chaque commercial peut saisir des notes de frais qui contiennent une date, un montant, une catégorie comme repas, transport ou hébergement, et un justificatif scanné. Chaque note de frais doit être validée par le manager du commercial avant remboursement. Les remboursements sont effectués mensuellement et concernent l'ensemble des notes validées du mois.

Pour cet énoncé, identifiez successivement et brièvement ce qui appartiendrait à chacun des trois niveaux d'abstraction. Pour le niveau conceptuel, citez les entités principales et les associations. Pour le niveau logique, indiquez quel type de structure serait utilisée (table simple, table de jonction, etc.). Pour le niveau physique, mentionnez deux ou trois choix techniques que vous auriez à arbitrer pour une implémentation sur MySQL ou PostgreSQL.

### Correction exercice final {collapsible="true"}

Cet exercice de synthèse vous demande de naviguer mentalement entre les trois niveaux, ce qui est exactement le réflexe à acquérir. Voici une réponse complète.

Niveau conceptuel. Les entités principales identifiées sont COMMERCIAL, NOTE_DE_FRAIS, MANAGER et REMBOURSEMENT. La catégorie de note pourrait être une simple propriété de NOTE_DE_FRAIS ou bien une entité CATEGORIE à part entière si elle doit être paramétrable. Les associations expriment qu'un commercial saisit des notes, qu'un manager valide les notes, qu'un remboursement regroupe plusieurs notes validées. Les cardinalités méritent réflexion : une note appartient à un seul commercial, un commercial peut avoir de nombreuses notes ; un remboursement regroupe plusieurs notes mais une note appartient à un seul remboursement. Le manager est une entité particulière qui pourrait être traitée comme un cas particulier de COMMERCIAL via un héritage, ou comme une simple relation hiérarchique au sein des commerciaux. À ce stade, on ne tranche pas immédiatement, on documente ces alternatives pour validation avec le métier.

Niveau logique. Les entités COMMERCIAL, NOTE_DE_FRAIS, REMBOURSEMENT deviennent des tables. La relation hiérarchique commercial-manager peut être implémentée par une auto-référence dans la table COMMERCIAL, via une clé étrangère id_manager pointant vers la même table. La catégorie, si elle est paramétrable, devient une table CATEGORIE référencée par une clé étrangère dans NOTE_DE_FRAIS ; sinon, elle reste une simple colonne avec contrainte CHECK. Le justificatif scanné pose une question de modélisation : stocke-t-on le fichier dans la base sous forme BLOB ou seulement son chemin d'accès vers un stockage externe ? La réponse oriente la structure de la table NOTE_DE_FRAIS. La relation entre NOTE_DE_FRAIS et REMBOURSEMENT est de type plusieurs à un, donc traitée par migration de la clé étrangère id_remboursement dans NOTE_DE_FRAIS.

Niveau physique. Plusieurs arbitrages techniques se posent. Choix du type pour le montant : DECIMAL(10,2) pour éviter les erreurs d'arrondi inhérentes aux types flottants. Choix du type pour la date : DATE suffit si l'heure n'est pas pertinente, DATETIME ou TIMESTAMP sinon. Comportement référentiel sur la suppression d'un commercial : très probablement RESTRICT pour interdire la suppression d'un commercial qui aurait des notes de frais associées, afin de préserver l'historique. Encodage : utf8mb4 sur MySQL pour supporter les caractères spéciaux dans les libellés. Indexation : un index sur la date des notes pour accélérer les regroupements mensuels par remboursement, un index sur id_commercial pour les requêtes par utilisateur. Politique de sauvegarde : sauvegarde quotidienne avec rétention de 30 jours, exigée par les obligations comptables qui imposent une traçabilité des notes de frais sur plusieurs années.

Ce que cet exercice montre. Une même description métier de quelques lignes peut occuper plusieurs heures de travail à travers les trois niveaux. Chaque niveau soulève des questions propres, et chaque réponse à ces questions a des conséquences techniques et fonctionnelles. La discipline qu'impose MERISE est précisément de traiter ces questions dans le bon ordre, sans mélanger les préoccupations, ce qui rend le travail plus rigoureux et plus communicable.

## Conclusion de la partie

Vous tenez désormais l'une des clés de lecture les plus utiles de tout le cours. Les trois niveaux d'abstraction conceptuel, logique et physique structurent la démarche MERISE et garantissent une séparation propre des préoccupations. Le niveau conceptuel décrit le métier, indépendamment de toute technologie. Le niveau logique formalise la structure dans un modèle technique précis, souvent relationnel, mais indépendant du SGBD. Le niveau physique spécialise ces choix pour un SGBD donné, avec ses types exacts, ses contraintes, ses optimisations.

Cette séparation présente des bénéfices majeurs : pérennité du conceptuel face aux évolutions technologiques, portabilité du logique d'un SGBD à l'autre, optimisation fine du physique pour chaque environnement. Vous retrouverez cette logique en trois niveaux dans la quasi-totalité des approches modernes de modélisation, parfois sous d'autres noms. La maîtriser dès maintenant vous donne une grille de lecture universelle.

La prochaine partie complète cette fondation théorique par le vocabulaire fondamental que vous devrez manipuler avec aisance pendant tout le reste du cours. Sans ce vocabulaire précis, les discussions techniques resteraient floues.

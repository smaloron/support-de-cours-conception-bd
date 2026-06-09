# Vocabulaire fondamental

## Introduction

Avez-vous déjà assisté à une conversation entre deux médecins et constaté qu'ils utilisaient des termes précis là où le grand public emploierait des mots vagues ? Là où vous diriez « j'ai mal au ventre », un médecin distinguera douleurs épigastriques, hypochondrie droite, fosse iliaque gauche, chacune renvoyant à un diagnostic différent. Cette précision du vocabulaire n'est pas un snobisme professionnel : c'est une condition de l'efficacité, parce qu'elle évite les malentendus et accélère le raisonnement.

La modélisation des données possède son propre vocabulaire, hérité d'un demi-siècle de pratique et de recherche. Confondre une donnée et une information, une entité et une occurrence, un identifiant et une clé primaire est aussi gênant que confondre une artère et une veine pour un médecin. Cette dernière partie du module fixe ce vocabulaire de manière définitive. Vous l'emploierez dans tout le reste du cours, et il vous accompagnera durant toute votre carrière. Prenez le temps de bien assimiler chaque terme : les confusions de vocabulaire sont à l'origine de la majorité des erreurs de modélisation chez les débutants.

### Donnée, information, connaissance

Saviez-vous que ces trois termes, souvent employés comme synonymes dans la vie courante, désignent en réalité trois choses bien distinctes ? Cette confusion n'est pas grave dans une conversation au café, mais elle peut conduire un projet informatique à modéliser de mauvaises choses au mauvais endroit. Clarifier dès maintenant la hiérarchie entre ces concepts vous donnera des repères solides pour la suite.

Une donnée est un fait brut, un élément élémentaire dépourvu de contexte. Le nombre 42, la chaîne de caractères « Dupont », la date 2024-03-15 sont des données. Prises isolément, elles ne signifient rien. Une donnée existe indépendamment de l'usage qu'on en fait. C'est la matière première qu'une base de données stocke.

Une information naît lorsqu'une donnée est mise en contexte et acquiert un sens pour un destinataire. Le nombre 42 devient une information lorsqu'on précise qu'il s'agit du nombre d'années d'un employé. La chaîne « Dupont » devient une information lorsqu'on la rattache au champ « nom du client ». L'information est de la donnée enrichie d'un contexte qui la rend interprétable.

La connaissance va plus loin : elle est l'agrégation de plusieurs informations, l'identification de tendances, de règles, de prévisions. Savoir que les employés de plus de 40 ans représentent 60 % des effectifs de l'entreprise, et que ce ratio augmente d'un point par an, est une connaissance. Elle se construit à partir d'informations, par analyse et synthèse. Les outils de business intelligence et de data science visent à transformer la donnée en connaissance.

```mermaid
flowchart BT
    A[Donnees brutes<br/>42, Dupont, 2024-03-15] --> B[Informations contextualisees<br/>42 ans, M Dupont, embauche le 2024-03-15]
    B --> C[Connaissances synthetisees<br/>50 pourcent des seniors embauches en mars]
    C --> D[Sagesse / decisions<br/>plan de recrutement diversifie]
```

> En modélisation MERISE, vous vous occupez principalement de la couche données et de la couche information. Les couches connaissance et sagesse sont du ressort des outils analytiques, qui exploiteront votre base mais ne la conçoivent pas. Garder cette pyramide en tête vous aide à délimiter votre périmètre de travail.
{style="note"}

#### Exemple pratique {id="exemple-pratique-donnees"}

Considérez cette ligne extraite d'une base de données : `id=145, nom=Martin, date_naissance=1985-07-12`. Sans contexte, ces trois données ne signifient rien. Une fois qu'on précise qu'il s'agit d'un client de la table CLIENT, elles deviennent l'information « Martin, né en 1985, est un client référencé sous le numéro 145 ». Si vous comptez tous les clients de la base nés entre 1980 et 1990, vous produisez la connaissance « notre clientèle compte 35 % de quadragénaires ». Si vous décidez en conséquence de cibler vos campagnes marketing vers cette tranche d'âge, vous transformez cette connaissance en décision. La base stocke uniquement la première couche, mais elle est conçue pour permettre les couches supérieures.

#### Exercice 1

Pour chacun des éléments suivants, classez-le comme donnée, information ou connaissance, et justifiez en une phrase votre choix : la valeur « 75001 » ; le code postal « 75001 » associé à l'adresse d'un client ; le fait que « 60 % de nos clients habitent à Paris » ; le nombre « 18 » ; l'âge minimum requis « 18 ans » pour souscrire à notre service.

##### Correction exercice 1 {collapsible="true"}

La distinction se joue sur la présence ou l'absence de contexte et sur le niveau d'agrégation. Voici la classification attendue.

La valeur « 75001 » seule est une donnée. Hors contexte, elle pourrait être un code postal, un numéro de série, un identifiant, une somme. Aucun sens n'est fixé.

Le code postal « 75001 » associé à l'adresse d'un client est une information. Le contexte (champ code postal, table client) lui donne un sens précis et interprétable.

Le fait que « 60 % de nos clients habitent à Paris » est une connaissance. C'est le résultat d'un calcul agrégé sur de nombreuses informations, et il révèle une caractéristique générale de la clientèle qui peut éclairer des décisions.

Le nombre « 18 » seul est une donnée, exactement comme le nombre 75001.

L'âge minimum requis « 18 ans » pour souscrire au service est une information : le contexte (règle métier, valeur de seuil) lui donne un sens. On pourrait aussi argumenter que c'est une règle de gestion plutôt qu'une information stockée, ce qui ouvre une nuance intéressante. Une règle de gestion peut être stockée comme une information (par exemple dans une table de paramétrage), ou codée directement dans l'application.

Cet exercice vous aide à prendre le réflexe de questionner systématiquement le statut d'un élément lorsque vous discutez de modélisation.

### Entité, occurrence, propriété, attribut, domaine

Si je vous parle de « chien », je désigne un concept général : un mammifère carnivore domestiqué, à quatre pattes, qui aboie. Si je vous parle de « Médor », je désigne un chien particulier, avec son propre âge, son propre poids, son propre maître. La même distinction entre le concept général et l'individu particulier structure la modélisation des données. Comprendre cette dualité est probablement le saut conceptuel le plus important du cours.

Une entité est un concept du monde réel sur lequel on souhaite stocker de l'information. Elle représente une catégorie générale d'objets ou d'événements partageant les mêmes caractéristiques. CLIENT, PRODUIT, COMMANDE, EMPLOYE sont des entités typiques. L'entité est définie par son nom et par l'ensemble des propriétés qu'elle possède. En MERISE, on écrit le nom des entités en majuscules, par convention.

Une occurrence, parfois appelée instance, est un individu particulier de l'entité. Le client numéro 145, prénom Jean, nom Martin, est une occurrence de l'entité CLIENT. Une entité peut compter zéro, une ou des millions d'occurrences. Au niveau conceptuel, on raisonne sur l'entité en général ; au niveau des données stockées, on manipule des occurrences précises.

Une propriété, aussi appelée attribut, est une caractéristique de l'entité. Pour CLIENT, les propriétés sont par exemple nom, prénom, date de naissance, email. Chaque occurrence donne une valeur à chacune des propriétés. Le terme attribut est plutôt employé dans le vocabulaire E/R et UML, tandis que MERISE préfère propriété au niveau conceptuel et colonne au niveau logique. Vous rencontrerez les trois mots et il est utile de les considérer comme synonymes en pratique.

Le domaine d'une propriété est l'ensemble des valeurs autorisées pour cette propriété. Le domaine de la propriété date de naissance est l'ensemble des dates valides du calendrier. Le domaine de la propriété sexe pourrait être {M, F} ou {M, F, NB, N/A} selon le choix métier. Définir explicitement les domaines est une bonne pratique qui prévient des erreurs ultérieures.

```mermaid
classDiagram
    class ENTITE_CLIENT {
        +id_client
        +nom
        +prenom
        +email
        +date_naissance
    }
    class Occurrence_145 {
        id_client = 145
        nom = Martin
        prenom = Jean
        email = jmartin@mail.fr
        date_naissance = 1985-07-12
    }
    class Occurrence_146 {
        id_client = 146
        nom = Dupont
        prenom = Marie
        email = mdupont@mail.fr
        date_naissance = 1990-03-22
    }
    ENTITE_CLIENT <|-- Occurrence_145
    ENTITE_CLIENT <|-- Occurrence_146
```

#### Exemple pratique {id="exemple-pratique-entites"}

Pour une médiathèque, vous identifiez l'entité LIVRE avec les propriétés titre, auteur, année de publication, ISBN, nombre de pages. À un instant donné, la base contient peut-être 12 000 occurrences de cette entité, c'est-à-dire 12 000 livres précis avec chacun ses propres valeurs pour chaque propriété. Le livre numéro 3478, intitulé « Les Misérables », écrit par Victor Hugo en 1862, ISBN 978-2-07-040925-5, 1664 pages, est une occurrence. L'entité, elle, est un schéma générique : c'est le concept de livre tel que la médiathèque le manipule.

```text
Entite LIVRE
    titre : chaine de caracteres
    auteur : chaine de caracteres
    annee_publication : entier entre 1500 et annee_courante
    isbn : chaine de 13 caracteres
    nombre_pages : entier positif

Occurrence n 3478
    titre = Les Miserables
    auteur = Victor Hugo
    annee_publication = 1862
    isbn = 978-2-07-040925-5
    nombre_pages = 1664
```

#### Exercice 2

Pour l'entité EMPLOYE d'une PME, listez cinq propriétés pertinentes, puis pour chacune précisez son domaine de valeurs. Inventez ensuite deux occurrences cohérentes de cette entité, en donnant pour chacune les valeurs de toutes les propriétés.

##### Correction exercice 2 {collapsible="true"}

Voici un exemple de réponse complète qui illustre la démarche.

Définition de l'entité EMPLOYE avec cinq propriétés et leurs domaines.

```text
EMPLOYE
    matricule : chaine de 6 caracteres alphanumeriques
    nom : chaine de 1 a 50 caracteres
    date_naissance : date entre 1940 et il y a 16 ans
    salaire_mensuel : decimal entre SMIC et 50000 euros
    service : code parmi RH, COMPTA, IT, COMMERCIAL, PROD
```

Notez plusieurs points pédagogiques dans cette définition. Le domaine de la date de naissance est borné par des règles métier : un employé doit être majeur (16 ans minimum dans certains cas en France), et un âge supérieur à 80 ans serait suspect. Le salaire est borné par le SMIC en bas (loi française) et par une valeur maximale réaliste pour une PME en haut. Le service est restreint à une énumération fermée, ce qui sera implémenté par une contrainte CHECK au niveau physique ou par une table de référence au niveau logique. Définir ces domaines au niveau conceptuel évite des bugs ultérieurs.

Deux occurrences cohérentes de cette entité.

```text
Occurrence 1
    matricule = E00145
    nom = Martin
    date_naissance = 1985-07-12
    salaire_mensuel = 2850.00
    service = IT

Occurrence 2
    matricule = E00146
    nom = Dupont
    date_naissance = 1992-03-22
    salaire_mensuel = 3200.00
    service = COMPTA
```

Chaque occurrence respecte les domaines définis. Le matricule suit le format alphanumérique de 6 caractères. Les noms sont dans la plage de longueur autorisée. Les dates sont cohérentes avec les bornes d'âge. Les salaires sont supérieurs au SMIC et plausibles. Les services sont dans la liste des valeurs autorisées. Une occurrence qui violerait l'un de ces domaines, par exemple un salaire de 500 euros, devrait être rejetée par la base.

### Identifiant, clé candidate, clé primaire

Comment distingue-t-on deux personnes qui partagent le même prénom et le même nom ? Dans la vie courante, on précise « Jean Martin, celui qui habite à Lyon, pas l'autre ». En informatique, on ne peut pas se contenter de ce genre de précision contextuelle : il faut un mécanisme rigoureux pour identifier de manière unique chaque occurrence. C'est le rôle des identifiants, et MERISE distingue plusieurs notions proches qu'il est important de bien différencier.

Un identifiant est une propriété ou un ensemble de propriétés dont la valeur identifie de manière unique chaque occurrence d'une entité. Pour deux occurrences distinctes, la valeur de l'identifiant est forcément différente. On parle aussi de clé naturelle quand l'identifiant existe déjà dans le monde réel, comme un numéro de sécurité sociale, un ISBN, une plaque d'immatriculation. On parle de clé artificielle ou technique quand on invente un identifiant uniquement pour la base, comme un compteur auto-incrémenté id_client.

Une clé candidate est une propriété ou un ensemble de propriétés qui pourrait servir d'identifiant. Une entité peut avoir plusieurs clés candidates. Pour CLIENT, l'email peut être une clé candidate (chaque client a un email unique), l'identifiant id_client en est une autre, le numéro de sécurité sociale en serait une troisième. Toutes ces propriétés satisfont la propriété d'unicité.

La clé primaire est la clé candidate choisie pour identifier officiellement l'entité dans le modèle. On en choisit une, et on l'utilisera dans tous les liens vers cette entité depuis d'autres entités. En notation MERISE, la clé primaire est soulignée dans le MCD, et précédée d'un dièse dans la notation textuelle du MLD. Les autres clés candidates peuvent rester documentées comme contraintes d'unicité, mais elles ne servent pas de référence pour les associations.

Le choix de la clé primaire suit quelques règles pratiques. Une clé primaire doit être stable : sa valeur ne devrait pas changer au cours de la vie de l'occurrence. C'est pourquoi un nom est rarement choisi comme clé primaire, car il peut changer (mariage, changement d'identité). Une clé primaire doit être courte si possible, pour des raisons de performance. Une clé primaire ne doit jamais être nulle. En pratique, on utilise très souvent une clé artificielle de type entier auto-incrémenté ou UUID, ce qui garantit ces propriétés sans dépendre du métier.

```mermaid
flowchart TD
    A[Entite CLIENT] --> B[Cles candidates]
    B --> C[id_client<br/>artificiel auto-incremente]
    B --> D[email<br/>naturel unique]
    B --> E[numero_securite_sociale<br/>naturel unique national]
    C --> F{Choix de la PK}
    D --> F
    E --> F
    F --> G[Cle primaire choisie : id_client]
    F -.->|autres restent contraintes UNIQUE| D
    F -.->|autres restent contraintes UNIQUE| E
```

#### Exemple pratique {id="exemple-pratique-cles"}

Pour une entité VOITURE d'une concession automobile, plusieurs clés candidates existent : le numéro VIN (Vehicle Identification Number) gravé sur le châssis, la plaque d'immatriculation, et éventuellement un identifiant interne id_voiture créé par la concession. Le VIN est mondialement unique et stable durant toute la vie du véhicule, ce qui en fait une clé naturelle robuste. La plaque, en revanche, change quand le véhicule est revendu ou rapatrié dans un autre pays. L'identifiant interne, créé par auto-incrémentation, est simple et court. La concession choisira souvent ce dernier comme clé primaire, en conservant le VIN comme contrainte d'unicité parce qu'il reste l'identification de référence pour les communications externes (constructeur, assureur).

#### Exercice 3

Pour chacune des entités suivantes, proposez deux clés candidates différentes, dites laquelle vous choisiriez comme clé primaire, et justifiez votre choix : une entité ETUDIANT dans une école, une entité LIVRE dans une bibliothèque, une entité COMMANDE dans un site e-commerce.

##### Correction exercice 3 {collapsible="true"}

Cet exercice classique de modélisation permet de mettre en application les critères de choix d'une clé primaire.

Pour l'entité ETUDIANT, les clés candidates pourraient être le numéro d'étudiant interne attribué par l'école, le numéro INE (Identifiant National Étudiant), et éventuellement l'adresse email institutionnelle. Le choix typique est le numéro d'étudiant interne. Il est court, stable durant tout le cursus, contrôlé par l'école, et indépendant des évolutions de la réglementation. L'INE est une bonne clé candidate mais elle dépend du Ministère de l'Éducation, et son format ou son existence peuvent évoluer. L'email institutionnel est souvent dérivé du nom, ce qui pose un problème en cas de changement de nom de l'étudiant.

Pour l'entité LIVRE dans une bibliothèque, attention à bien distinguer LIVRE comme œuvre intellectuelle et EXEMPLAIRE comme objet physique. Pour LIVRE, les clés candidates sont l'ISBN (International Standard Book Number) et un identifiant interne id_livre. L'ISBN est une norme mondiale très solide pour les livres publiés modernes. On pourrait l'utiliser comme clé primaire, mais en pratique on lui préfère un identifiant interne, car certains livres anciens ou auto-édités n'ont pas d'ISBN, et l'ISBN à 13 caractères est moins performant que l'entier court pour les jointures. Pour EXEMPLAIRE, la clé candidate la plus évidente est un identifiant interne id_exemplaire, car plusieurs exemplaires d'un même ISBN existent.

Pour l'entité COMMANDE dans un site e-commerce, les clés candidates sont le numéro de commande affiché au client (par exemple CMD-2024-0001458) et un identifiant interne id_commande. Le numéro affiché au client est conçu pour être communicable et stable, mais il est plus long et parfois moins performant. L'identifiant interne entier auto-incrémenté est généralement choisi comme clé primaire pour les performances et la simplicité, tandis que le numéro affiché reste une contrainte d'unicité. Cette dualité est extrêmement fréquente : une clé technique pour l'usage interne, une clé naturelle pour la communication.

Retenez le critère essentiel : on préfère une clé primaire artificielle, courte, stable et indépendante du métier. Les clés naturelles restent utiles comme contraintes d'unicité pour préserver les règles du monde réel.

## Exercice final

Une école de langue souhaite informatiser la gestion de ses cours. Voici les informations recueillies lors d'un entretien avec le directeur : « Nous proposons des cours de différentes langues, par exemple anglais, espagnol, mandarin. Chaque cours est dispensé par un enseignant. Un même enseignant peut dispenser plusieurs cours, dans une ou plusieurs langues. Les élèves s'inscrivent à un ou plusieurs cours. Nous voulons connaître pour chaque élève les cours suivis, et pour chaque enseignant les cours dispensés. Chaque cours a une durée hebdomadaire, un niveau, et un nombre maximum d'inscrits. Chaque inscription a une date et un statut (en attente, validée, terminée). Chaque enseignant possède un email institutionnel unique et une spécialité principale. Chaque élève a un numéro d'étudiant interne. »

Pour cet énoncé, identifiez les entités principales, listez pour chacune ses propriétés pertinentes en distinguant les clés candidates, indiquez quelle clé primaire vous choisiriez et pourquoi, et donnez deux occurrences d'exemple pour deux entités différentes. Vous ne dessinez pas encore le MCD complet : le but est de mobiliser le vocabulaire de cette partie sur un cas riche.

### Correction exercice final {collapsible="true"}

Cet exercice mobilise tous les concepts de la partie : entité, propriété, occurrence, identifiant, clé candidate, clé primaire. Voici une correction structurée.

Entités principales identifiées. Trois entités principales se dégagent de l'énoncé : COURS, ENSEIGNANT, ELEVE. L'entité INSCRIPTION, qui relie ELEVE et COURS avec ses propres propriétés (date, statut), peut être traitée soit comme une association porteuse de propriétés au niveau conceptuel, soit comme une entité faible. À ce stade, on la mentionne comme entité potentielle. La LANGUE peut être traitée comme une propriété simple du cours ou comme une entité à part entière selon la richesse du métier ; on optera pour la propriété simple ici, mais on documente l'alternative.

Entité ENSEIGNANT et ses propriétés.

```text
ENSEIGNANT
    id_enseignant : entier (cle candidate, artificielle)
    email : chaine (cle candidate, naturelle, unique)
    nom : chaine
    prenom : chaine
    specialite_principale : chaine ou code
```

Clés candidates : id_enseignant (artificielle, courte, stable) et email (naturelle, unique d'après l'énoncé). Choix de la clé primaire : id_enseignant, car plus courte, plus performante, et indépendante d'un éventuel changement d'email institutionnel. L'email reste contrainte d'unicité.

Entité ELEVE et ses propriétés.

```text
ELEVE
    numero_etudiant : chaine (cle candidate, naturelle interne)
    nom : chaine
    prenom : chaine
    email : chaine (cle candidate eventuelle)
    date_naissance : date
```

Clés candidates : numero_etudiant (naturelle interne) et éventuellement email. Le numero_etudiant est ici unique par construction interne à l'école, court, stable durant le cursus. On peut tout à fait le choisir comme clé primaire, ou bien le doubler d'un id_eleve artificiel selon les usages de l'école. Pour simplifier, retenons numero_etudiant comme clé primaire.

Entité COURS et ses propriétés.

```text
COURS
    id_cours : entier (cle candidate, artificielle)
    intitule : chaine
    langue : code parmi anglais, espagnol, mandarin, autres
    niveau : code parmi A1, A2, B1, B2, C1, C2
    duree_hebdomadaire : entier (en heures)
    nombre_max_inscrits : entier
    id_enseignant : reference vers ENSEIGNANT (cle etrangere)
```

Clé candidate unique évidente : id_cours, artificielle. Pas de clé naturelle robuste car deux cours peuvent avoir le même intitulé, même langue, même niveau, dispensés par des enseignants différents ou à des sessions différentes. La clé primaire est donc id_cours.

Entité INSCRIPTION et ses propriétés.

```text
INSCRIPTION
    numero_etudiant : reference vers ELEVE
    id_cours : reference vers COURS
    date_inscription : date
    statut : code parmi en_attente, validee, terminee
```

Cas particulier : la clé primaire est composée des deux clés étrangères (numero_etudiant, id_cours). Cette structure exprime qu'un même élève ne peut être inscrit qu'une seule fois à un même cours. Si la réalité autorise plusieurs inscriptions successives (par exemple si l'élève redouble), il faudrait ajouter un identifiant artificiel ou inclure la date dans la clé primaire.

Occurrences d'exemple.

```text
ENSEIGNANT - occurrence 1
    id_enseignant = 12
    email = j.smith@ecole-langues.fr
    nom = Smith
    prenom = John
    specialite_principale = anglais

ENSEIGNANT - occurrence 2
    id_enseignant = 13
    email = l.wang@ecole-langues.fr
    nom = Wang
    prenom = Li
    specialite_principale = mandarin

COURS - occurrence 1
    id_cours = 401
    intitule = Anglais des affaires B2
    langue = anglais
    niveau = B2
    duree_hebdomadaire = 3
    nombre_max_inscrits = 12
    id_enseignant = 12
```

Cette correction illustre la richesse du vocabulaire MERISE même sans construire encore un schéma graphique. Distinguer entité et occurrence, clé candidate et clé primaire, propriété et domaine vous donne déjà les moyens d'analyser proprement un cahier des charges. Les modules suivants vous outilleront pour transformer cette analyse en MCD formalisé.

## Conclusion de la partie

Le vocabulaire que vous venez d'acquérir constitue la boîte à outils linguistique sur laquelle reposera tout le reste du cours. Vous distinguez maintenant la donnée brute de l'information contextualisée et de la connaissance synthétisée, ce qui vous aide à délimiter le périmètre d'une base de données. Vous savez ce qu'est une entité, et comment elle se distingue de ses occurrences. Vous savez nommer ses propriétés, définir leur domaine, et reconnaître les clés candidates parmi elles. Vous comprenez la différence entre clé naturelle et clé artificielle, et vous connaissez les critères de choix d'une clé primaire.

Ce vocabulaire vous accompagnera bien au-delà de MERISE. Vous le retrouverez en UML, en E/R, en SQL, et dans les discussions techniques quotidiennes. Le maîtriser avec précision vous différencie immédiatement comme un professionnel capable de raisonner sur les données avec rigueur. Combiné avec la culture méthodologique des parties précédentes, il vous donne tout ce qu'il faut pour aborder concrètement la pratique. Le TP qui suit va vous permettre de mettre en application l'ensemble des notions vues dans ce module sur un cas réel d'analyse.

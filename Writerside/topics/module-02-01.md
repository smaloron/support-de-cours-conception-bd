# Définition et finalité du dictionnaire de données

## Introduction

Si vous arriviez demain dans une entreprise inconnue pour reprendre un
projet de base de données déjà entamé, par où commenceriez-vous ?
Probablement par chercher un document qui répertorie les informations
manipulées et leur signification. Ce document, dans une équipe
rigoureuse, existe quelque part : c'est le dictionnaire de données.

Pensez à un dictionnaire de langue, le Larousse ou le Robert. Il ne
raconte pas d'histoire, ne formule pas d'opinion. Il définit chaque
mot, indique son type grammatical, donne sa prononciation, mentionne
ses synonymes et précise ses différents sens. Le dictionnaire de
données fonctionne de la même manière, mais pour les informations
métier d'une application. Il ne décrit ni le futur modèle conceptuel,
ni les futurs traitements : il prépare le terrain en clarifiant ce que
désignent les mots que tout le monde emploie au quotidien.

Cette partie pose les fondations. Vous y découvrirez ce qu'est
précisément un dictionnaire de données, à partir de quelles sources on
l'alimente, et quelle place il occupe dans la démarche globale de
conception MERISE.

### Définition du dictionnaire de données

Avez-vous déjà essayé d'expliquer un projet technique à un collègue qui
n'a pas assisté aux mêmes réunions que vous ? Vous découvrez très vite
que les mots évidents pour vous ne le sont pas pour lui. Le dictionnaire
de données existe précisément pour que cette situation ne se produise
plus à l'intérieur d'un projet.

Un dictionnaire de données est un référentiel structuré qui recense
l'ensemble des informations manipulées par un système d'information.
Pour chaque donnée, il précise son nom, sa signification métier, son
format technique, ses contraintes éventuelles et sa source. C'est un
inventaire, mais un inventaire intelligent : il ne se contente pas de
lister, il définit et clarifie. La définition d'une donnée n'est jamais
laissée à l'interprétation de chacun.

Le dictionnaire poursuit plusieurs objectifs convergents. Premièrement,
établir un vocabulaire commun entre tous les acteurs du projet, qu'ils
soient développeurs, analystes, chefs de projet ou utilisateurs finaux.
Deuxièmement, servir de matière première à la construction du Modèle
Conceptuel de Données : sans dictionnaire propre, le MCD est aveugle.
Troisièmement, constituer le socle de la documentation technique qui
suivra l'application pendant toute sa durée de vie.

Voici une représentation simplifiée de sa structure :

```mermaid
flowchart TD
    A[Sources brutes] --> B[Dictionnaire de donnees]
    B --> C[Code mnemonique]
    B --> D[Designation]
    B --> E[Type et taille]
    B --> F[Nature]
    B --> G[Regles de gestion]
    C --> H[Entree pour le MCD]
    D --> H
    E --> H
    F --> H
    G --> H
```

Un dictionnaire de données possède une caractéristique souvent
sous-estimée : il est **vivant**. Il évolue tout au long du projet. Une
nouvelle réunion métier révèle une donnée oubliée, un cahier des
charges est mis à jour, une règle de gestion se précise. Le
dictionnaire doit suivre ces évolutions et rester la référence à jour.
Considérez-le comme un document de travail collaboratif, pas comme
une livraison figée que l'on archive après validation.

#### Exemple pratique {id="exemple-pratique-1"}

Prenons le cas d'une application de gestion de bibliothèque. Lors d'un
premier entretien avec la responsable, vous notez les informations
suivantes : "titre du livre", "auteur", "date de parution", "ISBN",
"genre", "disponibilité". Voici comment ces données apparaissent dans
un extrait de dictionnaire :

| Code | Désignation | Type | Taille | Nature |
|------|-------------|------|--------|--------|
| ttl_liv | Titre du livre | Alphanumérique | 150 | Élémentaire |
| aut_liv | Auteur du livre | Alphanumérique | 100 | Élémentaire |
| dat_par | Date de parution | Date | - | Élémentaire |
| isbn_liv | ISBN du livre | Alphanumérique | 13 | Élémentaire |
| gen_liv | Genre littéraire | Alphanumérique | 50 | Signalétique |
| dispo_liv | Disponibilité | Booléen | - | Situation |

Cet extrait montre qu'au-delà du simple nom, le dictionnaire ajoute des
informations essentielles pour la suite de la modélisation et pour
l'implémentation finale.

#### Exercice 1

À partir du paragraphe suivant, listez les données candidates pour un
dictionnaire (sans le construire complètement, juste recenser les
termes) :

> Le client passe une commande. Chaque commande contient un ou
> plusieurs articles. Pour chaque article commandé, on enregistre la
> quantité et le prix unitaire au moment de la commande. La commande
> est livrée à une adresse choisie par le client.

##### Correction exercice 1 {collapsible="true"}

Les données candidates extraites du paragraphe sont :

- Client (identifiant et caractéristiques restant à préciser)
- Commande (référence, date probable)
- Article (référence, désignation)
- Quantité commandée
- Prix unitaire au moment de la commande
- Adresse de livraison

Remarquez que certaines données sont des entités candidates (Client,
Commande, Article) plutôt que des propriétés simples. C'est normal à ce
stade : le tri viendra dans le module suivant lors de la construction
des dépendances fonctionnelles. Notez aussi le détail important "prix
unitaire **au moment de la commande**" : cette précision est une
règle de gestion qui sera précieuse plus tard. Le dictionnaire ne se
contente pas de nommer la donnée, il en capture la sémantique.

### Sources d'alimentation du dictionnaire

D'où vient l'information que l'on inscrit dans un dictionnaire ?
Beaucoup d'étudiants pensent qu'il suffit de lire le cahier des
charges. C'est une moitié de réponse seulement.

Dans la réalité d'un projet, les données sont disséminées dans une
constellation de sources hétérogènes. Le cahier des charges fournit la
matière principale, mais reste souvent incomplet ou trop général. Les
entretiens avec les utilisateurs métier révèlent des données implicites
que personne n'avait songé à formaliser. Les documents existants
— bons de commande, factures, formulaires papier, écrans d'une
application à remplacer — fourmillent d'informations utiles. Les
règlements internes, normes sectorielles et obligations légales
imposent leurs propres données obligatoires.

Une bonne pratique consiste à diversifier systématiquement vos sources.
Si vous ne consultez qu'un seul interlocuteur, votre dictionnaire
reflétera son seul point de vue, avec ses angles morts. La direction
voit la vue d'ensemble mais pas le détail opérationnel ; l'opérationnel
connaît chaque cas particulier mais ignore la stratégie ; le service
informatique existant connaît les contraintes techniques mais peut
avoir perdu de vue le besoin initial.

```mermaid
flowchart LR
    A[Cahier des charges] --> Z[Dictionnaire]
    B[Entretiens metier] --> Z
    C[Documents existants] --> Z
    D[Formulaires et ecrans] --> Z
    E[Normes et regles legales] --> Z
    F[Base existante a migrer] --> Z
```

La collecte n'est pas neutre : elle est une activité d'analyste qui
suppose une écoute active, des relances, et un effort permanent de
reformulation. Quand un utilisateur dit "on a besoin du numéro client",
le travail de l'analyste consiste à demander : quel format ? sur
combien de caractères ? est-il attribué par le système ou saisi par
l'utilisateur ? est-il unique ? que se passe-t-il s'il change ? Ce sont
ces questions, souvent agaçantes pour l'interlocuteur, qui font la
qualité finale du dictionnaire.

Un piège classique consiste à se précipiter sur les écrans d'une
application existante en supposant qu'ils représentent fidèlement le
besoin. Ils représentent un compromis historique entre besoin, budget
et technologies disponibles à l'époque de leur création. Ils sont
précieux comme indice, dangereux comme référence absolue.

#### Exemple pratique {id="exemple-pratique-2"}

Imaginons que vous modélisez le système d'information d'un cabinet
médical. Vos sources potentielles incluent :

- Le cahier des charges fourni par le directeur du cabinet
- Des entretiens avec les médecins, les secrétaires et le comptable
- Le formulaire papier d'inscription d'un nouveau patient
- L'écran de prise de rendez-vous du logiciel actuel
- Les obligations RGPD sur les données de santé
- Les normes de la convention médicale en vigueur

Chacune apporte des données différentes. Le formulaire papier révélera
peut-être un champ "personne à prévenir en cas d'urgence" que personne
n'avait mentionné. Le RGPD imposera une donnée "consentement explicite
au traitement des données" qui n'existait dans aucune source initiale.
Sans diversification, ces informations cruciales seraient passées à la
trappe.

#### Exercice 2

Vous démarrez la modélisation d'un système de gestion d'une salle de
sport. Listez au moins cinq sources différentes que vous pourriez
exploiter pour alimenter votre dictionnaire de données, en précisant
pour chacune le type d'information qu'elle vous apporterait
spécifiquement.

##### Correction exercice 2 {collapsible="true"}

Voici des sources pertinentes pour ce contexte :

1. **Cahier des charges du client** : périmètre fonctionnel global,
   contraintes budgétaires et calendrier, intégrations attendues
2. **Entretien avec le gérant** : règles tarifaires, politique
   commerciale, gestion des litiges et impayés
3. **Entretien avec un coach** : informations sur les séances, le
   suivi des adhérents, les niveaux de pratique
4. **Formulaire d'inscription actuel** : données personnelles
   collectées, certificat médical, personne à contacter en urgence
5. **Application de réservation existante** : structure des créneaux,
   capacité des salles, règles d'annulation
6. **Normes sportives et légales** : obligations sur le certificat
   médical, durée de conservation des données, RGPD

Notez que chaque source apporte un éclairage complémentaire. Le gérant
ne pensera pas au certificat médical, le coach ne pensera pas aux
règles d'impayés, le formulaire ne reflétera pas l'évolution
récente du RGPD. La somme des sources fait la richesse du
dictionnaire.

### Place du dictionnaire dans la démarche MERISE

Maintenant que vous savez ce qu'est un dictionnaire de données et d'où
viennent ses entrées, où se situe-t-il exactement dans le grand
parcours qui mène du besoin métier à la base de données finale ?

Le dictionnaire est la **première livraison concrète** d'un projet
MERISE. Il intervient juste après la phase d'analyse du besoin et
constitue la matière première de tout ce qui suivra. Il précède
chronologiquement la construction des dépendances fonctionnelles, la
matrice des DF, le MCD, le MLD et le MPD.

```mermaid
flowchart TD
    A[Analyse du besoin metier] --> B[Dictionnaire de donnees]
    B --> C[Dependances fonctionnelles]
    C --> D[Matrice des DF]
    D --> E[MCD]
    E --> F[MLD]
    F --> G[MPD]
    G --> H[Base en production]
```

Cette position en amont n'est pas anodine. Une erreur ou une omission
dans le dictionnaire se propage mécaniquement dans toutes les étapes
ultérieures. Une donnée oubliée à ce stade peut imposer plusieurs
heures de reprise du MCD, du MLD, du script de création, et parfois
même du code applicatif. À l'inverse, dix minutes de plus consacrées
au dictionnaire en début de projet peuvent économiser des journées de
correction plus tard.

Le dictionnaire entretient une relation particulière avec les autres
artefacts de MERISE : il est **transverse**. Là où le MCD se concentre
sur les données, et où le Modèle Conceptuel de Traitements se concentre
sur les processus, le dictionnaire contient des informations utiles aux
deux. Une règle de gestion notée sur une entrée du dictionnaire pourra
influencer aussi bien le MCD (présence d'une contrainte d'intégrité)
que le MCT (existence d'un traitement de vérification).

Dans certaines équipes, le dictionnaire continue de vivre après la
mise en production de l'application. Il devient alors un référentiel
de données d'entreprise, parfois intégré à un outil de catalogage de
données, et sert à toutes les évolutions futures du système. C'est un
investissement de long terme.

## Exercice final

Vous êtes recruté comme analyste junior dans une start-up qui développe
une plateforme de location de matériel entre particuliers. Le fondateur
vous demande de produire un dictionnaire de données initial à partir
du brief suivant, qu'il vous communique oralement lors de votre premier
jour :

> "Notre plateforme permet à des particuliers de louer leur matériel à
> d'autres particuliers. On a donc des annonceurs, qui mettent en ligne
> du matériel avec photos, description et prix par jour. Et on a des
> locataires, qui peuvent réserver pour une période donnée. À la fin
> de la location, chaque partie note l'autre. On prend une commission
> sur chaque transaction. Évidemment il y a des litiges parfois, et
> notre support doit pouvoir intervenir."

Identifiez au moins quatre sources que vous solliciteriez pour
compléter ce brief, et donnez pour chacune un exemple concret de
donnée qu'elle vous apporterait probablement et qui n'apparaît pas
dans le brief oral.

### Correction exercice final {collapsible="true"}

Le brief oral est riche mais incomplet. Voici comment compléter vos
sources :

**Source 1 : Entretien approfondi avec le fondateur**
Le brief évoque "matériel", "période", "commission" et "litige" sans
préciser leur format ou leurs règles. Cet entretien permettrait de
récupérer par exemple le **taux de commission** appliqué, sa
variabilité selon les catégories de matériel, et ses éventuels
plafonds.

**Source 2 : Étude du site web ou maquette existante**
Si une première version de la plateforme existe déjà, ses pages
révéleront des champs invisibles dans le brief, comme la **catégorie
de matériel** (sport, bricolage, jardinage, etc.), nécessaire pour la
recherche et le filtrage.

**Source 3 : Conditions générales d'utilisation et politique de
confidentialité**
Ces documents légaux imposent leurs propres données obligatoires.
Vous y trouverez par exemple le **consentement explicite au traitement
des données personnelles** ou la **date d'acceptation des CGU**,
totalement absents du brief oral.

**Source 4 : Échange avec le service support, ou simulation de cas
litigieux**
Le brief mentionne les litiges sans en préciser la gestion. Discuter
avec le futur support révélerait des données comme le **statut du
litige** (ouvert, en cours, résolu), la **date d'ouverture**, le
**responsable du dossier** ou les **pièces justificatives jointes**.

**Source 5 : Réglementation des assurances et obligations fiscales**
La location entre particuliers soulève des questions assurantielles et
fiscales. Cela peut imposer des données comme le **numéro de pièce
d'identité** du locataire ou la **mention du montant cumulé annuel**
pour les déclarations fiscales.

Le brief oral apparaît rétrospectivement comme une portion minoritaire
de l'information réellement nécessaire. C'est pourquoi un analyste ne
peut jamais se contenter d'une seule source.

## Conclusion de la partie

Cette première partie a posé les fondations conceptuelles du
dictionnaire de données. Vous avez vu qu'il s'agit d'un référentiel
structuré, vivant, qui aligne les vocabulaires métier et technique et
sert de matière première à toute la modélisation MERISE qui suit. Vous
avez compris que ses sources sont multiples et que les diversifier
est une condition de qualité non négociable. Vous avez enfin situé le
dictionnaire à sa place chronologique exacte dans la démarche : tout
en amont, comme première livraison concrète.

La partie suivante entre dans le vif du sujet opérationnel : comment
extraire effectivement les données d'un document, comment trier le
pertinent du parasite, et comment débusquer les pièges classiques que
sont les synonymes et les homonymes.

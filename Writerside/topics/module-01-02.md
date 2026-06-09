# MERISE : positionnement

## Introduction

Quand vous apprenez à cuisiner, vous découvrez qu'il existe plusieurs traditions culinaires, plusieurs écoles de pensée, plusieurs manières d'organiser une cuisine et d'enchaîner les gestes. Aucune n'est universellement supérieure, mais chacune répond à une culture, à un contexte, à des préférences. Le monde de la modélisation des données fonctionne exactement de la même manière : plusieurs méthodes coexistent, chacune avec sa logique, son vocabulaire, ses outils, et son histoire.

MERISE est l'une de ces méthodes. Vous allez découvrir d'où elle vient, pourquoi elle reste enseignée et utilisée en France quarante ans après sa création, comment elle se positionne par rapport à ses concurrentes internationales comme UML ou les diagrammes Entity/Relationship, et pourquoi votre futur métier vous demandera probablement de connaître plusieurs notations. Cette partie est plus culturelle que technique, mais elle est indispensable pour comprendre ce que vous allez apprendre et le situer dans un paysage plus large.

### La genèse française de MERISE

Connaissez-vous l'origine du mot MERISE ? Beaucoup d'étudiants croient à un acronyme tortueux. La réalité est plus poétique : le merisier est l'arbre dont on greffe les cerisiers pour les rendre robustes. La méthode tire son nom de cette image agricole, choisie par ses concepteurs pour évoquer un socle solide sur lequel les développements ultérieurs peuvent prospérer. Une autre interprétation populaire propose la combinaison Méthode d'Étude et de Réalisation Informatique pour les Systèmes d'Entreprise, mais cette signification est rétrospective.

MERISE est née à la fin des années 1970 en France, dans un contexte particulier. Le gouvernement français lance alors un grand plan d'informatisation des administrations et des grandes entreprises publiques. Il faut une méthode unifiée, capable de structurer des projets de grande ampleur, transmissible à un grand nombre d'analystes, et indépendante des technologies du moment. Une équipe rassemblée autour de Hubert Tardieu, Arnold Rochfeld, René Colletti et d'autres chercheurs et praticiens élabore MERISE entre 1977 et 1979, dans un cadre semi-public. La méthode est publiée sans brevet, ce qui favorise son adoption rapide.

Dans les années 1980, MERISE devient le standard de facto dans l'enseignement français de l'informatique et dans la majorité des projets de systèmes d'information menés par les grandes administrations, les banques, les assurances, et les grandes entreprises industrielles. Cette diffusion massive explique pourquoi, encore aujourd'hui, vous trouverez MERISE dans la quasi-totalité des cursus français de niveau bac+2 à bac+5 en informatique de gestion, et pourquoi de très nombreux schémas en production dans les SI français suivent cette méthode.

```mermaid
timeline
    title Repères chronologiques de MERISE
    1976 : Diagramme E/R de Peter Chen aux Etats-Unis
    1977 : Lancement du chantier MERISE en France
    1979 : Publication des premiers ouvrages de reference
    1985 : MERISE devient standard de fait en France
    1992 : Publication de MERISE 2 avec heritage et CIF
    2000 : UML s adresse a l objet, MERISE reste sur la donnee
    2010 : MERISE coexiste avec ORM et NoSQL
```

#### Exemple pratique {id="exemple-pratique-genese"}

Une grande caisse d'allocations familiales française dispose d'un système central conçu dans les années 1990 selon la méthode MERISE. Les schémas conceptuels originaux, dessinés sur papier puis numérisés, sont encore consultés par les équipes de maintenance d'aujourd'hui pour comprendre la logique des centaines de tables qui structurent les données des allocataires. La pérennité de ces schémas, presque trente ans après leur création, illustre la robustesse d'une bonne modélisation. Un nouveau développeur qui rejoint l'équipe apprend à lire ces schémas en quelques jours, et peut alors intervenir sur le système. Sans cette documentation conceptuelle, l'effort d'apprentissage serait considérable.

#### Exercice 1

Recherchez dans votre entourage professionnel ou via une recherche en ligne deux entreprises françaises connues qui utilisent ou ont utilisé MERISE pour leurs systèmes d'information. Pour chacune, identifiez si possible le secteur d'activité, et formulez une hypothèse sur les raisons qui ont conduit à ce choix méthodologique.

##### Correction exercice 1 {collapsible="true"}

L'exercice ne vise pas une réponse unique mais une démarche d'exploration. Voici quelques exemples typiques que vous pouvez rencontrer.

Les administrations publiques françaises, comme les services fiscaux, la sécurité sociale, Pôle Emploi ou les caisses de retraite, ont massivement adopté MERISE dans les années 1980 et 1990. La raison principale est historique et politique : la méthode étant promue par le ministère de l'Industrie, son adoption était implicitement attendue pour les grands chantiers publics. La continuité documentaire impose aujourd'hui de maintenir cette méthode pour les évolutions des systèmes existants.

Les grandes banques françaises comme la BNP Paribas, le Crédit Agricole ou la Société Générale ont également formé des générations d'analystes à MERISE. Dans ces secteurs, la stabilité réglementaire et la longévité des systèmes d'information rendent essentielle la qualité de la documentation conceptuelle.

Les ESN françaises, dans leur travail pour ces grands comptes, perpétuent la méthode dans la formation de leurs consultants juniors. Cela explique en partie pourquoi MERISE reste enseignée : c'est une compétence directement valorisée sur le marché du travail français.

Plus généralement, retenez que le choix d'une méthode dans une grande organisation est rarement remis en cause une fois qu'elle est adoptée, car la dette documentaire serait colossale. C'est ce phénomène d'inertie qui explique la pérennité de MERISE en France.

### MERISE face à UML et aux approches anglo-saxonnes

Avez-vous déjà voyagé dans un pays où la prise électrique a une forme différente ? Vous savez alors que des technologies équivalentes peuvent suivre des standards incompatibles, simplement parce qu'elles ont été développées dans des contextes différents. La modélisation des données connaît exactement la même situation : selon que vous travaillez dans un environnement franco-européen ou anglo-saxon, vous rencontrerez des notations différentes pour exprimer essentiellement les mêmes idées.

La méthode Entity/Relationship, formalisée par Peter Chen en 1976 dans un article fondateur, est née aux États-Unis et s'est imposée comme standard dans le monde anglo-saxon. Elle utilise des rectangles pour les entités, des losanges pour les associations, et des ovales pour les attributs. Sa déclinaison la plus répandue aujourd'hui, la notation Crow's Foot ou pattes de corbeau, simplifie le dessin et est intégrée dans la plupart des outils de modélisation modernes : MySQL Workbench, pgAdmin, DBeaver, dbdiagram.io. Cette notation présente une particularité importante : les cardinalités s'y lisent du côté opposé par rapport à MERISE, ce qui est source de confusion fréquente pour qui passe de l'une à l'autre.

UML, le Unified Modeling Language, a été standardisé dans les années 1990 par l'OMG. Bien qu'il ne soit pas dédié à la modélisation des données, son diagramme de classes est très souvent utilisé pour représenter des schémas de bases, notamment dans des projets orientés objet. UML offre une grande richesse expressive, intègre nativement l'héritage et les contraintes, et constitue le langage commun de la modélisation logicielle au niveau international. Sa courbe d'apprentissage est plus longue que celle de MERISE.

Là où MERISE se distingue, c'est par sa rigueur formelle dans la phase conceptuelle. La méthode impose une démarche stricte : dictionnaire de données, dépendances fonctionnelles, MCD, puis MLD, puis MPD. Ce passage par étapes garantit une traçabilité du besoin métier jusqu'au code SQL, qualité particulièrement valorisée dans les contextes où la maintenance s'inscrit dans la durée et où les analystes ne sont pas toujours techniciens.

```mermaid
flowchart TD
    A[Modeliser une base] --> B{Contexte}
    B -->|France, gestion| M[MERISE]
    B -->|International, technique| E[E/R Crow s Foot]
    B -->|Projet objet| U[UML class diagram]
    M --> R[Schema relationnel]
    E --> R
    U --> R
    R --> S[SQL DDL]
```

#### Exemple pratique {id="exemple-pratique-comparaison"}

Un même besoin métier, exprimer qu'un client peut passer plusieurs commandes et qu'une commande appartient à un seul client, se traduit ainsi dans les trois notations principales :

```text
MERISE
[CLIENT] --(1,n) passer (1,1)-- [COMMANDE]

E/R Crow s Foot
[CLIENT] ----|<- [COMMANDE]

UML class diagram
[Client] 1 ---- 0..n [Commande]
```

Notez en particulier l'inversion des cardinalités : en MERISE on lit « un client peut passer plusieurs commandes » du côté CLIENT en y inscrivant (1,n), alors qu'en Crow's Foot on inscrit le « plusieurs » du côté COMMANDE. Cette différence anodine à première vue est une source d'erreurs constantes lorsqu'on passe d'une notation à l'autre.

> Ne vous laissez pas piéger par les inversions de cardinalité entre MERISE et la notation Crow's Foot. Prenez systématiquement le réflexe de relire votre schéma à voix haute en commençant par « un X peut être associé à... », c'est la meilleure protection contre les erreurs.
{style="warning"}

#### Exercice 2

Traduisez en notation MERISE la phrase suivante, puis vérifiez votre traduction en la relisant à voix haute : « Dans notre bibliothèque, chaque livre appartient à un et un seul auteur, et un auteur a écrit au moins un livre, parfois plusieurs. »

##### Correction exercice 2 {collapsible="true"}

La traduction en notation MERISE donne le schéma suivant :

```text
[AUTEUR] --(1,n) ecrire (1,1)-- [LIVRE]
```

Lisons à voix haute pour valider.

Côté AUTEUR, la cardinalité (1,n) signifie qu'un auteur écrit au minimum un livre et au maximum plusieurs. Cela correspond exactement à la phrase : « un auteur a écrit au moins un livre, parfois plusieurs ».

Côté LIVRE, la cardinalité (1,1) signifie qu'un livre est écrit par un et un seul auteur, ni zéro, ni plusieurs. Cela correspond à : « chaque livre appartient à un et un seul auteur ».

La cardinalité minimale 1 du côté LIVRE est importante : elle exprime qu'un livre doit obligatoirement avoir un auteur, on ne peut pas insérer un livre orphelin. Si la phrase avait dit « certains livres peuvent ne pas avoir d'auteur connu », nous aurions noté (0,1) du côté LIVRE.

Notez bien la position des cardinalités : (1,n) est inscrit du côté AUTEUR car cette cardinalité concerne ce qu'un auteur peut faire vers des livres. Dans la notation Crow's Foot, le même schéma s'écrirait avec les multiplicités inversées graphiquement, mais le sens reste identique.

### MERISE 2 et ses apports modernes

Saviez-vous que MERISE existe en deux versions ? La méthode originelle des années 1980 a été enrichie dans les années 1990 pour répondre à de nouveaux besoins, notamment l'héritage et les contraintes complexes. Cette version, parfois appelée MERISE 2 ou MERISE étendue, est aujourd'hui la version pratiquée dans la plupart des cours et des outils. La distinction entre MERISE 1 et MERISE 2 n'a pas une importance fondamentale pour vous, mais elle explique pourquoi vous trouverez parfois dans les ouvrages anciens des notations qui semblent incomplètes par rapport à celles que vous utiliserez.

Les apports principaux de MERISE 2 concernent l'expressivité du MCD. La spécialisation et la généralisation, qu'on appelle aussi héritage, permettent de représenter qu'une entité est un cas particulier d'une autre. Un employé peut être un cas particulier de personne, un livre numérique un cas particulier de livre. Cette notion, présente nativement en UML, a été ajoutée à MERISE pour mieux modéliser certains contextes métier.

Les contraintes d'intégrité fonctionnelle, ou CIF, permettent d'exprimer qu'une partie de la clé suffit à déterminer une autre information dans une association. Les contraintes inter-associations, notées X pour exclusion, T pour totalité, XT pour partition, et I pour inclusion, expriment des règles métier qui relient plusieurs associations entre elles. Par exemple, un véhicule est soit en location, soit en vente, mais pas les deux à la fois : c'est une contrainte d'exclusion.

Ces enrichissements seront détaillés dans les modules ultérieurs. Pour l'instant, retenez simplement que MERISE n'est pas une méthode figée, qu'elle a évolué, et que la version moderne couvre l'essentiel des besoins de modélisation que vous rencontrerez en entreprise.

#### Exemple pratique {id="exemple-pratique-merise2"}

Une plateforme de cours en ligne propose deux types de contenus : des cours vidéo et des cours textuels. Tous deux partagent un titre, une date de création, un auteur, mais chacun a des propriétés spécifiques. Le cours vidéo a une durée en minutes et une URL de streaming. Le cours textuel a un nombre de pages et un fichier PDF. En MERISE 1, vous deviez créer deux entités distinctes et dupliquer les propriétés communes. En MERISE 2, vous créez une entité COURS générique avec les propriétés communes, et deux entités spécialisées qui héritent de COURS et ajoutent leurs propres propriétés. Le schéma est plus clair, et la maintenance est facilitée.

## Exercice final

Vous travaillez dans une ESN qui vient de remporter un appel d'offres auprès d'une administration publique française. Le client impose explicitement l'utilisation de MERISE dans son cahier des charges. Votre équipe, jeune et formée principalement à UML et aux diagrammes Crow's Foot, vous demande pourquoi cette contrainte et comment s'y adapter sans tout réapprendre.

Préparez une note technique courte, d'environ une page, à destination de cette équipe. Vous devrez expliquer le contexte de l'imposition de MERISE par le client, présenter brièvement les correspondances principales avec les notations qu'ils connaissent déjà, attirer leur attention sur les pièges habituels notamment l'inversion des cardinalités, et proposer une démarche pragmatique pour produire les livrables attendus tout en exploitant les outils familiers de l'équipe.

### Correction exercice final {collapsible="true"}

Voici un canevas de note technique répondant aux trois questions posées.

Contexte de l'imposition. Les administrations publiques françaises imposent fréquemment MERISE pour des raisons de continuité documentaire et de standardisation interne. Leurs équipes de maintenance, formées à cette méthode depuis des décennies, doivent pouvoir reprendre les livrables sans surcoût d'apprentissage. C'est aussi une garantie de pérennité : MERISE étant publique et stable, les schémas resteront lisibles dans dix ou vingt ans. Cette exigence n'est pas un caprice mais une contrainte de gouvernance des systèmes d'information publics.

Correspondances avec UML et Crow's Foot. Les entités MERISE correspondent aux classes UML ou aux entités Crow's Foot. Les associations MERISE correspondent aux relations UML, parfois représentées comme classes d'association. Les cardinalités MERISE notées (min, max) correspondent aux multiplicités UML notées min..max, mais attention au sens. En MERISE, la cardinalité s'inscrit du côté de l'entité dont on parle, du côté opposé en Crow's Foot. Une cardinalité MERISE (1,n) du côté CLIENT signifie un client peut avoir plusieurs commandes ; en Crow's Foot, c'est le côté COMMANDE qui porte les pattes de corbeau. Cette inversion est la source numéro un d'erreurs lors de la conversion.

Démarche pragmatique pour l'équipe. Plutôt que de tout réapprendre, demandez aux développeurs de modéliser d'abord en notation familière, puis de convertir vers MERISE en utilisant un outil. Looping, JMerise ou MoCoDo permettent de saisir un MCD MERISE rapidement avec un apprentissage de quelques heures. Pour la documentation finale du livrable, prévoyez un exemplaire dans la notation client et conservez en interne la version Crow's Foot pour l'usage quotidien des développeurs. Cette double notation est courante dans les ESN qui travaillent avec des clients institutionnels.

Pièges à éviter. Vérifier systématiquement les cardinalités après conversion, idéalement par lecture à voix haute des phrases métier. Conserver le vocabulaire MERISE dans les livrables, même si l'équipe pense en termes anglo-saxons. Anticiper le fait que le client utilisera MERISE 2 avec héritage et contraintes inter-associations : prévoir une formation courte d'une journée à ces notions spécifiques.

Conclusion à présenter à l'équipe. MERISE n'est pas un retour en arrière, c'est un standard métier. Sa maîtrise élémentaire s'acquiert en quelques jours et constitue un véritable atout dans le contexte français, où une part importante des contrats publics et bancaires l'exige.

## Conclusion de la partie

Cette partie vous a donné la culture nécessaire pour comprendre la place de MERISE dans le paysage international de la modélisation des données. Née en France à la fin des années 1970 dans un cadre semi-public, MERISE s'est imposée dans l'enseignement et dans les grands projets administratifs français. Elle coexiste aujourd'hui avec la notation Entity/Relationship dans sa forme Crow's Foot, dominante au niveau international, et avec UML, plus généraliste mais utilisable pour modéliser des bases de données. MERISE 2 a enrichi la méthode originelle avec l'héritage, les contraintes inter-associations et d'autres notions modernes.

Vous comprenez maintenant pourquoi vous apprenez MERISE plutôt qu'une autre méthode, et pourquoi cette compétence reste précieuse sur le marché français. Vous savez aussi qu'il faudra apprendre à jongler entre plusieurs notations, et que les pièges sont surtout dans les détails comme l'inversion des cardinalités. Avec cette base culturelle, vous êtes prêt à aborder la mécanique propre de MERISE, en commençant par les trois niveaux d'abstraction qui structurent toute la méthode.

# Pourquoi modéliser ?

## Introduction

Imaginez un instant que vous deviez préparer un repas pour vingt personnes sans recette, sans liste de courses, et sans savoir combien il vous reste d'ingrédients dans le placard. Vous improviserez, vous achèterez en double, vous oublierez le dessert, et le résultat sera au mieux décevant, au pire impropre à la consommation. Toute activité complexe qui manipule plusieurs éléments interdépendants demande une préparation, une vue d'ensemble, une organisation.

La construction d'un système d'information n'échappe pas à cette règle. Lorsqu'une application doit gérer des clients, des produits, des commandes, des stocks, des factures, des utilisateurs avec différents rôles, et que tout cela doit rester cohérent, performant et évolutif sur dix ans, vous ne pouvez pas vous contenter d'improviser. Cette partie pose les enjeux : pourquoi prendre le temps de modéliser, alors que la pression sur les délais pousse souvent à coder vite, et que penser à l'architecture des données semble parfois être un luxe ? Vous découvrirez que cette étape, loin d'être un coût, est un investissement aux retombées massives.

### Les conséquences d'une mauvaise conception

Saviez-vous qu'environ un tiers des projets logiciels échouent ou dépassent largement leur budget initial, et que la dette technique liée aux données figure systématiquement parmi les causes principales ? Avant d'aborder les bénéfices de la modélisation, regardons concrètement ce qui se passe quand on s'en passe.

Une base de données mal conçue souffre de trois maux récurrents que la littérature regroupe sous le terme générique d'anomalies. La redondance d'abord : la même information apparaît à plusieurs endroits. Le nom d'un client est dupliqué dans chaque commande, dans chaque facture, dans chaque livraison. Quand ce client change de nom de famille, il faut le mettre à jour partout, et la moindre omission crée une incohérence durable. L'anomalie de mise à jour est cousine de la redondance : modifier une donnée demande de la modifier en plusieurs endroits, et l'oubli est inévitable. L'anomalie d'insertion empêche d'ajouter une information sans devoir en ajouter d'autres artificiellement : impossible d'enregistrer un nouveau produit sans inventer une commande fictive associée, par exemple. L'anomalie de suppression, enfin, fait disparaître des informations utiles en effaçant un enregistrement : supprimer la dernière commande d'un client efface aussi son adresse.

À ces anomalies techniques s'ajoute un coût humain considérable. La dette technique, accumulée par des choix de modélisation hâtifs, ralentit chaque évolution future. Chaque nouvelle fonctionnalité devient un casse-tête, chaque migration une opération chirurgicale, chaque jointure une devinette. Les développeurs perdent du temps à comprendre la structure, les bugs se multiplient, et la confiance dans le système s'érode.

```mermaid
flowchart TD
    A[Modélisation insuffisante] --> B[Redondance des données]
    A --> C[Schéma rigide]
    A --> D[Vocabulaire ambigu]
    B --> E[Anomalies de mise à jour]
    B --> F[Incohérences progressives]
    C --> G[Évolutions coûteuses]
    C --> H[Refonte tardive]
    D --> I[Erreurs métier]
    D --> J[Dette technique]
    E --> K[Perte de confiance]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

#### Exemple pratique {id="exemple-pratique-mauvaise-conception"}

Considérez cette table unique trouvée dans une application réelle, mal conçue dès l'origine pour gérer des commandes :

```text
commandes
---------
id_commande, date, client_nom, client_email, client_adresse,
produit1_nom, produit1_prix, produit1_quantite,
produit2_nom, produit2_prix, produit2_quantite,
produit3_nom, produit3_prix, produit3_quantite,
total
```

Repérez-vous les problèmes ? Si une commande contient quatre produits, où les met-on ? Si un client passe vingt commandes, son adresse est dupliquée vingt fois. Si le prix d'un produit change, quel prix appliquer aux anciennes commandes ? Comment connaître la liste complète des clients sans parcourir toutes les commandes ? Cette structure, fréquente dans les premiers projets, conduit rapidement à une impasse.

#### Exercice 1

Vous reprenez un projet existant. Vous découvrez dans la base une table `employes` qui contient les colonnes suivantes : `id`, `nom`, `prenom`, `service`, `nom_service`, `nom_chef_service`, `telephone_chef_service`. Identifiez au moins trois problèmes liés à cette structure et expliquez pourquoi chacun pose un risque.

##### Correction exercice 1 {collapsible="true"}

Cette table cumule plusieurs défauts caractéristiques d'une absence de modélisation préalable.

Premier problème, la redondance massive. Le nom du service, le nom du chef et son téléphone sont répétés pour chaque employé du même service. Si vingt personnes appartiennent au service Comptabilité, ces trois informations sont stockées vingt fois. Cela gaspille de l'espace et surtout multiplie les risques d'incohérence.

Deuxième problème, l'anomalie de mise à jour. Quand le chef du service Comptabilité change ou change de numéro, il faut mettre à jour les vingt enregistrements. Le moindre oubli laisse une incohérence dans la base, et plus personne ne sait quelle valeur fait foi.

Troisième problème, l'anomalie d'insertion. Comment créer un nouveau service qui ne contient encore aucun employé ? La structure actuelle l'interdit, ou oblige à insérer une ligne employé fictive, ce qui pollue les données.

Quatrième problème, le mélange d'informations distinctes. Un employé et un service sont deux entités différentes du monde réel. Les fusionner dans une même table revient à confondre deux concepts métier, ce qui rend toute évolution douloureuse.

La bonne approche consiste à séparer ces informations en au moins deux tables, une pour les employés et une pour les services, reliées par une référence. C'est exactement ce que la modélisation va nous apprendre à faire systématiquement.

### La place de la modélisation dans le cycle de vie logiciel

Vous est-il déjà arrivé de devoir corriger une erreur dans un texte une fois qu'il est imprimé en mille exemplaires ? La correction d'un caractère, qui aurait pris une seconde sur le brouillon, devient soudain extrêmement coûteuse. Le développement logiciel obéit à la même loi : plus une erreur est détectée tard, plus elle coûte cher à corriger. Et les erreurs de modélisation sont parmi les plus pénalisantes, car elles touchent les fondations sur lesquelles tout le reste est bâti.

Le cycle de vie d'un logiciel comporte plusieurs étapes : analyse des besoins, conception, développement, tests, mise en production, maintenance, évolutions. La modélisation des données se situe dans la phase amont, entre l'analyse des besoins et le développement proprement dit. Elle traduit les exigences métier exprimées en langage naturel par des utilisateurs vers une structure formelle, exploitable par les développeurs et par le SGBD. Cette traduction est un travail intellectuel d'analyse, pas une activité technique.

Le coût relatif des corrections croît de manière exponentielle au fil du cycle. Une erreur détectée pendant la modélisation se corrige en quelques minutes, le temps de redessiner un schéma. La même erreur détectée pendant le développement nécessite de modifier le code, les tests, parfois la base. Détectée en production, elle implique des migrations de données complexes, des indisponibilités, des risques de perte. Détectée par un client, elle implique en plus une atteinte à la réputation.

```mermaid
flowchart LR
    A[Analyse] --> B[Modélisation]
    B --> C[Développement]
    C --> D[Tests]
    D --> E[Production]
    E --> F[Maintenance]
    A -. cout x1 .-> A
    B -. cout x3 .-> B
    C -. cout x10 .-> C
    D -. cout x30 .-> D
    E -. cout x100 .-> E
```

> Une règle empirique souvent citée veut que le coût de correction d'un défaut soit multiplié par dix à chaque étape franchie sans qu'il soit détecté. Les chiffres précis varient selon les études, mais le principe reste valide : investir en amont rapporte massivement.
{style="note"}

#### Exemple pratique {id="exemple-pratique-cycle-de-vie"}

Une start-up développe une plateforme de location de matériel entre particuliers. Sous la pression du time-to-market, l'équipe code directement, sans schéma préalable, en se disant que la base sera ajustée au fur et à mesure. Six mois après le lancement, l'application fonctionne, mais les utilisateurs réclament une fonctionnalité d'évaluation croisée entre locataire et propriétaire. Or la table `transactions` ne distingue pas clairement les deux rôles dans une location. Pour ajouter l'évaluation, il faut restructurer la table, migrer les données existantes, mettre à jour des dizaines de requêtes dans le code, modifier l'API mobile, et le tout sans interruption de service. Trois semaines de travail. Une modélisation correcte au départ aurait coûté une demi-journée.

#### Exercice 2

Un commanditaire vous dit : « Pas la peine de perdre du temps à dessiner des schémas, codez directement, on verra à l'usage. » Préparez en quelques lignes les arguments que vous lui opposerez pour défendre la phase de modélisation, en vous appuyant sur des conséquences concrètes et chiffrables.

##### Correction exercice 2 {collapsible="true"}

Plusieurs angles d'argumentation peuvent être combinés pour convaincre un commanditaire pressé.

Sur le plan économique, rappelez que le coût de correction d'un défaut se multiplie à chaque étape du cycle de vie. Une journée investie en modélisation peut éviter des semaines de refonte ultérieure. Cet argument parle directement au budget du projet.

Sur le plan de la qualité, expliquez que sans modélisation préalable, vous ne pouvez pas garantir l'absence d'anomalies structurelles. Vos données vont progressivement devenir incohérentes, et les bugs liés à ces incohérences sont parmi les plus difficiles à diagnostiquer.

Sur le plan de l'évolutivité, soulignez que les besoins exprimés aujourd'hui ne couvrent jamais tous les besoins futurs. Une modélisation rigoureuse anticipe ces évolutions et rend les modifications futures peu coûteuses. À l'inverse, une base improvisée devient rapidement un frein à toute évolution.

Sur le plan de la communication, mettez en avant que le schéma servira de support de dialogue entre vous, le métier, les développeurs, et les futurs intervenants. Sans ce support, chaque conversation repart de zéro.

Enfin, sur le plan du risque, insistez sur le fait qu'une refonte tardive d'une base de données en production est l'une des opérations les plus dangereuses du métier. Migrations de données, indisponibilité, pertes potentielles : autant de risques qu'une bonne modélisation amont permet d'éviter.

### La modélisation comme outil de communication

Si je vous demande de dessiner une chaise, vous tracerez probablement quatre pieds, une assise, et un dossier. Si je demande la même chose à un menuisier, à un designer industriel et à un kinésithérapeute, chacun produira un dessin différent, axé sur ce qui l'intéresse. Aucun n'aura tort, mais aucun ne se comprendra immédiatement. Dans un projet informatique, ce malentendu se reproduit à grande échelle entre développeurs, chefs de projet, utilisateurs métier, et architectes.

La modélisation des données joue ici un rôle de langage commun. Un schéma MERISE, lisible par un non-technicien moyennant quelques explications, sert de point de référence partagé. Il permet à l'équipe métier de valider que le système comprend correctement ses processus. Il permet aux développeurs de se mettre d'accord sur les structures à manipuler. Il sert de documentation vivante, qu'on peut annoter, faire évoluer, archiver. C'est un objet de dialogue plus que de production technique.

Cette dimension communicationnelle est souvent sous-estimée par les profils techniques, qui voient le modèle comme une étape vers le code. C'est une erreur. Un modèle qui n'est pas compris par les utilisateurs ne reflète pas leur réalité, et un système qui ne reflète pas la réalité métier produit des incohérences en production. Inversement, prendre le temps de présenter le modèle au métier, d'écouter ses remarques, d'ajuster le vocabulaire, garantit que ce qui sera développé correspond à ce qui est attendu.

```mermaid
flowchart TD
    A[Utilisateurs metier] -->|expriment besoins| M[Modele de donnees]
    B[Chef de projet] -->|cadre et arbitre| M
    C[Developpeurs] -->|implementent| M
    D[Architectes] -->|valident techniquement| M
    M -->|sert de reference| A
    M -->|sert de reference| B
    M -->|sert de reference| C
    M -->|sert de reference| D
```

#### Exemple pratique {id="exemple-pratique-communication"}

Lors d'une réunion de cadrage d'une plateforme de e-learning, l'équipe métier parle de « cours », de « sessions », de « modules » et de « parcours ». L'équipe technique entend ces termes comme synonymes. En traçant ensemble un premier MCD au tableau, chacun découvre que les quatre termes désignent en réalité quatre concepts distincts : un cours est un contenu pédagogique abstrait, une session est une instance datée d'un cours, un module est une subdivision du cours, et un parcours regroupe plusieurs cours dans un ordre pédagogique. La modélisation a révélé un quiproquo qui, sans cet exercice, aurait conduit à coder un système incompréhensible pour le métier.

## Exercice final

Vous êtes consulté par une petite association culturelle qui souhaite informatiser la gestion de ses adhésions, de ses événements et des inscriptions de ses adhérents à ces événements. Actuellement, tout est géré dans un unique fichier tableur de seize colonnes, partagé entre trois bénévoles. L'association vous décrit les problèmes suivants : les adhérents qui changent d'adresse ne sont jamais mis à jour partout, certains événements sont créés en double, et personne ne sait combien d'adhérents ont participé à plus de trois événements dans l'année.

Sans encore connaître la méthode MERISE, rédigez en une page une argumentation à destination du président de l'association expliquant pourquoi une démarche de modélisation préalable est indispensable avant de développer une application. Identifiez les trois ou quatre concepts métier en jeu, expliquez comment leur séparation résoudrait les problèmes décrits, et anticipez deux ou trois bénéfices à moyen terme.

### Correction exercice final {collapsible="true"}

Voici un canevas de réponse qui couvre les attentes pédagogiques de l'exercice.

Diagnostic initial. Le fichier tableur actuel mélange trois concepts métier distincts : les adhérents, les événements, et les inscriptions qui lient les deux. Cette confusion est à l'origine des trois problèmes décrits par l'association. Quand un adhérent change d'adresse, l'information n'est mise à jour qu'à un endroit, mais comme elle est dupliquée sur chaque ligne du tableur, les autres lignes restent obsolètes. Quand un événement est créé, rien n'empêche de le saisir deux fois sous des libellés légèrement différents, car le tableur ne sait pas reconnaître qu'un événement est une entité unique. Quand on cherche combien d'adhérents ont participé à plus de trois événements, il faut parcourir manuellement le tableur, regrouper, compter, opération impossible à fiabiliser à la main.

Concepts métier identifiés. Trois entités principales se dégagent : l'adhérent, qui possède des informations propres comme son nom, son adresse, sa date d'adhésion. L'événement, qui possède sa date, son lieu, son intitulé. L'inscription, qui relie un adhérent à un événement avec éventuellement une date d'inscription ou un statut. Cette dernière n'est pas une entité au sens classique mais bien le lien entre les deux premières, et c'est précisément ce lien qui pose problème actuellement.

Bénéfices d'une modélisation. En séparant ces trois concepts, chaque adhérent n'existe qu'une seule fois dans le système. Modifier son adresse devient une opération unique, propagée automatiquement à l'ensemble des inscriptions passées et futures. Chaque événement n'existe qu'une seule fois, ce qui empêche les doublons et permet de compter sans ambiguïté combien d'adhérents y ont participé. Compter le nombre d'événements auxquels un adhérent a participé devient une simple opération sur la table des inscriptions, instantanée et fiable.

Bénéfices à moyen terme. La structure ainsi définie pourra évoluer sans douleur : ajouter une notion de cotisation annuelle, de catégorie d'événement, de tarif différencié, ne demandera que des ajustements localisés. Le système sera prêt à accueillir des fonctionnalités comme l'envoi automatique d'invitations, le suivi statistique des participations, ou l'exportation vers une comptabilité, sans refonte. Enfin, le schéma servira de documentation partagée pour les bénévoles actuels et futurs, garantissant la pérennité du système au-delà des personnes.

Conclusion à présenter au président. Une demi-journée d'analyse et de modélisation préalable évitera des semaines de corrections, des données incohérentes, et des frustrations pour les bénévoles comme pour les adhérents. Ce n'est pas un luxe d'ingénieur, c'est la condition d'un outil utile et durable.

## Conclusion de la partie

Cette première partie a posé les fondations conceptuelles de tout le cours. Vous avez vu que la modélisation des données n'est pas une étape facultative ni un raffinement académique, mais une nécessité économique, technique et humaine. Une mauvaise conception engendre redondance, anomalies et dette technique, dont le coût croît exponentiellement avec le temps. La place de la modélisation, en amont du cycle de vie, en fait le moment idéal pour anticiper et prévenir ces problèmes à moindre coût. Enfin, le modèle de données est aussi un puissant outil de communication entre tous les acteurs d'un projet, technique et métier.

Vous disposez désormais d'une vision claire des enjeux. Les parties suivantes vont vous donner les outils méthodologiques pour répondre à ces enjeux : MERISE comme méthode structurée, ses niveaux d'abstraction, et son vocabulaire précis. Avec ces fondations, vous pourrez aborder ensuite les techniques opérationnelles qui occuperont la majeure partie du cours.

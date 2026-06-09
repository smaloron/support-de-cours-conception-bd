# Conclusion du Module 3

## Récapitulatif des acquis

Au terme de ce module, vous disposez désormais d'un socle théorique et
pratique solide sur les dépendances fonctionnelles. Faisons le bilan de
ce que vous maîtrisez maintenant.

**Sur le plan conceptuel**, vous savez ce qu'est une dépendance
fonctionnelle, vous distinguez clairement la source du but, et vous
identifiez les différents types de DF : élémentaires, directes,
transitives, composées, multivaluées et pseudo-DF. Vous comprenez
pourquoi cette typologie est centrale : chaque type a des conséquences
différentes sur la structure du futur MCD et sur la normalisation à
venir.

**Sur le plan formel**, vous avez assimilé les **axiomes d'Armstrong**
(réflexivité, augmentation, transitivité) ainsi que les règles dérivées
(union, décomposition, pseudo-transitivité). Vous savez les utiliser pour
démontrer la validité d'une DF inférée à partir d'un ensemble donné.

**Sur le plan algorithmique**, vous maîtrisez le calcul de la **fermeture
d'un ensemble d'attributs**. Cet algorithme itératif est un outil
indispensable pour vérifier qu'un attribut ou un groupe d'attributs peut
servir d'identifiant (clé) d'une entité.

**Sur le plan méthodologique**, vous savez construire et exploiter une
**matrice des DF** et un **graphe des DF**. Ces deux outils, bien plus
qu'un exercice scolaire, sont utilisés au quotidien par les architectes
de données et les consultants en conception de SI. Ils transforment un
dictionnaire brut en une représentation structurée révélant entités et
associations.

**Sur le plan pratique**, le cas EventPro vous a confronté à un dossier
réaliste, comparable à ceux que vous rencontrerez en mission. Vous avez
mobilisé l'ensemble du module pour produire une analyse complète,
préludant directement à la conception du MCD.

## Auto-évaluation

Avant de passer au Module 4, prenez le temps de tester votre maîtrise du
module à travers les questions suivantes.

### QCM — Choisissez la bonne réponse

**Question 1.** Soit la DF `NumLivre → TitreLivre, NomAuteur,
NomEditeur, AdresseEditeur`. Cette DF est :

- A) Élémentaire
- B) Non élémentaire, car contient une chaîne transitive via NomEditeur
- C) Multivaluée
- D) Composée

**Question 2.** L'axiome d'augmentation d'Armstrong stipule que :

- A) Si X → Y, alors XZ → Y
- B) Si X → Y et Y → Z, alors X → Z
- C) Si X → Y, alors XZ → YZ
- D) Si Y ⊆ X, alors X → Y

**Question 3.** Dans une matrice des DF, une colonne ne comportant
qu'une seule croix indique :

- A) Une DF élémentaire isolée
- B) Une association candidate
- C) Une erreur dans la matrice
- D) Une DF dont la source n'est pas un identifiant d'entité

**Question 4.** La fermeture `{X}⁺` est calculée en :

- A) Listant toutes les DF dont X est le but
- B) Identifiant les attributs que X détermine directement
- C) Itérant tant que des attributs s'ajoutent en exploitant les DF
- D) Multipliant les attributs de X par leur cardinalité

**Question 5.** Une **colonne composée** dans la matrice des DF (par
exemple `NumCmd + NumProduit`) suggère :

- A) Une erreur de conception
- B) Une entité forte avec clé composée
- C) Une association porteuse d'attributs
- D) Une DF multivaluée

### Questions ouvertes

**Question 6.** Expliquez en 5 lignes maximum pourquoi les dépendances
fonctionnelles transitives doivent être éliminées avant d'atteindre la
troisième forme normale. Donnez un exemple concret tiré du domaine
e-commerce.

**Question 7.** Vous découvrez en mission un cahier des charges qui ne
mentionne aucune dépendance fonctionnelle. Quelle démarche adoptez-vous
pour les extraire ? Listez les étapes en 5 à 8 points.

**Question 8.** Décrivez la différence fondamentale entre une DF
multivaluée (notée A →→ B) et une DF classique (notée A → B). Illustrez
avec un exemple où une DF multivaluée apparaît naturellement.

### Corrections {collapsible="true"}

**Question 1 : Réponse B**

La DF `NumLivre → TitreLivre, NomAuteur, NomEditeur, AdresseEditeur`
n'est pas élémentaire car elle contient une transitivité cachée :

```
NumLivre → NomEditeur → AdresseEditeur
```

`AdresseEditeur` n'est pas déterminée directement par `NumLivre` mais
par l'intermédiaire de `NomEditeur`. Une DF élémentaire ne doit pas
contenir de tels chaînages.

**Question 2 : Réponse C**

L'axiome d'augmentation stipule que : si `X → Y`, alors `XZ → YZ` pour
tout attribut ou ensemble d'attributs Z. Cela signifie qu'on peut
ajouter le même Z des deux côtés sans casser la dépendance.

A) est faux : `X → Y` n'implique pas `XZ → Y` directement par
augmentation (il faudrait `XZ → YZ` puis décomposition).
B) est la transitivité, pas l'augmentation.
D) est la réflexivité.

**Question 3 : Réponse A**

Une colonne avec une seule croix correspond à une DF élémentaire isolée :
un seul attribut source détermine un seul attribut but. C'est typique
d'une propriété simple d'une entité (par exemple `NumClient →
NomClient`). Une association candidate (B) correspondrait plutôt à une
colonne composée.

**Question 4 : Réponse C**

L'algorithme de fermeture est itératif : on part de X, on ajoute tous les
attributs déterminés par X via les DF, puis on recommence avec
l'ensemble enrichi, jusqu'à stabilité (aucun nouvel attribut ajouté).

**Question 5 : Réponse C**

Une colonne composée signale qu'il faut **deux ou plusieurs sources
combinées** pour déterminer le but. C'est la signature typique d'une
association porteuse d'attributs (par exemple, le couple `NumCmd +
NumProduit` détermine la quantité commandée, qui est l'attribut de
l'association CONTIENT).

**Question 6 — Élément de correction**

Les DF transitives génèrent des **redondances** : la même information se
trouve dupliquée sur de nombreuses lignes. Tout changement nécessite des
mises à jour multiples (anomalies de mise à jour), et la suppression
d'une ligne peut faire disparaître une information accessoire (anomalie
de suppression). La 3FN exige que tout attribut non clé dépende
directement de la clé.

Exemple e-commerce : dans une table COMMANDE comportant `NumCmd,
NumClient, NomClient, VilleClient`, on a `NumCmd → NumClient →
VilleClient`. La ville du client est répétée sur chacune de ses
commandes. La 3FN impose d'éclater en deux tables : COMMANDE (NumCmd,
NumClient) et CLIENT (NumClient, NomClient, VilleClient).

**Question 7 — Démarche d'extraction des DF**

Éléments attendus dans la réponse :

1. Lecture exhaustive du cahier des charges et des règles de gestion
2. Recueil complémentaire auprès des utilisateurs et experts métier
3. Constitution d'un dictionnaire de données complet
4. Identification des identifiants candidats (un numéro, une référence,
   un code)
5. Pour chaque identifiant, lister les attributs qu'il détermine de
   manière univoque
6. Vérifier l'absence de transitivité (déplacer les DF transitives vers
   d'autres identifiants)
7. Identifier les DF composées (associations entre entités)
8. Valider les DF par confrontation avec des cas réels ou des données
   d'exemple

**Question 8 — Différence DF multivaluée vs DF classique**

Une **DF classique** `A → B` indique qu'à une valeur de A correspond
**une seule** valeur de B (déterminisme univoque). Exemple :
`NumClient → NomClient` — un numéro client correspond à un seul nom.

Une **DF multivaluée** `A →→ B` indique qu'à une valeur de A correspond
**un ensemble** de valeurs de B, indépendamment des autres attributs.
Exemple : `CodeFilm →→ ActeurDansLeFilm` — un film a plusieurs acteurs,
sans qu'on puisse fonctionnellement en déterminer un seul à partir du
film. Ces DF multivaluées sont à l'origine de la **quatrième forme
normale** (4FN), abordée dans les modules suivants.

## Passerelle vers le Module 4

Ce module a posé les bases formelles ; le Module 4 va les exploiter
pour vous apprendre à construire le **Modèle Conceptuel de Données
(MCD)** complet, dans le formalisme entité-association. Les entités et
associations que vous avez identifiées dans ce module deviendront les
briques explicites de votre MCD, enrichies des **cardinalités** (0,n |
1,1 | 1,n | 0,1).

Pour préparer cette transition, gardez bien à l'esprit :

- Chaque **identifiant** repéré devient une **clé d'entité**
- Chaque **DF composée** devient une **association** (parfois porteuse
  d'attributs)
- Chaque **chaîne de transitivité** confirme la **séparation en
  entités distinctes**
- Le **graphe des DF** est la trame visuelle de votre futur MCD

## Ressources complémentaires

Pour approfondir le sujet des dépendances fonctionnelles et de leur
exploitation en modélisation, voici quelques pistes :

- *Bases de données* de Georges Gardarin (Eyrolles), chapitre sur la
  conception et la normalisation
- *Conception des bases de données relationnelles* de Cyril Gruau,
  référence pédagogique francophone
- *Database Systems: The Complete Book* de Garcia-Molina, Ullman et
  Widom, pour une approche académique anglophone
- La norme MERISE telle que présentée dans les guides du CNAM et
  d'universités françaises

## Conseils pour votre pratique professionnelle

En mission, vous serez souvent tenté de sauter cette étape d'analyse
des DF pour aller plus vite vers le MCD. C'est presque toujours une
mauvaise idée. Quelques recommandations :

**Documentez vos DF.** Même si vous ne formalisez pas une matrice
complète, notez systématiquement les DF que vous identifiez. Elles
constituent une **trace de conception** qui justifiera vos choix face
à un comité de validation ou un futur mainteneur.

**Validez avec le métier.** Les DF traduisent des **règles de gestion**.
Toute DF doit pouvoir être validée par un utilisateur métier. Une DF
non confirmée par le métier est suspecte.

**Méfiez-vous des fausses DF.** Une corrélation observée sur quelques
exemples n'est pas une DF. Une DF est une **règle universelle** dans le
contexte métier : « pour tout X, il existe un et un seul Y ».

**Utilisez le graphe comme support de discussion.** Un graphe des DF
imprimé est un excellent support de réunion. Les utilisateurs métier
comprennent intuitivement les flèches et repèrent souvent eux-mêmes les
anomalies.

**N'ayez pas peur d'itérer.** Le premier graphe de DF est rarement le
bon. Affiner, corriger, compléter est normal. C'est précisément à cela
que sert l'analyse : transformer des données brutes en structure
exploitable.

Vous êtes maintenant prêt pour passer au Module 4. Bon travail.

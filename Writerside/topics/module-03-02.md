# Les axiomes d'Armstrong

## Introduction

Que se passe-t-il lorsque vous tirez sur le fil d'une dépendance
fonctionnelle ? D'autres DF, parfois insoupçonnées, en émergent. Comment
savoir lesquelles sont vraiment nouvelles et lesquelles sont seulement
des reformulations de DF déjà connues ? Comment vérifier que votre
ensemble de DF est **cohérent** et **complet** ? La réponse repose sur
une poignée de règles d'une élégance redoutable, énoncées en 1974 par
le mathématicien William Armstrong.

Pensez à un jeu de dominos. Si vous savez que A déclenche B, et que B
déclenche C, alors mécaniquement A déclenche C : c'est l'effet domino.
Les axiomes d'Armstrong sont exactement la version mathématique de ce
raisonnement, appliquée aux dépendances fonctionnelles. Ils sont au
nombre de trois axiomes fondamentaux, complétés par plusieurs règles
dérivées. Une fois maîtrisés, ils permettent de manipuler les DF avec
une rigueur de logicien, et constituent la base théorique du processus
de **normalisation** d'une base de données.

Dans cette partie, vous découvrirez d'abord les trois axiomes
fondamentaux (réflexivité, augmentation, transitivité), puis les règles
dérivées les plus utiles (union, décomposition, pseudo-transitivité).
Vous apprendrez enfin la technique du **calcul de fermeture** d'un
ensemble d'attributs, qui répond à la question : "Quelles sont toutes
les DF déductibles de mon ensemble initial ?"

### Les trois axiomes fondamentaux

Imaginez un détective qui dispose d'un ensemble d'indices. À partir de
ces indices, il déduit de nouveaux faits, jusqu'à reconstituer le
tableau complet d'une affaire. Les axiomes d'Armstrong jouent ce rôle
de règles de déduction logique pour les DF. Ils sont **sains** (ne
déduisent que des DF vraies) et **complets** (permettent de déduire
toutes les DF vraies). En clair : ils suffisent.

#### Axiome 1 : Réflexivité

> Si Y ⊆ X, alors X → Y

Si Y est inclus dans X (autrement dit, Y est un sous-ensemble des
attributs de X), alors X détermine Y. C'est presque tautologique : un
ensemble d'attributs détermine ses propres composantes.

Exemple :

```
Si X = {NomClient, PrenomClient, AdresseClient}
Alors {NomClient, PrenomClient, AdresseClient} → {NomClient, PrenomClient}
```

Une DF de cette forme est dite **triviale**. Elle est toujours vraie,
mais elle n'apporte aucune information nouvelle. On l'utilise rarement
seule, mais elle intervient dans les démonstrations.

#### Axiome 2 : Augmentation

> Si X → Y, alors pour tout Z : X ∪ Z → Y ∪ Z

Si X détermine Y, alors en ajoutant le même Z des deux côtés, la
dépendance reste vraie. Cet axiome traduit l'idée qu'on peut "enrichir"
une DF par les deux côtés sans en altérer la validité.

Exemple :

```
Si NumClient → NomClient
Alors NumClient, DateCommande → NomClient, DateCommande
```

Cet axiome est souvent utilisé pour transformer des DF simples en DF
composées dans les démonstrations.

#### Axiome 3 : Transitivité

> Si X → Y et Y → Z, alors X → Z

Si X détermine Y, et Y détermine Z, alors X détermine aussi Z. C'est
l'axiome le plus intuitif et le plus utilisé dans la pratique. Vous
l'avez déjà rencontré en Partie 1 sous le nom de "DF transitive".

Exemple :

```
CodeCours → MatriculeEnseignant
MatriculeEnseignant → NomEnseignant
Donc : CodeCours → NomEnseignant
```

```mermaid
graph TB
    A[CodeCours] -->|axiome 3| B[MatriculeEnseignant]
    B -->|axiome 3| C[NomEnseignant]
    A -.->|déduit par transitivité| C
```

#### Exemple pratique {id="exemple-pratique-armstrong-1"}

Soit l'ensemble de DF initial :

```
F = {
    A → B,
    B → C,
    C → D
}
```

Quelles DF peut-on déduire par application des axiomes ?

**Par transitivité (Axiome 3) :**

- `A → B` et `B → C` donnent `A → C`
- `B → C` et `C → D` donnent `B → D`
- `A → C` et `C → D` donnent `A → D`

**Par augmentation (Axiome 2) :**

- `A → B` augmenté par C donne `AC → BC`
- `A → B` augmenté par D donne `AD → BD`

**Par réflexivité (Axiome 1) :**

- `ABC → AB`, `ABCD → D`, etc.

Les déductions importantes ici sont les transitivités : on découvre que
A détermine en réalité tous les autres attributs.

### Les règles dérivées

Pourquoi des règles dérivées ? Parce que les trois axiomes fondamentaux
suffisent en théorie, mais qu'en pratique, certaines combinaisons
reviennent si souvent qu'on leur a donné des noms. Apprenez-les comme
des raccourcis utiles.

#### Règle d'union (ou additivité)

> Si X → Y et X → Z, alors X → Y ∪ Z

Si X détermine plusieurs choses séparément, alors X détermine leur
union. Cette règle justifie l'écriture condensée `X → Y, Z`.

Exemple :

```
NumClient → NomClient
NumClient → AdresseClient
Donc : NumClient → NomClient, AdresseClient
```

#### Règle de décomposition (ou projection)

> Si X → Y ∪ Z, alors X → Y et X → Z

C'est la réciproque de l'union. Une DF composée à droite peut toujours
être décomposée en plusieurs DF élémentaires côté but.

<warning>
Cette règle ne fonctionne que côté but, jamais côté source.
`XY → Z` ne se décompose pas en `X → Z` et `Y → Z` en général.
</warning>

#### Règle de pseudo-transitivité

> Si X → Y et W ∪ Y → Z, alors W ∪ X → Z

Plus subtile, cette règle combine augmentation et transitivité. Elle
est utile lorsqu'un attribut intermédiaire est partagé avec un contexte.

#### Exercice 1

Soit l'ensemble de DF :

```
F = {
    A → B,
    A → C,
    BC → D,
    D → E
}
```

Démontrez les DF suivantes par application des axiomes :

a) `A → D`
b) `A → E`
c) `A → BCDE`

##### Correction exercice 1 {collapsible="true"}

**a) Démonstration de `A → D`**

1. `A → B` (donné)
2. `A → C` (donné)
3. Par union (règle dérivée) : `A → BC`
4. `BC → D` (donné)
5. Par transitivité (Axiome 3) sur (3) et (4) : `A → D` ✓

**b) Démonstration de `A → E`**

1. On a déjà `A → D` (démontré en a)
2. `D → E` (donné)
3. Par transitivité : `A → E` ✓

**c) Démonstration de `A → BCDE`**

1. `A → B` (donné)
2. `A → C` (donné)
3. `A → D` (démontré en a)
4. `A → E` (démontré en b)
5. Par union répétée : `A → BCDE` ✓

```mermaid
graph TB
    A((A)) --> B((B))
    A --> C((C))
    BC["B + C"] --> D((D))
    D --> E((E))
    A -.->|déduit| D
    A -.->|déduit| E
```

### Calcul de la fermeture d'un ensemble d'attributs

Pourquoi calculer une fermeture ? Imaginez que vous disposez d'un
ensemble de DF et que vous voulez savoir : "Que puis-je déduire à partir
de l'attribut A ?" La fermeture vous donne la réponse exhaustive, sans
avoir à appliquer les axiomes au hasard.

La **fermeture** d'un ensemble d'attributs X par rapport à un ensemble
de DF F, notée **X⁺** (X "plus"), est l'ensemble de tous les attributs
déterminables à partir de X en utilisant les DF de F.

#### Algorithme de calcul de la fermeture

L'algorithme est itératif et très simple :

```
Entrée : X (ensemble d'attributs), F (ensemble de DF)
Sortie : X⁺

1. Initialiser X⁺ ← X
2. Répéter :
       Pour chaque DF (Y → Z) dans F :
           Si Y ⊆ X⁺ alors X⁺ ← X⁺ ∪ Z
   Tant que X⁺ change
3. Retourner X⁺
```

#### Exemple pratique {id="exemple-pratique-armstrong-2"}

Reprenons :

```
F = {A → B, A → C, BC → D, D → E}
```

Calculons `A⁺` :

| Itération | X⁺ | Règle appliquée |
|---|---|---|
| 0 | {A} | Initialisation |
| 1 | {A, B} | A → B |
| 2 | {A, B, C} | A → C |
| 3 | {A, B, C, D} | BC → D (car BC ⊆ X⁺) |
| 4 | {A, B, C, D, E} | D → E |
| 5 | {A, B, C, D, E} | Stable, fin |

Donc `A⁺ = {A, B, C, D, E}`. A détermine tous les autres attributs :
c'est une **clé candidate** de la relation.

#### À quoi sert la fermeture en pratique ?

Trois usages cruciaux :

1. **Identifier les clés candidates** : si X⁺ contient tous les
   attributs de la relation, alors X est une superclé. Si X est minimal
   (aucun sous-ensemble propre ne suffit), c'est une clé candidate.

2. **Vérifier qu'une DF est déductible** : `X → Y` est déductible de F
   si et seulement si `Y ⊆ X⁺`.

3. **Comparer deux ensembles de DF** : deux ensembles F1 et F2 sont
   équivalents si pour tout attribut X, on a `X⁺(F1) = X⁺(F2)`.

#### Exercice 2

Soit une relation R(A, B, C, D, E, F) avec :

```
F = {
    AB → C,
    A → D,
    D → E,
    AC → F
}
```

1. Calculez `(AB)⁺`
2. AB est-il une clé candidate de R ?
3. La DF `AB → F` est-elle déductible de F ?

##### Correction exercice 2 {collapsible="true"}

**1. Calcul de `(AB)⁺`**

| Itération | X⁺ | Règle appliquée |
|---|---|---|
| 0 | {A, B} | Initialisation |
| 1 | {A, B, C} | AB → C |
| 2 | {A, B, C, D} | A → D |
| 3 | {A, B, C, D, E} | D → E |
| 4 | {A, B, C, D, E, F} | AC → F (car AC ⊆ X⁺) |
| 5 | {A, B, C, D, E, F} | Stable |

Donc `(AB)⁺ = {A, B, C, D, E, F}`.

**2. AB est-il une clé candidate ?**

`(AB)⁺` couvre tous les attributs de R : AB est donc une **superclé**.

Vérifions la minimalité :

- `A⁺ = ?` Calculons : {A} → {A, D} → {A, D, E}. Stop. `A⁺ = {A, D, E}`
  : insuffisant.
- `B⁺ = ?` Aucune DF ne part de B seul. `B⁺ = {B}` : insuffisant.

Aucun sous-ensemble propre de AB ne suffit : **AB est bien une clé
candidate**.

**3. AB → F est-elle déductible ?**

F est-il inclus dans `(AB)⁺ = {A, B, C, D, E, F}` ? Oui, F est dans la
fermeture.

Donc **AB → F est déductible** de F. On peut le retrouver par :

- `AB → C` (donné)
- Par réflexivité, `AB → A`, donc par union avec (1), `AB → AC`
- `AC → F` (donné)
- Par transitivité : `AB → F` ✓

## Exercice final

Une entreprise modélise sa base RH. Voici l'ensemble des DF
identifiées :

```
F = {
    MatriculeEmp → NomEmp, PrenomEmp, CodeService,
    CodeService → LibelleService, CodeBatiment,
    CodeBatiment → AdresseBatiment, CodeVille,
    CodeVille → NomVille, CodePostal,
    MatriculeEmp, DateMission → LieuMission, TypeMission
}
```

Travail demandé :

1. Calculez la fermeture `(MatriculeEmp)⁺`
2. Calculez la fermeture `(MatriculeEmp, DateMission)⁺`
3. Identifiez toutes les DF transitives découlant de cet ensemble
4. Proposez une explication : pourquoi est-ce un problème pour la
   conception de la base ?

### Correction exercice final {collapsible="true"}

**1. Calcul de `(MatriculeEmp)⁺`**

| Itération | X⁺ | DF appliquée |
|---|---|---|
| 0 | {MatriculeEmp} | Init |
| 1 | {MatriculeEmp, NomEmp, PrenomEmp, CodeService} | MatriculeEmp → ... |
| 2 | + LibelleService, CodeBatiment | CodeService → ... |
| 3 | + AdresseBatiment, CodeVille | CodeBatiment → ... |
| 4 | + NomVille, CodePostal | CodeVille → ... |
| 5 | Stable | Fin |

Donc `(MatriculeEmp)⁺` couvre tous les attributs sauf ceux liés aux
missions.

**2. Calcul de `(MatriculeEmp, DateMission)⁺`**

On part du résultat précédent, et on applique en plus :

```
MatriculeEmp, DateMission → LieuMission, TypeMission
```

Donc `(MatriculeEmp, DateMission)⁺ = (MatriculeEmp)⁺
∪ {DateMission, LieuMission, TypeMission}`.

C'est l'ensemble de tous les attributs.

**3. DF transitives**

Plusieurs chaînes de transitivité :

```
MatriculeEmp → CodeService → LibelleService
MatriculeEmp → CodeService → CodeBatiment → AdresseBatiment
MatriculeEmp → CodeService → CodeBatiment → CodeVille → NomVille
MatriculeEmp → CodeService → CodeBatiment → CodeVille → CodePostal
```

Visualisation :

```mermaid
graph TB
    A[MatriculeEmp] --> B[CodeService]
    B --> C[LibelleService]
    B --> D[CodeBatiment]
    D --> E[AdresseBatiment]
    D --> F[CodeVille]
    F --> G[NomVille]
    F --> H[CodePostal]
    A -.->|transitive| C
    A -.->|transitive| E
    A -.->|transitive| G
    A -.->|transitive| H
```

**4. Problème pour la conception**

Si l'on construit naïvement **une seule table** contenant tous ces
attributs, on viole la 3FN à plusieurs reprises. Conséquences :

- **Redondance** : le `LibelleService` est répété pour chaque employé
  du service. Pour 100 employés au service "Comptabilité",
  "Comptabilité" est stocké 100 fois.
- **Anomalie de mise à jour** : si l'adresse du bâtiment change, il
  faut la modifier sur toutes les lignes des employés concernés.
  Risque d'incohérence.
- **Anomalie de suppression** : si le dernier employé d'un service
  quitte l'entreprise, on perd l'information sur le service (alors
  qu'il existe peut-être encore).
- **Anomalie d'insertion** : impossible d'enregistrer un nouveau
  bâtiment sans qu'au moins un employé y soit affecté.

**Solution** : décomposer la relation en plusieurs tables (Employé,
Service, Bâtiment, Ville) reliées par des clés étrangères. C'est
exactement ce que vous ferez en passant au MLD (Modules 5 et 6).

## Conclusion de la partie

Les axiomes d'Armstrong constituent le socle théorique sur lequel
reposent la normalisation et la décomposition de bases de données. Leur
élégance vient de leur **minimalisme** : trois règles suffisent à
dériver toutes les conséquences logiques d'un ensemble de DF.

Retenez les essentiels :

- Les trois axiomes (réflexivité, augmentation, transitivité) sont
  **sains** et **complets**
- La règle d'union et la règle de décomposition sont les plus utiles
  au quotidien
- Le calcul de fermeture (`X⁺`) répond à la question : "que puis-je
  déduire à partir de X ?"
- Une clé candidate se reconnaît à sa fermeture : elle doit couvrir
  tous les attributs, et être minimale

Dans la partie suivante, vous verrez comment visualiser et exploiter
ces dépendances à grande échelle grâce à la **matrice des DF** et au
**graphe des DF**.

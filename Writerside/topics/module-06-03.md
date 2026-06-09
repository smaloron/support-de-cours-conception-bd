# La normalisation

## Introduction

Imaginez un cahier de classe où le nom de l'enseignante serait
réécrit en haut de chaque page, à côté de chaque devoir, en regard
de chaque note. Un jour, l'enseignante se marie et change de nom.
Vous voilà parti pour corriger trois cents occurrences à la main,
en priant pour n'en oublier aucune. Cette situation absurde décrit
exactement ce qui se passe dans une base de données mal conçue :
la même information est dupliquée à plusieurs endroits, et la
moindre mise à jour devient une course contre les incohérences.

La normalisation est la discipline qui élimine méthodiquement ces
redondances. Elle repose sur une série de critères, les **formes
normales**, que votre schéma doit satisfaire dans un ordre précis.
Chaque forme normale supprime un type particulier d'anomalie. Bien
appliquée, la normalisation produit des schémas robustes, faciles à
maintenir et résistants aux mises à jour.

### Pourquoi normaliser ? Les anomalies qu'on évite

Avant d'attaquer les formes normales, prenons le temps de comprendre
ce qu'on cherche à fuir. Considérez la table suivante, fabriquée
exprès pour illustrer tous les problèmes :

```text
COMMANDE_BRUTE
+------+------------+-----------+-----------+----------+------+----------+
| n_cmd| date       | client    | adresse   | produits | qte  | prix_u   |
+------+------------+-----------+-----------+----------+------+----------+
| 100  | 2026-04-01 | Martin S. | 10 rue X  | A12;B34  | 2;1  | 15;30    |
| 101  | 2026-04-02 | Dubois K. | 5 av Y    | A12      | 1    | 15       |
| 102  | 2026-04-03 | Martin S. | 10 rue X  | C56;B34  | 3;1  | 8;30     |
+------+------------+-----------+-----------+----------+------+----------+
```

Trois familles d'anomalies guettent ce schéma.

L'**anomalie de mise à jour** : si Martin déménage, il faut modifier
son adresse sur toutes ses commandes. Oublier une ligne crée une
incohérence permanente. Le client habite-t-il rue X ou avenue Z ?

L'**anomalie d'insertion** : on ne peut pas enregistrer un nouveau
client tant qu'il n'a pas passé sa première commande, car le client
n'a pas de ligne propre dans le schéma.

L'**anomalie de suppression** : si on supprime la commande 101 et
que c'était la seule de Dubois, on perd toutes les informations sur
ce client en même temps.

À tout cela s'ajoutent les colonnes `produits`, `qte` et `prix_u`
qui contiennent des listes : impossible de chercher efficacement les
commandes contenant le produit B34, impossible de calculer le
chiffre d'affaires par produit avec une simple agrégation SQL.

La normalisation va découper ce monstre en plusieurs tables saines,
chacune dédiée à une seule chose, reliées par des clés étrangères.

### La première forme normale (1FN)

> Une relation est en 1FN si tous ses attributs sont atomiques et
> s'il n'existe pas de groupes répétitifs.

L'atomicité signifie qu'une cellule ne peut contenir qu'une seule
valeur, pas une liste, pas un sous-objet, pas une chaîne à parser.
Le test est simple : si pour exploiter la donnée vous devez la
découper avec une fonction de chaîne, c'est qu'elle n'est pas
atomique.

Reprenons notre commande. Les colonnes `produits`, `qte` et
`prix_u` sont des listes séparées par des points-virgules.
Première opération : extraire les lignes de commande dans une table
dédiée.

```text
COMMANDE       (#n_cmd, date, client, adresse)
LIGNE_CMD      (#%n_cmd, #produit, qte, prix_u)
```

Chaque ligne de commande devient un tuple. Si la commande 100
contient deux produits, il y a deux tuples dans `LIGNE_CMD` avec
le même `n_cmd`. La clé primaire est composée pour garantir
l'unicité de chaque ligne.

```mermaid
erDiagram
    COMMANDE ||--|{ LIGNE_CMD : contient
    COMMANDE {
        int n_cmd PK
        date date_cmd
        string client
        string adresse
    }
    LIGNE_CMD {
        int n_cmd PK,FK
        string produit PK
        int qte
        decimal prix_u
    }
```

Nous sommes en 1FN. Mais d'autres problèmes subsistent : si Martin
passe dix commandes, son adresse est répétée dix fois.

#### Exercice 1

Voici une table non normalisée d'une plateforme de blog :

| id_article | titre        | tags                  | auteur   |
|------------|--------------|-----------------------|----------|
| 1          | Intro SQL    | sql, base, debutant   | A. Petit |
| 2          | Indexes      | sql, perf             | B. Grand |

La colonne `tags` contient une liste de mots-clés séparés par des
virgules. Transformez cette table en respectant la 1FN.

##### Correction exercice 1 {collapsible="true"}

Le problème est la colonne `tags` : non atomique. On la sort dans
une table dédiée. Comme un article peut avoir plusieurs tags et un
tag peut concerner plusieurs articles, c'est une association
plusieurs-à-plusieurs qui nécessite une table de jonction.

```text
ARTICLE        (#id_article, titre, auteur)
TAG            (#id_tag, libelle)
ARTICLE_TAG    (#%id_article, #%id_tag)
```

On obtient :

```sql
-- MySQL et PostgreSQL
CREATE TABLE article (
    id_article INTEGER      NOT NULL,
    titre      VARCHAR(200) NOT NULL,
    auteur     VARCHAR(80)  NOT NULL,
    PRIMARY KEY (id_article)
);

CREATE TABLE tag (
    id_tag  INTEGER     NOT NULL,
    libelle VARCHAR(50) NOT NULL,
    PRIMARY KEY (id_tag),
    UNIQUE (libelle)
);

CREATE TABLE article_tag (
    id_article INTEGER NOT NULL,
    id_tag     INTEGER NOT NULL,
    PRIMARY KEY (id_article, id_tag),
    FOREIGN KEY (id_article)
        REFERENCES article (id_article)
        ON DELETE CASCADE,
    FOREIGN KEY (id_tag)
        REFERENCES tag (id_tag)
        ON DELETE RESTRICT
);
```

Bénéfices immédiats : on peut chercher les articles taggés `sql`
avec un simple JOIN, compter combien d'articles utilisent chaque
tag, supprimer ou renommer un tag sans toucher aux articles.

### La deuxième forme normale (2FN)

> Une relation est en 2FN si elle est en 1FN et si tous ses
> attributs non-clés dépendent de l'**intégralité** de la clé
> primaire, pas seulement d'une partie.

La 2FN ne concerne que les tables dont la clé primaire est
**composée**. Si la clé est simple, la 2FN est automatiquement
satisfaite.

Reprenons notre `LIGNE_CMD` après la 1FN :

```text
LIGNE_CMD (#n_cmd, #produit, qte, prix_u, libelle_produit)
```

Supposons qu'on ait ajouté `libelle_produit`. Examinons les
dépendances :

- `(n_cmd, produit) -> qte` : la quantité dépend bien du couple
- `(n_cmd, produit) -> prix_u` : idem, le prix peut varier d'une
  commande à l'autre (promotion, négociation), donc dépend du
  couple
- `(n_cmd, produit) -> libelle_produit` : NON, le libellé ne
  dépend que de `produit`. Pour chaque produit donné, le libellé
  est identique dans toutes les commandes.

`libelle_produit` est en **dépendance partielle** : il dépend
seulement d'une partie de la clé. C'est une violation de 2FN.
Conséquence : le libellé du produit B34 est répété dans chaque
ligne de commande où B34 apparaît.

Solution : créer une table `PRODUIT` séparée.

```text
PRODUIT    (#produit, libelle_produit)
LIGNE_CMD  (#n_cmd, #%produit, qte, prix_u)
```

Maintenant chaque libellé est stocké une seule fois. Le prix
unitaire reste dans `LIGNE_CMD` car il dépend bien du couple
(la promotion ponctuelle).

```mermaid
flowchart TD
    A[Clé composée K1+K2] --> B{Attribut X dépend-il<br/>de K1 OU K2 seul ?}
    B -->|Oui, partielle| C[Violation 2FN]
    C --> D[Extraire X dans une<br/>table dédiée à K1 ou K2]
    B -->|Non, dépendance pleine| E[Conforme à 2FN]
```

#### Exercice 2

Voici un schéma issu d'une gestion de formations :

```text
INSCRIPTION (#id_etudiant, #id_formation,
             nom_etudiant, intitule_formation,
             date_inscription, note_finale)
```

Vérifiez si ce schéma respecte la 2FN. Si non, proposez une
décomposition.

##### Correction exercice 2 {collapsible="true"}

Analyse des dépendances :

- `(id_etudiant, id_formation) -> date_inscription` : dépendance
  pleine, la date dépend du couple
- `(id_etudiant, id_formation) -> note_finale` : dépendance
  pleine, la note dépend de l'inscription précise
- `(id_etudiant, id_formation) -> nom_etudiant` : NON, le nom ne
  dépend que de `id_etudiant`. Violation 2FN.
- `(id_etudiant, id_formation) -> intitule_formation` : NON,
  l'intitulé ne dépend que de `id_formation`. Violation 2FN.

Décomposition correcte :

```text
ETUDIANT     (#id_etudiant, nom_etudiant)
FORMATION    (#id_formation, intitule_formation)
INSCRIPTION  (#%id_etudiant, #%id_formation,
              date_inscription, note_finale)
```

Désormais chaque nom d'étudiant et chaque intitulé de formation
n'est stocké qu'une seule fois.

### La troisième forme normale (3FN)

> Une relation est en 3FN si elle est en 2FN et si aucun attribut
> non-clé ne dépend transitivement de la clé primaire.

Une dépendance transitive existe quand un attribut non-clé en
détermine un autre. Si A → B → C avec A clé et B non-clé, alors C
dépend transitivement de A via B. Le SGBD devrait stocker C dans la
table de B, pas dans celle de A.

Considérons :

```text
EMPLOYE (#id_emp, nom_emp, id_service, nom_service,
         ville_service)
```

Les dépendances en jeu :

- `id_emp -> nom_emp` : direct, OK
- `id_emp -> id_service` : direct, OK
- `id_service -> nom_service` : dépendance entre non-clés
- `id_service -> ville_service` : idem

Donc `id_emp -> id_service -> nom_service` : dépendance transitive.
Le nom du service est répété pour chaque employé du même service.
Si le service de comptabilité déménage, il faut modifier toutes les
lignes des comptables.

Décomposition 3FN :

```text
SERVICE  (#id_service, nom_service, ville_service)
EMPLOYE  (#id_emp, nom_emp, %id_service)
```

```mermaid
erDiagram
    SERVICE ||--o{ EMPLOYE : "appartient à"
    SERVICE {
        int id_service PK
        string nom_service
        string ville_service
    }
    EMPLOYE {
        int id_emp PK
        string nom_emp
        int id_service FK
    }
```

> **Tip** : la règle mnémotechnique classique est *« Toute donnée
> dépend de la clé, de toute la clé, et seulement de la clé »*. La
> 1FN garantit le « la donnée dépend de la clé », la 2FN garantit
> le « de toute la clé », et la 3FN garantit le « et seulement de
> la clé ».

#### Exercice 3

Analysez et normalisez jusqu'en 3FN la table suivante :

```text
LIVRE (#isbn, titre, id_auteur, nom_auteur,
       nationalite_auteur, id_editeur, nom_editeur,
       ville_editeur, annee_pub)
```

##### Correction exercice 3 {collapsible="true"}

Identification des dépendances transitives :

- `isbn -> id_auteur` : direct
- `id_auteur -> nom_auteur` : entre non-clés, transitive
- `id_auteur -> nationalite_auteur` : entre non-clés, transitive
- `isbn -> id_editeur` : direct
- `id_editeur -> nom_editeur` : transitive
- `id_editeur -> ville_editeur` : transitive

Décomposition 3FN :

```text
AUTEUR  (#id_auteur, nom_auteur, nationalite_auteur)
EDITEUR (#id_editeur, nom_editeur, ville_editeur)
LIVRE   (#isbn, titre, annee_pub,
         %id_auteur, %id_editeur)
```

Attention : cette modélisation suppose un seul auteur par livre. En
réalité un livre peut avoir plusieurs auteurs, ce qui imposerait
une table de jonction `LIVRE_AUTEUR`. C'est une question de règle
de gestion à clarifier avec le métier.

### La forme normale de Boyce-Codd (BCNF)

> Une relation est en BCNF si pour toute dépendance fonctionnelle
> X → Y non triviale, X est une clé candidate.

La BCNF renforce la 3FN. Elle traite un cas que la 3FN laisse
passer : quand un attribut non-clé détermine une partie de la clé.
C'est rare en pratique, mais ça arrive dans des schémas où il
existe plusieurs clés candidates qui se chevauchent.

Exemple classique : la gestion d'enseignements.

```text
COURS (#etudiant, #matiere, enseignant)
```

Règles de gestion :

- Un couple (étudiant, matière) détermine un enseignant
- Un enseignant n'enseigne qu'une seule matière

Les dépendances :

- `(etudiant, matiere) -> enseignant` (clé primaire)
- `enseignant -> matiere` (règle métier)

La seconde dépendance pose problème : `enseignant` n'est pas une
clé candidate, et pourtant il détermine `matiere`. La table est
en 3FN (car `matiere` est partie de la clé, pas un non-clé pur)
mais pas en BCNF.

Conséquence : si l'enseignant Dupont enseigne les maths et qu'il
est inscrit avec 30 étudiants, son nom est dupliqué 30 fois. Si on
voulait enregistrer qu'un enseignant existe mais n'a pas encore
d'étudiants, on ne peut pas (anomalie d'insertion).

Décomposition BCNF :

```text
ENSEIGNANT (#enseignant, matiere)
COURS      (#etudiant, %enseignant)
```

Note : cette décomposition perd la possibilité d'exprimer
directement la dépendance `(etudiant, matiere) -> enseignant`. La
BCNF préserve toujours les dépendances clés mais peut sacrifier
certaines dépendances non-clés, ce qui explique qu'on s'arrête
souvent en pratique à la 3FN.

### Aperçu des 4FN et 5FN

Les formes normales supérieures traitent des cas plus subtils, plus
rares dans la pratique courante.

La **4FN** traite les dépendances multivaluées (un attribut
détermine un ensemble de valeurs indépendant d'un autre ensemble).
Cas typique : un employé qui parle plusieurs langues ET maîtrise
plusieurs logiciels, indépendamment l'un de l'autre.

```text
-- Non-4FN : COMPETENCE (#employe, #langue, #logiciel)
-- Décomposition 4FN :
LANGUE_PARLEE  (#%employe, #langue)
LOGICIEL_MAITRISE (#%employe, #logiciel)
```

La **5FN** (ou PJ/NF, *Project-Join Normal Form*) traite les
dépendances de jointure : une relation est en 5FN si elle ne peut
pas être décomposée sans perte. C'est très théorique et rare en
pratique.

> **Note** : pour 95 % des projets professionnels, viser la 3FN
> rigoureuse suffit. La BCNF est un plus appréciable. Les 4FN et
> 5FN restent des connaissances de culture générale utiles à
> reconnaître mais rarement à appliquer formellement.

### Quand et pourquoi dénormaliser

La normalisation pousse à séparer toujours plus, à multiplier les
tables et les jointures. Or, à un certain volume de données et
sous certaines charges de lecture, les jointures coûtent cher en
performance. La **dénormalisation** est l'opération inverse :
réintroduire volontairement une certaine redondance pour gagner en
vitesse de lecture.

Cas typiques de dénormalisation justifiée :

- **Reporting et OLAP** : un entrepôt de données structuré en étoile
  ou flocon assume la redondance pour des requêtes analytiques
  rapides. Les schémas dénormalisés (tables de faits + dimensions)
  sont la norme en BI.
- **Données calculées fréquemment lues** : stocker le `total_ttc`
  d'une commande dans la table `COMMANDE` même s'il pourrait être
  recalculé depuis `LIGNE_COMMANDE`. Évite une agrégation à chaque
  affichage.
- **Lectures massivement plus fréquentes que les écritures** :
  caches matérialisés, dénormalisation contrôlée.
- **Recherche full-text** : duplication de champs dans une table
  d'index dédiée pour des recherches rapides.

```mermaid
flowchart TD
    A[Schéma normalisé] --> B{Charge de lecture<br/>écrasante ?}
    B -->|Oui, avec jointures lentes| C[Mesurer]
    B -->|Non| D[Garder normalisé]
    C --> E{Index suffisent ?}
    E -->|Oui| D
    E -->|Non| F[Dénormaliser<br/>de manière ciblée]
    F --> G[Documenter et automatiser<br/>la synchronisation]
```

> **Warning** : dénormaliser est une décision technique forte qui
> doit reposer sur des **mesures de performance**, pas sur une
> intuition. Et toute redondance introduite doit être documentée
> ET maintenue cohérente, généralement via triggers ou logique
> applicative. Une dénormalisation non maîtrisée recrée toutes les
> anomalies que la normalisation avait éliminées.

## Exercice final

Vous reprenez un projet existant et tombez sur cette table de
gestion de salons de coiffure :

```text
PRESTATION (
    #id_prestation,
    date_prestation,
    id_client,
    nom_client,
    tel_client,
    id_coiffeur,
    nom_coiffeur,
    id_salon,
    nom_salon,
    adresse_salon,
    services,           -- ex: "Coupe, Brushing, Coloration"
    prix_services,      -- ex: "25, 15, 60"
    montant_total
)
```

Mission :

1. Identifiez toutes les violations des formes normales 1FN, 2FN
   et 3FN (au moins une de chaque)
2. Proposez un schéma final entièrement en 3FN, en notation
   textuelle
3. Représentez le schéma final sous forme de diagramme Mermaid
4. Discutez : faudrait-il dénormaliser `montant_total` ou non ?

### Correction exercice final {collapsible="true"}

**Étape 1 — Analyse des violations**

Violation 1FN : les colonnes `services` et `prix_services`
contiennent des listes non atomiques. Pour exploiter la donnée
(filtrer les prestations contenant une coloration, calculer le CA
par type de prestation), il faudrait parser des chaînes.

Violation 2FN : aucune dans l'état actuel car la clé primaire est
simple (`id_prestation`), donc la 2FN est trivialement vérifiée.
Elle apparaîtra après la 1FN, sur la future table de détail des
services.

Violations 3FN multiples : les attributs dépendent transitivement
de la clé via les identifiants intermédiaires.

- `id_prestation -> id_client -> nom_client, tel_client`
- `id_prestation -> id_coiffeur -> nom_coiffeur`
- `id_prestation -> id_salon -> nom_salon, adresse_salon`

**Étape 2 — Schéma 3FN**

```text
CLIENT      (#id_client, nom_client, tel_client)

COIFFEUR    (#id_coiffeur, nom_coiffeur,
             %id_salon_rattachement)

SALON       (#id_salon, nom_salon, adresse_salon)

SERVICE     (#id_service, libelle_service,
             prix_standard)

PRESTATION  (#id_prestation, date_prestation,
             %id_client, %id_coiffeur, %id_salon)

LIGNE_PRESTATION
            (#%id_prestation, #%id_service,
             prix_applique)
```

Justifications :

- `CLIENT`, `COIFFEUR`, `SALON`, `SERVICE` deviennent des tables
  de référence avec leurs propres clés
- `PRESTATION` ne garde que les FK et les attributs propres à
  l'événement (date)
- `LIGNE_PRESTATION` matérialise le détail multi-services en 1FN
- `prix_applique` est conservé sur la ligne car il peut différer
  du `prix_standard` (promotions, ajustements)
- `montant_total` est volontairement supprimé : calculable.

**Étape 3 — Diagramme Mermaid**

```mermaid
erDiagram
    CLIENT ||--o{ PRESTATION : a_recu
    COIFFEUR ||--o{ PRESTATION : a_realise
    SALON ||--o{ PRESTATION : a_lieu_dans
    SALON ||--o{ COIFFEUR : emploie
    PRESTATION ||--|{ LIGNE_PRESTATION : detaille
    SERVICE ||--o{ LIGNE_PRESTATION : reference
    CLIENT {
        int id_client PK
        string nom_client
        string tel_client
    }
    COIFFEUR {
        int id_coiffeur PK
        string nom_coiffeur
        int id_salon_rattachement FK
    }
    SALON {
        int id_salon PK
        string nom_salon
        string adresse_salon
    }
    SERVICE {
        int id_service PK
        string libelle_service
        decimal prix_standard
    }
    PRESTATION {
        int id_prestation PK
        date date_prestation
        int id_client FK
        int id_coiffeur FK
        int id_salon FK
    }
    LIGNE_PRESTATION {
        int id_prestation PK_FK
        int id_service PK_FK
        decimal prix_applique
    }
```

**Étape 4 — Discussion sur montant_total**

Arguments pour ne PAS dénormaliser (garder le calcul à la demande) :

- Le total est trivialement recalculable par `SUM(prix_applique)`
- Pas de risque d'incohérence
- Schéma plus propre

Arguments POUR dénormaliser (stocker `montant_total` dans
`PRESTATION`) :

- Si l'application affiche un tableau de bord avec des milliers de
  prestations, l'agrégation devient coûteuse
- Les facturations historiques doivent rester immuables même si on
  modifie a posteriori les prix dans `LIGNE_PRESTATION` (mais alors
  il faut un trigger ou freezer les lignes)
- Reporting analytique simplifié

**Recommandation** : commencer sans dénormaliser. Mesurer en
production. Dénormaliser **si et seulement si** des problèmes de
performance avérés apparaissent, et alors avec un trigger qui
recalcule automatiquement le total à chaque INSERT/UPDATE/DELETE
sur `LIGNE_PRESTATION`.

## Conclusion de la partie

La normalisation est moins une recette qu'une discipline mentale.
Vous savez désormais lire un schéma et y détecter les violations
des trois premières formes normales, qui couvrent la quasi-totalité
des problèmes réels. Vous savez aussi qu'il existe la BCNF et les
formes supérieures pour les cas particuliers, et que la
dénormalisation est un outil légitime mais à manier avec mesure.

Retenez la règle d'or : **normalisez d'abord, dénormalisez ensuite
si nécessaire et toujours avec mesure**. Un schéma 3FN bien indexé
suffit dans 95 % des cas. Quand vous serez tenté de dénormaliser
« par sécurité » ou « pour aller plus vite », demandez-vous d'abord
si le problème est réel et mesuré, ou simplement imaginé. La
prochaine partie aborde les bonnes pratiques de nommage et de
documentation qui finiront de rendre votre MLD professionnel.

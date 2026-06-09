# Recensement et identification des données

## Introduction

Vous avez réuni vos sources : cahier des charges, comptes rendus
d'entretiens, formulaires existants. Devant vous s'étale un paquet de
documents hétérogènes, parfois contradictoires, souvent verbeux.
Comment passer de ce magma textuel à une liste propre de données prêtes
à entrer dans un dictionnaire ?

C'est exactement le défi d'un journaliste qui sort d'une longue
interview avec dix pages de notes : il doit en extraire l'essentiel,
écarter les digressions, repérer les contradictions et restituer un
article clair. L'analyste de données fait le même travail, mais ses
"phrases clés" sont des informations qui devront un jour devenir des
colonnes dans une base. La méthode demande de la rigueur, et plus elle
est systématique, plus elle est efficace.

Cette partie vous donne les outils opérationnels du recensement.
Vous apprendrez à lire un document métier de façon active, à séparer
les vraies données des fausses pistes, et à débusquer deux pièges
particulièrement insidieux : les synonymes et les homonymes.

### Techniques d'extraction des données

Avez-vous déjà essayé de retrouver une information précise dans un
livre que vous n'aviez fait que parcourir ? Vous redécouvrez alors que
lire et **lire activement** sont deux activités très différentes.
L'extraction des données impose la seconde, pas la première.

La méthode la plus simple et la plus éprouvée consiste à pratiquer un
**surlignage systématique** sur le document source. À chaque relecture,
vous identifiez les noms communs qui désignent des objets ou des
concepts du domaine, ainsi que les adjectifs et attributs qui les
caractérisent. Un nom = un candidat-donnée. Un adjectif caractérisant
ce nom = un autre candidat-donnée.

Concrètement, plusieurs codes couleurs peuvent vous aider. Une couleur
pour les entités probables (client, commande, produit), une autre pour
les propriétés (nom, adresse, prix), une troisième pour les actions ou
les règles de gestion. Cette pratique manuelle paraît démodée à l'ère
du numérique, mais elle force la lecture lente et la prise de décision
sur chaque mot. Aucun outil ne remplace ce travail d'attention.

Une fois le surlignage effectué, vous transposez chaque candidat dans
un **tableau de recensement brut**. Pas encore un dictionnaire formel :
juste une liste qui sert à tout collecter avant de trier. Voici un
exemple de structure minimaliste pour cette première étape :

```mermaid
flowchart LR
    A[Texte source] --> B[Surlignage]
    B --> C[Liste brute]
    C --> D[Tri et reformulation]
    D --> E[Dictionnaire structure]
```

Dans cette liste brute, écrivez exactement les mots du document
original, sans reformuler encore. La reformulation viendra à l'étape
suivante, après concertation avec les parties prenantes. Garder les
termes exacts permet de retrouver l'origine d'une donnée en cas de
doute, et de poser les bonnes questions aux interlocuteurs.

Le rythme de l'extraction est plus lent que ce que l'on imagine.
Comptez en moyenne une à deux heures pour bien extraire les données
d'un cahier des charges de dix pages. Aller trop vite à ce stade vous
fera repasser plusieurs fois sur le même document avec, à la clé, des
incohérences difficiles à rattraper.

Une question revient fréquemment : faut-il extraire les **données
calculées** comme un total ou un solde ? La réponse honnête est : on
les note systématiquement à ce stade. Le tri viendra à l'étape
d'épuration. Tout omettre prématurément vous expose à oublier une
règle de gestion importante.

#### Exemple pratique {id="exemple-pratique-3"}

Considérons l'extrait de cahier des charges suivant pour une
plateforme de cours en ligne :

> "Chaque apprenant possède un compte personnel avec son nom, son
> prénom, son adresse email et un pseudo unique. Il peut s'inscrire à
> des cours. Un cours est créé par un formateur et contient plusieurs
> leçons. Chaque leçon a un titre, une durée en minutes et une vidéo
> associée. À la fin de chaque leçon, l'apprenant peut laisser une note
> de 1 à 5 étoiles."

Liste brute des données candidates extraites :

| Terme extrait | Source | Observation initiale |
|---------------|--------|----------------------|
| Apprenant | Texte | Entité probable |
| Nom | Texte | Propriété de Apprenant |
| Prénom | Texte | Propriété de Apprenant |
| Adresse email | Texte | Propriété de Apprenant |
| Pseudo | Texte | Propriété de Apprenant, unique |
| Cours | Texte | Entité probable |
| Formateur | Texte | Entité probable |
| Leçon | Texte | Entité probable |
| Titre de la leçon | Texte | Propriété de Leçon |
| Durée en minutes | Texte | Propriété de Leçon |
| Vidéo | Texte | Propriété de Leçon |
| Note (étoiles) | Texte | Donnée d'évaluation, 1 à 5 |

Aucun tri n'est encore effectué. Ce qui ressemble à une entité côtoie
ce qui ressemble à une propriété. C'est volontaire : on veut d'abord
tout collecter, on triera ensuite.

#### Exercice 3

À partir de l'extrait suivant, produisez la liste brute des données
candidates en respectant la méthode (un mot ou groupe par ligne, sans
tri préalable, en gardant la formulation d'origine) :

> Notre garage répare des véhicules pour des clients particuliers ou
> professionnels. Chaque client a un nom, un téléphone et au moins une
> adresse. Quand un véhicule arrive, on note sa marque, son modèle, son
> immatriculation et son kilométrage. Le mécanicien rédige un devis
> détaillant les pièces à changer et le temps de main d'œuvre estimé.
> Une fois accepté par le client, le devis devient une facture.

##### Correction exercice 3 {collapsible="true"}

Voici la liste brute attendue :

| Terme extrait | Observation initiale |
|---------------|----------------------|
| Client | Entité, peut être particulier ou pro |
| Particulier | Type de client |
| Professionnel | Type de client |
| Nom du client | Propriété de Client |
| Téléphone | Propriété de Client |
| Adresse | Propriété de Client, multiple possible |
| Véhicule | Entité |
| Marque | Propriété de Véhicule |
| Modèle | Propriété de Véhicule |
| Immatriculation | Propriété de Véhicule, identifiant probable |
| Kilométrage | Propriété de Véhicule |
| Mécanicien | Entité, acteur du système |
| Devis | Entité |
| Pièce | Entité ou propriété de Devis |
| Temps de main d'œuvre estimé | Propriété de Devis |
| Facture | Entité, transformation du devis |

Notez plusieurs points importants :

- "Particulier" et "Professionnel" sont notés comme types de client.
  La décision finale (deux entités séparées ? une seule avec un
  attribut type ? héritage ?) sera prise au stade du MCD, pas ici.
- "Adresse" est signalée comme potentiellement multiple, ce qui
  influencera la modélisation (relation 1-N probable).
- "Facture" et "Devis" sont deux entités distinctes selon le texte,
  mais leur lien fort (le devis devient la facture) est noté pour
  être discuté plus tard.
- Le mécanicien apparaît comme un acteur ; la décision de le
  modéliser comme entité dépendra des règles de gestion à venir.

### Données pertinentes versus données parasites

Tous les noms que vous extrayez n'ont pas leur place dans un
dictionnaire de données. Certains ressemblent à des données mais ne
le sont pas, ou ne le sont plus quand on les regarde de près. Savoir
les écarter est aussi important que savoir extraire les vraies.

Plusieurs catégories de "fausses données" se cachent régulièrement
dans les documents métier. Premièrement, les **données purement
descriptives du contexte** qui ne seront jamais manipulées par le
système. Une phrase comme "notre entreprise est installée à Paris
depuis 1995" contient deux candidats apparents (Paris, 1995) qui
n'ont aucun intérêt si le système ne gère pas le siège social de la
société.

Deuxièmement, les **synthèses et résumés** : si le cahier des charges
dit "ce système gère trois types d'utilisateurs", il ne faut pas
inscrire "trois" comme une donnée. C'est une description, pas une
information à stocker. La donnée pertinente est le **type
d'utilisateur**, pas son comptage actuel.

Troisièmement, les **données purement techniques d'implémentation**
qui n'ont pas de sens métier : un identifiant interne généré par le
système peut éventuellement apparaître dans le dictionnaire si on
l'a prévu explicitement, mais des champs comme "date de création de
la ligne en base" relèvent de l'architecture technique, pas du
dictionnaire métier.

Quatrièmement, les **redondances exprimées différemment**. Quand un
texte parle du "client" en haut d'une page et de "l'acheteur" en bas,
il peut s'agir du même concept. Cette détection rejoint le piège des
synonymes traité plus loin.

```mermaid
flowchart TD
    A[Candidat-donnee] --> B{Manipulee par<br/>le systeme?}
    B -->|Non| C[Ecarter]
    B -->|Oui| D{Information ou<br/>simple description?}
    D -->|Description| C
    D -->|Information| E{Existe deja<br/>sous un autre nom?}
    E -->|Oui| F[Fusionner]
    E -->|Non| G[Conserver]
```

Une bonne grille de questions à se poser sur chaque candidat :

1. Cette donnée sera-t-elle saisie, calculée, affichée, modifiée ou
   exportée par le système ?
2. Sa modification a-t-elle un impact métier sur le système ?
3. Est-elle nécessaire pour répondre à un cas d'usage identifié ?

Si la réponse aux trois questions est non, la donnée n'a probablement
pas sa place dans le dictionnaire. Si la réponse est oui à au moins
une, conservez-la, quitte à la requalifier plus tard.

#### Exercice 4

Voici une liste brute extraite d'un cahier des charges pour un
système de gestion d'événements culturels. Pour chacune, indiquez si
elle doit être conservée, écartée ou demande clarification. Justifiez
brièvement.

1. Nom de l'événement
2. Capacité maximale de la salle
3. Notre association existe depuis 2003
4. Date de début de l'événement
5. Adresse postale du lieu
6. Trois bénévoles minimum pour la sécurité
7. Description de l'événement
8. Type de billet (plein tarif, tarif réduit, gratuit)
9. Nous travaillons avec plusieurs prestataires
10. Code couleur de la thématique culturelle

##### Correction exercice 4 {collapsible="true"}

1. **Nom de l'événement** : conserver. Donnée évidente, identifiante
   ou descriptive de l'entité Événement.

2. **Capacité maximale de la salle** : conserver. Information utile
   pour valider les réservations et limiter les ventes de billets.

3. **Notre association existe depuis 2003** : écarter. Contexte
   descriptif sans intérêt opérationnel pour le système.

4. **Date de début de l'événement** : conserver. Propriété cruciale,
   utilisée pour le planning et la billetterie.

5. **Adresse postale du lieu** : conserver. Soit propriété directe de
   Événement, soit du Lieu si on modélise les lieux comme entités.

6. **Trois bénévoles minimum pour la sécurité** : à clarifier. Le
   "trois" n'est pas une donnée, c'est une **règle de gestion**. La
   donnée à retenir est "nombre de bénévoles affectés" et le seuil
   apparaîtra dans une règle métier associée.

7. **Description de l'événement** : conserver. Texte libre utile dans
   la plupart des cas d'usage.

8. **Type de billet** : conserver. Donnée nettement métier, avec
   probablement des règles tarifaires associées.

9. **Nous travaillons avec plusieurs prestataires** : à clarifier.
   "Plusieurs" n'est pas une donnée. En revanche, le concept
   "prestataire" mérite d'être recensé : il existe vraisemblablement
   une entité Prestataire à modéliser.

10. **Code couleur de la thématique culturelle** : à clarifier. Si
    l'interface affiche les événements colorés selon leur thème, oui.
    Si c'est une simple précision visuelle interne au document, non.
    Ce cas illustre la nécessité d'interroger le besoin métier précis.

### Synonymes et homonymes

Voici deux pièges qui font perdre du temps même aux analystes
expérimentés. Les **synonymes** désignent un même concept sous
plusieurs noms différents. Les **homonymes** désignent à l'inverse
deux concepts différents sous un même nom. Les deux corrompent
silencieusement un dictionnaire si on ne les traque pas activement.

Reprenons l'exemple introductif du module. Une entreprise commerciale
parle indifféremment de "client", "acheteur", "membre", "porteur de
carte" ou "compte". Si le dictionnaire conserve ces cinq termes comme
des entrées distinctes, vous créerez cinq tables différentes, ou pire
encore une table aux relations inextricables, alors qu'une seule était
nécessaire. C'est un cas typique de synonymie.

À l'inverse, dans la même entreprise, le mot "facture" peut désigner
selon l'interlocuteur soit le document légal envoyé au client, soit
la facture fournisseur reçue par la comptabilité, soit la facture
proforma utilisée comme bon de commande. Un même mot, trois objets
métier complètement différents. C'est l'homonymie.

La détection se fait en plusieurs passes. Premièrement, par
**regroupement sémantique** : vous parcourez votre liste brute et
vous rapprochez les termes qui semblent désigner la même chose.
Deuxièmement, par **questionnement actif** auprès des sources métier :
"quand vous parlez de client, parlez-vous bien de la même personne
que ce que mon collègue appelle membre ?". Troisièmement, par
**examen des règles de gestion** associées : si deux mots déclenchent
les mêmes traitements et obéissent aux mêmes contraintes, ils sont
probablement synonymes ; s'ils déclenchent des traitements
différents, ils sont probablement distincts même s'ils se ressemblent.

```mermaid
flowchart TD
    A[Liste brute] --> B[Regroupement<br/>semantique]
    B --> C{Memes regles<br/>de gestion?}
    C -->|Oui| D[Synonymes - fusionner]
    C -->|Non, regles differentes| E[Homonymes - dissocier]
    D --> F[Choisir un nom canonique]
    E --> G[Choisir des noms distincts]
    F --> H[Dictionnaire epure]
    G --> H
```

Une règle de bon sens : pour les synonymes, choisissez le nom le plus
métier et le plus précis comme **nom canonique**. Pour les homonymes,
inventez deux noms distincts et explicites, quitte à enrichir le
vocabulaire d'origine. "Facture" peut devenir "facture_client" et
"facture_fournisseur".

#### Exemple pratique {id="exemple-pratique-4"}

Dans le contexte d'une plateforme RH, une liste brute contenait les
termes suivants :

- Collaborateur
- Salarié
- Employé
- Personnel
- Membre de l'équipe
- Manager

Après questionnement, il apparaît que les cinq premiers termes
désignent tous la même réalité : une personne ayant un contrat de
travail avec l'entreprise. Manager désigne en revanche un rôle
particulier de certains collaborateurs.

Décisions retenues :

- **Synonymes** Collaborateur, Salarié, Employé, Personnel,
  Membre de l'équipe → tous regroupés sous le nom canonique
  **Collaborateur**
- **Manager** conservé comme entrée distincte, modélisé soit comme
  rôle (attribut), soit comme relation hiérarchique entre
  collaborateurs (à décider au stade du MCD)

#### Exercice 5

Dans une bibliothèque municipale, un cahier des charges utilise les
termes suivants : "ouvrage", "livre", "exemplaire", "manuel",
"document", "publication", "édition". Toutes ces données ne désignent
pas la même chose. Proposez un regroupement raisonné en justifiant
chaque décision.

##### Correction exercice 5 {collapsible="true"}

Voici une analyse possible, sachant qu'en pratique le questionnement
auprès du personnel de la bibliothèque serait nécessaire pour
confirmer.

Décomposition proposée :

- **Ouvrage / Livre / Manuel / Publication** : probablement
  synonymes, désignent le **livre comme œuvre intellectuelle**
  (titre, auteur, contenu). Un Harry Potter est un seul ouvrage,
  quel que soit le nombre d'exemplaires en rayon.

- **Exemplaire** : désigne **l'objet physique** que l'on emprunte.
  Une bibliothèque peut avoir trois exemplaires du même ouvrage.
  C'est donc un concept **distinct** de Ouvrage.

- **Édition** : désigne une **version particulière** d'un ouvrage,
  par exemple "édition de 2015 chez Gallimard" versus "édition de
  poche de 2020 chez Folio". Concept distinct de Ouvrage et
  d'Exemplaire.

- **Document** : terme ambigu. Selon le contexte, peut désigner
  l'œuvre, la version éditée, ou un type plus large incluant
  périodiques, DVD, etc. À clarifier impérativement avec la
  bibliothèque.

Proposition de dictionnaire épuré :

- **Ouvrage** (œuvre intellectuelle)
- **Édition** (version éditée d'un ouvrage)
- **Exemplaire** (objet physique d'une édition)
- **Document** : à demander, probablement homonyme à clarifier

On passe ainsi de sept termes flous à trois ou quatre concepts
distincts et précis. Le modèle final pourra alors représenter
proprement la chaîne : un ouvrage donne lieu à plusieurs éditions,
chaque édition existe en plusieurs exemplaires.

## Exercice final

Vous reprenez la modélisation d'une application de gestion
hospitalière laissée en plan par votre prédécesseur. Vous trouvez la
liste brute suivante dans ses notes, sans aucune annotation :

> patient, malade, hospitalisé, dossier patient, dossier médical,
> consultation, visite, examen, analyse, médecin, praticien, docteur,
> infirmier, soignant, lit, chambre, service, étage, ordonnance,
> prescription, médicament, traitement, posologie, allergie,
> antécédent, urgence

Votre mission : produire une analyse synthétique en identifiant les
groupes de synonymes à fusionner, les éventuels homonymes à clarifier,
les vraies données pertinentes à conserver, et les questions que
vous poseriez à l'équipe médicale pour lever les ambiguïtés
restantes.

### Correction exercice final {collapsible="true"}

Voici une analyse possible, structurée en quatre temps.

**Groupes de synonymes identifiés**

- patient / malade / hospitalisé → tous trois désignent une personne
  prise en charge. **Nom canonique retenu : Patient** (terme neutre,
  utilisé hors hospitalisation aussi). Note : "hospitalisé" peut
  aussi être un état temporaire, à distinguer de la personne.

- médecin / praticien / docteur → désignent le professionnel médical.
  **Nom canonique : Médecin** (le plus simple et le plus courant).

- ordonnance / prescription → désignent le même document délivré par
  le médecin. **Nom canonique : Ordonnance**.

- antécédent / allergie → souvent regroupés mais en réalité distincts.
  Une allergie est un type d'antécédent. À traiter comme données
  liées mais non synonymes.

**Homonymes potentiels à clarifier**

- dossier patient / dossier médical → semblent identiques mais
  peuvent désigner deux objets différents : le dossier
  administratif (identité, prise en charge) versus le dossier
  médical proprement dit (historique de santé). Question à poser.

- consultation / visite / examen → potentielle confusion. Une
  consultation est probablement un acte médical avec discussion ;
  une visite peut désigner soit une consultation, soit la tournée
  hospitalière d'un médecin ; un examen peut être un acte
  technique (radio, scanner). À démêler.

- traitement / médicament / posologie → trois concepts liés mais
  distincts. Un traitement est une démarche thérapeutique pouvant
  inclure plusieurs médicaments avec leurs posologies.

- service / étage → ne sont pas synonymes mais semblent confondus
  dans les notes. Un service peut s'étendre sur plusieurs étages
  et inversement. À clarifier.

- infirmier / soignant → soignant est un terme plus large incluant
  potentiellement aides-soignants, infirmiers, kinés. À préciser.

**Données pertinentes à conserver après nettoyage**

- Patient
- Médecin
- Infirmier (ou Soignant, à clarifier)
- Consultation, Examen (avec leur typologie clarifiée)
- Ordonnance
- Médicament
- Posologie
- Traitement
- Allergie
- Antécédent
- Lit
- Chambre
- Service
- Urgence (statut ou service spécifique ? à clarifier)

**Questions à poser à l'équipe médicale**

1. Existe-t-il chez vous une distinction administrative et juridique
   entre "dossier patient" et "dossier médical" ?
2. Comment distinguez-vous une consultation, une visite et un
   examen dans votre vocabulaire quotidien ?
3. Le terme "urgence" désigne-t-il un service hospitalier, un état
   du patient, ou un type d'admission ?
4. La hiérarchie service-étage-chambre-lit est-elle strictement
   imbriquée ou ces concepts peuvent-ils se croiser ?
5. Quels métiers du soin doivent être distingués dans le système ?

Cette analyse réduit la liste initiale de 25 termes à environ 14
entrées potentielles, dont plusieurs nécessitent une validation
métier avant d'être figées. Sans ce travail, le dictionnaire aurait
contenu des entrées redondantes ou ambiguës, et le MCD résultant
aurait été inutilisable.

## Conclusion de la partie

Cette partie vous a outillé pour le travail effectif de recensement.
Vous savez maintenant pratiquer une extraction systématique à partir
d'un document, distinguer les données pertinentes des éléments
parasites, et débusquer les pièges classiques que sont les synonymes
et les homonymes. Vous avez aussi compris que ce travail n'est pas un
exercice purement individuel : il implique des allers-retours avec les
parties prenantes métier pour lever les ambiguïtés.

La partie suivante aborde la structuration formelle du dictionnaire :
quelles colonnes y faire figurer, comment les remplir avec rigueur,
et comment épurer le résultat avant de passer aux étapes suivantes
de MERISE.

# Module 8 : Diagrammes Entity/Relationship (E/R)

## Introduction

Vous venez de maîtriser MERISE et son formalisme à la française :
entités, associations, cardinalités au format (min, max). Excellente
nouvelle ! Mais que se passe-t-il le jour où vous ouvrez MySQL
Workbench pour rétro-modéliser une base existante ? Le jour où votre
équipe internationale vous partage un schéma sur dbdiagram.io ? Le
jour où la documentation officielle de PostgreSQL illustre une
fonctionnalité avec un diagramme bizarre ? Soudain, plus de losanges,
plus de cardinalités (0, n). À la place, des rectangles reliés par
des traits qui se terminent par d'étranges symboles ressemblant à des
pattes d'oiseau.

Ces traits, ce sont les pattes de corbeau (*crow's foot*), la
notation aujourd'hui dominante à l'échelle mondiale. Et avant elle,
il y a eu la notation historique de Peter Chen, le père du
diagramme Entity/Relationship en 1976. MERISE et E/R ne sont pas des
méthodes rivales : ce sont deux dialectes d'une même langue. Un bon
concepteur français doit savoir lire et produire les deux, car
MERISE règne sur la formation et l'administration françaises, tandis
que E/R s'impose dans l'écrasante majorité des outils du marché et
de la documentation technique internationale.

Imaginez que vous parlez parfaitement l'espagnol castillan, mais que
vous arrivez en Argentine : la langue est la même, pourtant l'accent
et certains mots vous déstabilisent. C'est exactement ce que vit un
développeur formé uniquement à MERISE lorsqu'il découvre la notation
Crow's Foot dans son premier emploi. La bonne nouvelle, c'est que la
traduction est mécanique. La mauvaise, c'est qu'un détail
contre-intuitif fait trébucher tout le monde au moins une fois : la
position des cardinalités s'inverse entre MERISE et Crow's Foot.
Vous lirez bientôt pourquoi, et surtout comment ne plus jamais vous
y perdre.

Sur le plan professionnel, cette polyvalence est attendue de vous.
En entreprise, vous rencontrerez quatre situations classiques : un
client qui exige MERISE car son cahier des charges historique
l'impose ; une équipe agile internationale qui modélise sur
dbdiagram.io en Crow's Foot ; un architecte qui livre un diagramme
de classes UML que vous devez transposer en schéma relationnel ; et
enfin une documentation technique partagée en Markdown qui contient
des diagrammes Mermaid versionnés avec le code. Maîtriser ces quatre
notations vous rend immédiatement opérationnel et crédible.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Identifier et nommer les principales notations de modélisation
  conceptuelle des données (Chen, Crow's Foot, UML, MERISE)
- Lire un diagramme Entity/Relationship en notation Crow's Foot et
  en extraire les cardinalités sans erreur d'inversion
- Produire un même schéma de données dans plusieurs notations et
  justifier les choix
- Convertir un MCD MERISE vers un diagramme E/R en notation
  Crow's Foot et inversement
- Utiliser au moins deux outils modernes de modélisation
  (dbdiagram.io, Mermaid) et générer un diagramme intégrable à une
  documentation technique
- Comparer les notations sur des critères concrets (lisibilité,
  expressivité, intégration outillage) et conseiller une équipe sur
  un choix raisonné

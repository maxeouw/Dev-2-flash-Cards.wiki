# Wiki personnel Eddward Gay

## Nom de l'étudiant

Gay Edward

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

Les 5 premiers points du cahier des charges ont été initalement réalisés par ma part en suivant les besoins et intentions du client et ont été modifier par aprés par mes collégues. Ces points sont les suivants:

- 1. Contexte et définition du problème
- 2. Objectifs du projet
- 3. Périmètre et limites du projet
- 4. Fonctionnalités attendues
- 5. Contraintes techniques et autres

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

Une premiere version du diagramme UML à été réalisée par ma part, il contenait l'entiereté des classes prévues pour le projet. Suite aux remarques reçues apres la premiere séance nous avons réduits le diagramme en incorporant uniquement les classes de données. J'ai ensuite effectué des modifications concernant le sens de la relation. Après la deuxieme séance, de nouvelles instructions nous ont été donné car il n'y avait pas assez de classes en relations dans le diagramme. J'ai donc effectués les derniers changements et ai rajouté les autres classes en relation avec celles présentent dans le diagramme de base. Aprés cela j'ai également changé les noms des classes sur l'uml afin que ceux-ci soient cohérant avec le code.

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

L'entiereté du code à été écrit suivant les carractéristiques de la programmation orientée objet. Chaque classe contient un constructeur qui crée l'objet pour pouvoir l'instancier. Plusieurs facettes de la POO sont utilisées dans notre code:

#### Héritage:

Chaque pages de l'applications héritent de la page main_window.py, celle-ci contient plusieurs attributs dans son constructeur et les faits hériter aux différentes pages de l'applications.

Par exemple, dans la page d'ajout des fiches "add_card_page.py" la classe AddFormPage hérite de certains attributs de sa classe mére (MainWindow) via super().__init__():

<img width="960" height="122" alt="image" src="https://github.com/user-attachments/assets/a657a30e-755b-4e96-8f37-79e57b703c2b" />

#### Agrégation:

La classe FormsManager crée les fiches et les decks au sain de son constructeur mais celles-ci existent ailleurs de FormsManager et ne dépendent pas du cycle de vie de la classe, il s'agit donc d'une relation d'aggrégation entre les deux classes:

<img width="704" height="332" alt="image" src="https://github.com/user-attachments/assets/4eb1e5a7-0118-409b-8edc-9d6ebef69fdc" />

#### Encapsulation:

### 4. Séance 2 — @property

Dans la classe FormsManager, l'attribut __next_deck_id est un attribut privé et dois etre accédé via le getter next_deck_id()

### 5. Séance 2 — Containers

### 6. Séance 2 — Exception

### 7. Séance 2 — Avancé

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

### 10. Séance 3 — Git

## Bonus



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

L'entiereté du code à été écrit suivant les carractéristiques de la programmation orientée objet. Chaque classe contient un constructeur qui crée l'objet pour pouvoir l'instancier. 

<img width="746" height="528" alt="image" src="https://github.com/user-attachments/assets/90e271be-7506-4867-861e-59d0464e881e" />

Ici nous avons la classe FormsManager qui gere les cards, celle-ci contient un constructeur __init__()

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/107aeccc94b12d1df2e0d81e3e1dc5f658751eb2)

Plusieurs facettes de la POO sont utilisées dans notre code:

#### Héritage:

Chaque pages de l'applications héritent de la page main_window.py, celle-ci contient plusieurs attributs dans son constructeur et les faits hériter aux différentes pages de l'applications.

Par exemple, dans la page d'ajout des fiches "add_card_page.py" la classe AddFormPage hérite de certains attributs de sa classe mére (MainWindow) via super().__init__():

<img width="960" height="122" alt="image" src="https://github.com/user-attachments/assets/a657a30e-755b-4e96-8f37-79e57b703c2b" />

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/68527e92a88e68252f224a5c9d583dc8af360bce)

#### Agrégation:

La classe FormsManager crée les fiches et les decks au sain de son constructeur mais celles-ci existent ailleurs de FormsManager et ne dépendent pas du cycle de vie de la classe, il s'agit donc d'une relation d'aggrégation entre les deux classes:

<img width="704" height="332" alt="image" src="https://github.com/user-attachments/assets/4eb1e5a7-0118-409b-8edc-9d6ebef69fdc" />

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/107aeccc94b12d1df2e0d81e3e1dc5f658751eb2)

### 4. Séance 2 — @property

Dans la classe FormsManager, l'attribut __next_deck_id est un attribut privé et dois etre accédé via le getter next_deck_id()

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/5327006b4296fc1e038b0a3b8afa24838f6ad868)

<img width="1220" height="400" alt="image" src="https://github.com/user-attachments/assets/360c114a-c9c1-4876-be73-4cb3aac74d8d" />

### 5. Séance 2 — Containers

Nous utilisons les containers dans le code sous forme de listes.
Dans la classe FormsManager, les fiches et les decks sont créés sous forme de listes python:

<img width="518" height="78" alt="image" src="https://github.com/user-attachments/assets/f90d99b2-bac3-416a-87e9-9200e5d3cefa" />

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/107aeccc94b12d1df2e0d81e3e1dc5f658751eb2)

### 6. Séance 2 — Exception

La classe FormsManager continent une méthode pour lier les decks à des fiches, une classe à été créée pour relever une exception si les decks sont introuvables. 

<img width="764" height="120" alt="image" src="https://github.com/user-attachments/assets/893d0c35-0091-4561-affd-e8b7882d316a" />

L'exception est donc relevée dans la méthode ajouter_fiche_a_deck()

<img width="886" height="44" alt="image" src="https://github.com/user-attachments/assets/55beb2cd-5097-4db9-ae80-ea10488efb25" />

Et elle est lancée et attrapée dans la classe DeckDetailPage qui sert à éditer les decks: l'exception est lancée (try) lorsque la méthode ajouter_fiche_a_deck est appelée, et est attrappée (Except) lorsque le deck est introuvable ou lorsqu'une autre erreur inconnue apparait.

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/1f76015e8902e711955f09deb4ceecf0b74cbb17)

### 7. Séance 2 — Avancé

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

#### Spécifications:

Des spécifications pre post ont été ajoutées pour la méthode create_form dans formsManager: 

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/b4b0fa27a1bbd69f045408b3298ae27bf692382a)

Ainsi que pour la méthode delete_forms de la classe formsManager:

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/fe4ac47aa0624e2066539367e51a7a056a2a7705)

#### Tests unitaires

des tests unitaires ont été réalisé pour les méthodes create_forms et delete_forms de la classe formsManager:

[Lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/commit/5e0351229e787565e7a983249b85195a16e538c5)

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

#### En pratique:

J'ai en premier lieu réalisé la premiere version du cahier des charges qui contenait les 5 premiers points. En parallele à cela j'ai également créé l'arborescence du projet ainsi que la premiere page en ui au début de la phase de développement. J'ai ensuite réalisé plusieurs fonctionnalités de l'application, notement le systeme de révision des cartes, d'abord en console interractive et ensuite sur une interface utilisateur. Mais aussi sur la logique métiers de gestion des cartes en créant la classe FormsManager et les classes de données Card et Deck.

#### Dans l'organisation:

J'ai initié un repository github afin de pouvoir collaborer sur le code plus facilement ainsi qu'un github project pour se répartir les taches techniques et user story plus facilement.

### 10. Séance 3 — Git

#### Formats de noms de commit:

Mes commits sont à chaque fois écrit sous le format suivant: "[Type de commit] Precision du message"

#### Nombre de commits:

J'ai réalisé 21 commits lors du projet

#### Utilisation de branches:

Nous avons uniquement travaillé avec la branche main. Cela s'est bien déroulé étant donné que nous étions en communications constantes pour les éventuels changements. Nous avions cela-dit établit les régles de bases pour le bon fonctionnement d'un projet avec une seule branche:
- Faire des pull régulierement 
- Vérifier que toutes les fonctionnalité de l'application fonctionnent avant de push ses modifications
- Prévenir le reste du groupe des modifications que l'on compte faire afin de ne pas travailler à plusieurs sur la meme chose.

## Bonus

### Github Project

Nous avons utilisé github project pour répartir les taches en User Stories.

[Lien du github project](https://github.com/users/maxeouw/projects/2)

### Model View Controller (MVC)

Notre application intégre bien les pratiques du MVC, notre logique métiers est placée dans un dossier core et séparée de l'interface utilisateur placée dans un dossier ui.



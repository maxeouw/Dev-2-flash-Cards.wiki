# Wiki personnel Liam Gérard

## Nom de l'étudiant

Gérard Liam

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

## Concevoir et modéliser une solution sur base d’un cahier des charges

Les 5 premiers points du cahier des charges ont été initialement réalisés Gay Edward. Ces points sont les suivants:

- 1. Contexte et définition du problème
- 2. Objectifs du projet
- 3. Périmètre et limites du projet
- 4. Fonctionnalités attendues
- 5. Contraintes techniques et autres

Je les ai modifiés afin qu'ils correspondent plus aux attentes et soient plus professionnels, tout en réduisant les répétitions entre les différents points abordés dans ce cahier des charges.  

(https://github.com/maxeouw/Dev-2-flash-Cards/wiki/Cahier-des-charges/_compare/182bdab993ab48691bff37f9d1983b7b10adc555...618060174e905fd23f37ede99671dc4a22657e09)

### 2. Séance 1 – UML

J’ai retravaillé le schéma UML initial (proposé par Edward) pour le rapprocher davantage des attentes du projet :

- en ajoutant des attributs et des méthodes aux classes afin de mieux refléter la logique métier réelle ;
- en corrigeant et ajustant les cardinalités entre les classes pour qu’elles correspondent davantage à la réalité fonctionnelle du projet.

Ce travail a permis d’avoir un UML plus cohérent avec le code que nous avons commencé à développer ensuite.


### 3. Séance 1 — Base OO

L'ensemble du code a été conçu en respectant les principes de la programmation orientée objet. Chaque classe définit la structure et le comportement des objets manipulés par l'application.

#### Héritage:

- L'héritage est un mécanisme qui permet de créer des nouvelles classes basées sur les anciennes, favorisant la réutilisation du code. 

Dans notre application, toutes les pages de l'interface graphique héritent de la classe ttk.Frame. Sur le screen, la classe FichesViewPage, que l'on peut retrouver dans le fichier Fiches_view.py, hérite de ttk.Frame, ce qui lui permet de se comporter comme un conteneur graphique standard tout en ajoutant ses propres spécificités.

<img width="690" height="86" alt="image" src="https://github.com/user-attachments/assets/1b3d6e3b-05e4-4b38-b91a-fd494ba679a7" />

L'appel super().__init__(parent) permet d'initialiser la classe mère (ttk.Frame) avant d'ajouter les onglets spécifiques à la page d'ajout.

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/5a496386158c005306904808ec1c5112e5e720c9

#### Agrégation:

- L'agrégation est le fait qu'une classe en utilise une autre sans que le cycle de vie de ces deux classes soit lié.

Un exemple probant se trouve dans la classe EditFormPage, que l'on peut trouver fichier edit_format_page.py. Cette classe a besoin de FormsManager pour effectuer des modifications sur les fiches, mais elle ne le crée pas elle-même. Le gestionnaire lui est "injecté" via le constructeur.

<img width="643" height="106" alt="image" src="https://github.com/user-attachments/assets/643b274b-7f08-431a-9daa-9802243f9ec2" />

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/e60f6f39f9a89742bcd3c3c5e57d98385a227d19

#### Encapsulation:

- L'encapsulation consiste à regrouper les attributs et les méthodes qui les manipulent au sein d'une même classe, tout en cachant les détails d'implémentation. Cela protège la classe d'un changement accidentel du code.

<img width="924" height="683" alt="image" src="https://github.com/user-attachments/assets/3520d4b9-2ed5-48a1-b023-6553dc0dd0be" />

Dans la classe Form, que l'on peut trouver dans le fichier models.py, nous utilisons des propriétés (@property) pour contrôler l'accès à certaines données. Par exemple, l'attribut `reponse` est une propriété qui permet de maintenir la compatibilité avec l'ancien code qui s'attendait à une chaîne unique, alors que nous stockons désormais une liste de réponses.

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/de106116d97165d053576a132700d3871095921f

### 4. Séance 2 — @property

- Les décorateurs `@property` permettent d'accéder à des méthodes comme s'il s'agissait d'attributs classiques, tout en gardant la possibilité d'ajouter une logique de validation ou de transformation lors de l'accès ou de la modification (via le setter).

Dans la classe `Form` que l'on trouve dans le fichier models.py, nous avons utilisé `@property` pour gérer la compatibilité entre l'ancien format (qui n'autorisait une seule réponse) et le nouveau format (désormais une liste de réponses multiples).

<img width="909" height="298" alt="image" src="https://github.com/user-attachments/assets/a8a7764a-d3b8-4272-aee2-f10d77e6bfc9" />

Grâce à cela, on peut écrire `ma_fiche.reponse` = "Bruxelles" et le setter transformera automatiquement cette valeur en ["Bruxelles"] pour la stocker dans l'attribut réel `self.reponses`.

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/de106116d97165d053576a132700d3871095921f


### 5. Séance 2 — Containers

- Les containers sont des structures de données permettant de stocker et d'organiser plusieurs objets.

Dans la classe `RevisionSessionPage` que l'on peut trouver dans le fichier `revision_session_page.py`, nous initialisons un conteneur vide `self.fiches` dans le constructeur. Ce conteneur sera par la suite rempli avec les objets `Form` à réviser, permettant de naviguer facilement d'une fiche à une autre grâce à un index (nommé `current_index`)

<img width="908" height="286" alt="image" src="https://github.com/user-attachments/assets/39cba0f3-df80-4dba-a3c4-9767feb0c869" />

La liste `self.fiches = []` sert de conteneur temporaire pour manipuler l'ensemble de la session de révision comme une séquence ordonnée.

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/de106116d97165d053576a132700d3871095921f

### 6. Séance 2 — Exception

- La gestion des exceptions permet de traiter les erreurs sans faire planter l'application. Nous avons implanté ici un mode de programmation par contrat (PRE/POST/RAISE).

<img width="1031" height="628" alt="image" src="https://github.com/user-attachments/assets/99188c07-df8c-4a05-a47d-3f9003b47f6e" />

Dans la méthode `create_deck` présente dans formManager.py, nous avons défini un contrat clair : 

- PRE : le nom ne peut être vide

- RAISE : si cette condition n'est pas respectée, une exception `DeckCreationError` est levée

<img width="662" height="131" alt="image" src="https://github.com/user-attachments/assets/44571b29-be60-4f9e-828e-47d47c63dbcb" />


Cette exception est ensuite capturée et gérée dans l'interface graphique par le `try/exept`, et renvoie un message afin d'informer l'utilisateur de l'erreur.

<img width="912" height="422" alt="image" src="https://github.com/user-attachments/assets/dd3527df-7743-46e5-bd58-c2056fd6d4a6" />

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/6f43919ad814d0fceb82cd1de7b532f5d0ae9741

### 7. Séance 2 — Avancé

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

#### Tests unitaires 

Pour garantir la robustesse des nouvelles fonctionnalités, une suite de tests unitaires a été mise en place en utilisant le framework `unittest` et le module `unittest.mock` pour simuler la base de données.

Ces tests valident trois scénarios critiques :

- Gestion des réponses multiples : Vérification que la création d'une fiche accepte et stocke correctement une liste de réponses (ex: ["Bruxelles", "Brussels"]) au lieu d'une valeur unique.

- Création sécurisée de decks : Validation que la création d'un deck fonctionne pour un nom valide, mais lève bien l'exception DeckCreationError si le nom est vide ou invalide (respect du contrat PRE/RAISE).

- Persistance des modifications : Contrôle que la méthode modify_form met correctement à jour l'objet en mémoire et appelle la méthode de persistance correspondante.

L'exécution de la suite de tests confirme que ces comportements sont conformes aux spécifications (4 tests passés avec succès en 0.005s).

<img width="1013" height="131" alt="image" src="https://github.com/user-attachments/assets/4fa7695f-6be0-4733-96bf-67f7c77901a3" />

Ces tests ont été créés grâce à l'intelligence artificielle via le prompt : peux tu me générer des tests différents qui tournent autour de la création de plusieurs réponses pour une question et de la création d'un deck ainsi que de la possibilité de modifier une fiche?

lien commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/6514a0de1c244d27d5501d29c0c0925fde2059ab

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

Mon implication dans le projet s'est articulée autour de deux axes principaux : l'amélioration structurelle du projet et le développement de différentes fonctionnalités clés.

- Amélioration du Cahier des Charges & Conception
J'ai participé activement à la révision et à l'enrichissement du cahier des charges initial. J'ai notamment aidé à clarifier les spécifications techniques concernant la gestion des données (passage d'une réponse unique à des réponses multiples) et la structuration des exceptions, garantissant ainsi une base plus solide pour le développement.

**Développement de Fonctionnalités Clés**  
J'ai pris en charge l'implémentation de plusieurs modules essentiels à l'expérience utilisateur :

- Gestion avancée des fiches : Développement complet du système de modification (`modify_form`), permettant de mettre à jour les questions et réponses en temps réel, aussi bien en mémoire que dans la base de données.

- Système de Decks : Implémentation de la logique de création de paquets de cartes (`create_deck`), incluant la validation des données et la gestion des erreurs via des exceptions personnalisées (`DeckCreationError`).

- Support des réponses multiples : Adaptation du modèle de données (`Form`) et de la logique de validation (`valider_reponse`) pour supporter plusieurs variantes de réponses correctes, améliorant ainsi la flexibilité de l'apprentissage et assouplissant la correction.

**Qualité logicielle** 

J'ai également contribué à la fiabilisation du code en mettant en place des tests unitaires ciblés (avec unittest et Mock) pour valider mes implémentations, assurant ainsi le bon fonctionnement des fonctionnalités critiques comme la création de decks et la gestion des réponses.


### 10. Séance 3 — Git

#### Format des commits

(git commit -m "mon message") Le message de mes commits permet de comprendre en une phrase ce que j'ai fait précisément.

<img width="1025" height="65" alt="image" src="https://github.com/user-attachments/assets/ee0c8020-b146-4d9f-93a4-188b759e079b" />

J'ai au total 9 commits au moment ou j'écris ce wiki (vendredi 19/12/2025) mais cela va changer car je vais participer à la finalisation du projet.
Ces commits on tous été fait sur la branche `main`.

## Bonus

**Github Project**

Nous avons utilisé github project pour répartir les taches en User Stories.

[Lien du github project](https://github.com/users/maxeouw/projects/2)

**Model View Controller (MVC)**

Notre application intégre bien les pratiques du MVC, notre logique métiers est placée dans un dossier core et séparée de l'interface utilisateur placée dans un dossier ui.
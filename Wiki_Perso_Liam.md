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

Dans notre application, toutes les pages de l'interface graphique héritent de la classe ttk.Frame. Sur le screen, la classe AddFormPage, que l'on peut retrouver dans le fichier add_form_page.py, hérite de ttk.Frame, ce qui lui permet de se comporter comme un conteneur graphique standard tout en ajoutant ses propres spécificités.

<img width="666" height="110" alt="image" src="https://github.com/user-attachments/assets/925582b0-0dc5-462a-a0b5-08f035bfbcd1" />

L'appel super().__init__(parent) permet d'initialiser la classe mère (ttk.Frame) avant d'ajouter les onglets spécifiques à la page d'ajout.

#### Agrégation:

- L'agrégation est le fait qu'une classe en utilise une autre sans que le cycle de vie de ces deux classes soit lié.

On peut voir que la classe FormsManager gère les listes de fiches et de decks. Même si FormsManager manipule ces objets, leur cycle de vie n'est pas lié et les listes et decks sont des entités indépendantes qui peuvent exister en dehors du gestionnaire, notamment dans la base de données.

<img width="786" height="357" alt="image" src="https://github.com/user-attachments/assets/59cfd741-a50e-4d55-939e-87d825c43f17" />


#### Encapsulation:

- L'encapsulation consiste à regrouper les attributs et les méthodes qui les manipulent au sein d'une même classe, tout en cachant les détails d'implémentation. Cela protège la classe d'un changement accidentel du code.

<img width="924" height="683" alt="image" src="https://github.com/user-attachments/assets/3520d4b9-2ed5-48a1-b023-6553dc0dd0be" />

Dans la classe Form, que l'on peut trouver dans le fichier models.py, nous utilisons des propriétés (@property) pour contrôler l'accès à certaines données. Par exemple, l'attribut `reponse` est une propriété qui permet de maintenir la compatibilité avec l'ancien code qui s'attendait à une chaîne unique, alors que nous stockons désormais une liste de réponses.

### 4. Séance 2 — @property

- Les décorateurs `@property` permettent d'accéder à des méthodes comme s'il s'agissait d'attributs classiques, tout en gardant la possibilité d'ajouter une logique de validation ou de transformation lors de l'accès ou de la modification (via le setter).

Dans la classe `Form` que l'on trouve dans le fichier models.py, nous avons utilisé `@property` pour gérer la compatibilité entre l'ancien format (qui n'autorisait une seule réponse) et le nouveau format (désormais une liste de réponses multiples).

<img width="909" height="298" alt="image" src="https://github.com/user-attachments/assets/a8a7764a-d3b8-4272-aee2-f10d77e6bfc9" />

Grâce à cela, on peut écrire `ma_fiche.reponse` = "Bruxelles" et le setter transformera automatiquement cette valeur en ["Bruxelles"] pour la stocker dans l'attribut réel `self.reponses`.

### 5. Séance 2 — Containers

- Les containers sont des structures de données permettant de stocker et d'organiser plusieurs objets.

Dans la méthode `load_all_decks` de la classe `StorageManager` que l'on peut trouver dans le fichier storage.py, nous utilisons une liste pour collecter les objets Deck au fur et à mesure que nous les reconstruisons depuis la base de données

<img width="1105" height="622" alt="image" src="https://github.com/user-attachments/assets/77b608ab-19a2-4d96-b64b-5edf32ee097a" />

La liste `decks[]` sert de conteneur temporaire pour transmettre tous les objets du gestionnaire de stockage vers le gestionnaire de formulaires.

### 6. Séance 2 — Exception

- La gestion des exceptions permet de traiter les erreurs sans faire planter l'application.

<img width="809" height="191" alt="image" src="https://github.com/user-attachments/assets/a2d7e3fc-a586-43cf-ad34-500c97a0d40d" />

Gestion des erreurs en SQL dans la classe StorageManager dans le fichier storage.py. Le code est actuellement commenté mais il permet, si déommenté, d'ignorer des erreurs lors du `DROP TABLE (par exemple si la table n'existe pas) afin de ne pas faire planter le programme.

### 7. Séance 2 — Avancé

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

### 10. Séance 3 — Git

## Bonus


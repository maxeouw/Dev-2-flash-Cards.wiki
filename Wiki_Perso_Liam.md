# Wiki personnel Eddward Gay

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


### 3. Séance 1 — Interface Utilisateur et Gestion des Fiches

Lors de cette première étape du projet, j’ai travaillé sur l’**interface utilisateur (front-end)** afin d’ajouter des fonctionnalités de gestion des fiches directement depuis l’application.

#### Objectifs réalisés

**Ajout de fonctionnalités de gestion des fiches (CRUD côté UI) :**

- Implémentation d’une **page de liste des fiches** affichant les questions et réponses sous forme de tableau.
- Ajout d’un **double-clic sur une fiche** pour ouvrir une page dédiée à son édition.
- Création d’une **page d’édition de fiche** permettant :
  - de **modifier** la question et la réponse d’une fiche,
  - de **supprimer** une fiche (avec fenêtre de confirmation),
  - de **retourner** à la liste des fiches.

**Travail sur l’architecture UI :**

- Mise en place d’une navigation multi-pages avec un conteneur central et des pages Tkinter (`ttk.Frame`) pour :
  - le menu principal,
  - la gestion des fiches,
  - l’ajout de fiches,
  - l’édition de fiches.
- Utilisation de Tkinter/ttk pour les composants graphiques (boutons, labels, tableaux) avec un style visuel cohérent (thème `clam`, couleurs et polices uniformes).

<img width="1323" height="180" alt="image" src="https://github.com/user-attachments/assets/502fc5c4-18b8-4c9d-90a7-437e99f6c1e7" />

<img width="956" height="763" alt="image" src="https://github.com/user-attachments/assets/cd5317d0-f0f6-40a2-86a1-8502a3b84f8f" />

<img width="804" height="536" alt="image" src="https://github.com/user-attachments/assets/014339aa-730e-4068-9849-7ade616a31c6" />


#### Limites à ce stade

À ce moment du projet, la **base de données n’était pas encore connectée** à ces actions :

- Les boutons **Modifier** et **Supprimer** fonctionnaient bien au niveau de l’interface et mettaient à jour les données en mémoire.
- En revanche, **aucune modification n’était sauvegardée** : au redémarrage de l’application, les fiches revenaient à leur état initial car la base de données n'était pas encore implémentée.
#### Technologies et concepts utilisés

- **Python / Tkinter / ttk**
- Gestion de vues via des classes dérivant de `ttk.Frame`
- Organisation du code en modules UI séparés :
  - `fiches_view.py` (menu pour la gestion des fiches),
  - `forms_list.py` (liste des fiches),
  - `edit_form_page.py` (édition/suppression d’une fiche),
  - `add_form_page.py` (création d’une nouvelle fiche).

**Ces limitations ont par la suite été réglées grâce à l'ajout d'une base de données locale fonctionnelle**

### 4. Séance 2 — @property

### 5. Séance 2 — Containers

### 6. Séance 2 — Exception

### 7. Séance 2 — Avancé

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

### 10. Séance 3 — Git

## Bonus


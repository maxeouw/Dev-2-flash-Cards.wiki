# Cahier des charges du projet flash-card

## 1.Contexte et définition du problème

Jean-Révise Mémorator est un passionné de savoir et un éternel curieux. Son quotidien est rythmé par la découverte et l'apprentissage de nouvelles connaissances. Cependant cette soif d'apprentissage s'accompagne d'une difficulté bien concrète: l'organisation et la mémorisation de ses nombreuses notes.

Du a la complexité et non-organisation de ses notes, Jean-Révise exprime le besoin d'un outil simple et ludique qui lui permette:

* de centraliser ses fiches de connaissances dans un espace unique et bien organisé;

* de revoir ces informations à son propre rythme, de manière agréable et motivante;

* de suivre ses progrès dans le temps, sans contraintes ni complexités techniques.

Cet outil doit rester accessible hors ligne, avec une interface intuitive et apaisante, évitant les distractions ou les fonctionnalités superflues. L’objectif est de créer un véritable “jardin de connaissances” numérique : un espace personnel où Jean peut cultiver, entretenir et faire grandir sa mémoire, tout en retrouvant le plaisir d’apprendre. 

## 2. Objectifs du projet

### 2.1 Objectif principal
Créer une application de mémorisation et de révision ludique, simple et accessible, permettant à l’utilisateur de centraliser, réviser et enrichir ses connaissances de manière agréable et motivante, tout en suivant sa progression au fil du temps.

### 2.2 Objectifs fonctionnels
L’application devra permettre à l’utilisateur :

- **Centralisation et organisation**
  - Créer, modifier et classer ses fiches de révision dans un espace unique et structuré.
  - Ajouter différents types de contenu : texte, image, son, voire citation inspirante.
  
- **Révision intelligente**
  - Revoir les fiches selon un système de révision espacée (espacement des rappels adapté au rythme de mémorisation).
  - Recevoir des suggestions automatiques de fiches à réviser “au bon moment”.
  
- **Suivi et motivation**
  - Visualiser sa progression (tableau de bord, statistiques, niveaux, etc.).
  - Recevoir des encouragements ou défis quotidiens pour maintenir la motivation.
  - Débloquer des récompenses symboliques (“trésor de savoir”, citations, anecdotes…).

### 2.3 Objectifs non fonctionnels
L’application devra également :

- **Simplicité et ergonomie**
  - Offrir une interface intuitive, claire et agréable, utilisable sans apprentissage préalable.
  - Favoriser une expérience fluide, sans surcharge visuelle ni distraction.

- **Accessibilité**
  - Être utilisable hors ligne, sans dépendance constante à une connexion Internet.
  - Être légère et compatible avec différents supports (ordinateur, tablette, smartphone).

- **Esthétique et ambiance**
  - Adopter une palette de couleurs douces et apaisantes.
  - Intégrer des micro-interactions motivantes (sons, animations, encouragements).

- **Évolutivité**
  - Permettre d’ajouter facilement de nouvelles fiches, thèmes ou fonctionnalités futures sans refonte complète.

### 2.4 Objectif global
Offrir à Jean un **“compagnon d’apprentissage” personnel et bienveillant**, qui transforme la révision en une activité plaisante, personnalisée et durable, favorisant la curiosité et la constance dans l’apprentissage.

## 3.Perimetres et limites

### 3.1 Périmètre fonctionnel (inclus dans le projet)
Le projet a pour objectif de proposer une application simple, locale et ludique centrée sur la création et la révision de fiches de connaissances.  
L’application inclura les fonctionnalités essentielles suivantes :

- **Création de fiches de révision**
  - Possibilité de créer, modifier et supprimer des fiches librement.
  - Ajout d’éléments multimédias : images, sons ou courts extraits audio.
  - Organisation des fiches dans un espace clair et structuré, favorisant la sérénité et la simplicité.

- **Révision intelligente**
  - Mise en place d’un système de révision espacée permettant de revoir les fiches “au bon moment”.
  - Rappels automatiques internes à l’application, sans dépendance à un serveur externe.

- **Interface claire et apaisante**
  - Navigation intuitive : l’utilisateur doit comprendre instantanément comment utiliser les principales fonctions.
  - Interface épurée, inspirée d’un “bureau bien rangé”.

- **Aspect ludique et motivation**
  - Intégration d’éléments de progression et de motivation douce (ex. défis, citations, encouragements, tableau de progression).
  - Maintien d’une ambiance positive et plaisante, encourageant la régularité.

### 3.2 Périmètre exclu (hors du projet)
Certaines fonctionnalités ou aspects sont volontairement exclus du périmètre de ce projet afin de préserver la simplicité, la légèreté et l’autonomie de l’application :

- **Pas de connexion Internet ni de cloud**
  - Aucune synchronisation en ligne, ni création de compte, ni stockage externe.
  - Toutes les données sont enregistrées localement sur l’ordinateur de l’utilisateur.

- **Pas de complexité technique**
  - Absence de menus avancés, de réglages multiples ou de fonctionnalités difficiles à comprendre.
  - L’application doit rester immédiatement utilisable sans tutoriel.

- **Pas de distractions**
  - Aucune publicité, notification intrusive ou fonctionnalité extérieure à l’apprentissage.

- **Pas de fonctionnalités sociales ou collaboratives**
  - Pas de messagerie, de partage de fiches, ni d’espace communautaire.
  - L’expérience reste strictement personnelle et individuelle.

### 3.3 Limites du projet
Le projet se concentre sur la création et la révision de fiches de connaissances personnelles.  
Il ne vise pas à devenir une plateforme complète d’apprentissage ou de gestion de contenu.  
Les limites principales sont les suivantes :

- L’application n’intègre pas de dictionnaire, moteur de recherche avancé ou encyclopédie interne.  
- L’utilisateur reste responsable de la création de ses propres fiches et de leur contenu.  
- Les fonctionnalités d’export, de sauvegarde externe ou de partage ne sont pas prévues dans cette version.  
- L’application sera conçue pour un usage **mono-utilisateur**, local et hors ligne.

## 4. Fonctionnalités attendues

Lister les fonctions principales (obligatoires) et secondaires (optionnelles).  
Pour chaque fonction, décrire brièvement l'utilisateur concerné et le résultat attendu.  
Si pertinent, des maquettes peuvent aider.

**Fonctionnalités principales**  

* Créer une liste de questions  
* Ajouter/supprimer des questions à une liste  
* Réviser une liste de manière interactive
* Afficher des statistiques
* Avoir un algorithme de répétition espacée pour optimiser la mémorisation 
* Possibilité d'ajouter un support multimédia pour les cartes  


**Fonctionnalités secondaires**
* Personnaliser l'apparence des cartes  
* Notifications de rappel pour réviser  
* Différentes manières de réviser (qcm,...) 
* Mode sombre  
 

## 5. Contraintes techniques et autres

### 5.1 Langage et environnement
* Développement en Python ≥ 3.10.
*Interface : Tkinter + ttk.
*Compatibilité : Windows, macOS, Linux.

### 5.2 Outils et dépendances

* Priorité à la Python Standard Library.
* Peut incorporer des dépendences externes
* Architecture recommandée : MVC simplifié (views/, models/, controllers/).

### 5.3 Performances

* Interface fluide, temps de réponse < 100 ms pour interactions courantes.
* Capable de gérer ≥ 1000 fiches sans ralentissement notable.
* Opérations CRUD instantanées (pas de blocage UI).

### 5.4 Qualité et maintenance

*Code conforme PEP8, lisible et commenté.
*Vues modulaires, découplées de la logique métier.
*Projet maintenable par un autre développeur sans briefing oral.

### Budget

* Budget minimal: aucun service payant.

### 5.7 Autres exigences

* Fonctionnement hors ligne (offline).
* Empaquetable via PyInstaller ou équivalent.
* UI sobre, cohérente et lisible (palette douce).

## 6. Données, stockage et intégration

Décrire les types de données, formats (CSV, JSON, base de données) et éventuelles intégrations externes.

## 7. Livrables et échéances

Lister les livrables attendus (code, documentation, rapport, démo) et les jalons du projet.

## 8. Critères de validation / acceptation

Préciser les critères permettant de juger le projet terminé et conforme.  
Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins.

## 9. Ressources et responsabilités

Indiquer qui fait quoi, quels outils sont utilisés et les ressources disponibles (temps, matériel, etc.).

## 10. Annexes

Ajouter ici les maquettes, diagrammes, schémas, ou tout document complémentaire utile.



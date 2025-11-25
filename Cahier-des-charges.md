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


## 3. Périmètre et limites du projet

### 3.1 Limites techniques
- **Pas de synchronisation cloud** : Toutes les données restent locales
- **Mono-utilisateur** : Un seul profil par installation
- **Pas d'export/import** : Les données ne peuvent pas être transférées entre appareils
- **Formats multimédias limités** : Support uniquement des formats standards (JPG, PNG, MP3)

### 3.2 Limites fonctionnelles
- **Pas de fonctionnalités collaboratives** : Aucun partage de listes entre utilisateurs
- **Pas de contenu préchargé** : L'utilisateur crée 100% de son contenu
- **Pas d'intégration externe** : Aucune connexion à des API tierces (dictionnaires, traducteurs, etc.)
- **Pas de gamification avancée** : Système de motivation simple, sans classements ou compétitions

### 3.3 Évolutions futures possibles (hors V1)
- Export/import de listes au format standard
- Synchronisation optionnelle via fichier local
- Templates de fiches prédéfinies
- Plugins pour formats multimédias supplémentaires

## 4. Fonctionnalités attendues

### 4.1 Fonctionnalités principales (MVP)

#### Gestion des listes et des cartes
- **Créer/modifier/supprimer des listes thématiques**  
  L'utilisateur peut organiser ses fiches par thème (ex: "Admin", "Dev2"). Chaque liste peut être renommée, dupliquée ou supprimée à tout moment.

- **Ajouter/modifier/supprimer des cartes dans une liste**  
  Chaque carte contient une question (recto) et une réponse (verso). L'utilisateur peut éditer le contenu à tout moment et supprimer les cartes obsolètes.

- **Supports multimédias pour les cartes**  
  Possibilité d'enrichir les cartes avec des images (pour les cartes visuelles) ou des fichiers audio courts (prononciation, ambiance sonore). Formats acceptés : JPG, PNG, MP3.

#### Système de révision
- **Mode révision interactive**  
  L'utilisateur lance une session de révision pour une liste donnée. Les cartes s'affichent une par une (question → réponse après validation). Interface type "flip card" avec animations douces.

- **Algorithme de répétition espacée**  
  Le système identifie automatiquement les cartes mal mémorisées et ajuste la fréquence de révision. Les cartes maîtrisées apparaissent moins souvent, les cartes difficiles reviennent plus fréquemment.

#### Suivi et motivation
- **Tableau de statistiques**  
  Visualisation de la progression : nombre de cartes révisées, taux de réussite, séries de jours consécutifs, graphiques d'évolution. Interface type "dashboard" épuré.

- **Historique de révision**  
  Journal chronologique des sessions passées avec détails : date, liste révisée, nombre de cartes, temps passé, score obtenu. Permet de retracer son parcours d'apprentissage.

### 4.2 Fonctionnalités secondaires (V2 - optionnelles)

- **Personnalisation visuelle des cartes**  
  Choix de couleurs, polices et mises en page pour différencier visuellement les listes (ex: fond bleu pour l'anglais, vert pour les sciences).

- **Notifications de rappel intégrées**  
  Rappels discrets dans l'application suggérant de réviser lorsque des cartes arrivent à échéance. Pas de notifications système intrusives.

- **Modes de révision alternatifs**  
  - **QCM** : Plusieurs choix de réponses générés automatiquement
  - **Mode écriture** : L'utilisateur tape sa réponse avant de voir la correction
  - **Mode inversé** : Affichage de la réponse, recherche de la question

- **Thème sombre**  
  Interface alternative avec palette de couleurs adaptée aux environnements faiblement éclairés, réduisant la fatigue visuelle lors de sessions nocturnes.

- **Citations et encouragements contextuels**  
  Messages motivants affichés en fin de session ou lors de jalons (ex: "10 jours consécutifs !"). Citations inspirantes sur l'apprentissage intégrées à l'interface.

 

## 5. Contraintes techniques et autres

### Budget

* Budget global: 1000€ pour le MVP, 2500€ pour le projet fini.
* Budget d'hébergement nul: projet local, stocké sur l'appareil
* Période de développement : entre 105 et 125 heures
* Cout de mises a jour réduit: projet en local, peu de maintenance requise, mises a jour sur demande du client avec prix à évaluer en fonction de la tâche demandée


## 6. Données, stockage et intégration

Projet stocké en local afin de garantir son utilisation hors-ligne, données stockées sous format JSON.

## 7. Livrables et échéances

Lister les livrables attendus (code, documentation, rapport, démo) et les jalons du projet.

## 8. Critères de validation / acceptation

MVP : 
* l'utilisateur a la possibilité de créer/supprimer/modifier des listes de questions
* Il peut également les réviser
* L'utilisateur peut également accéder à ses statistiques de révisions




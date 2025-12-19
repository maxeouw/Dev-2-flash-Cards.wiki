# Wiki personnel Sabaceag Denis
## Nom de l'étudiant 

Sabaceag Denis Paul

## 1. Séance 1 — Cahier des charges
### Quelles parties du cahier des charges avez-vous rédigées / complétées ?

1.  Participation à la partie Suivi et motivation du cahier des charges :

*  besoin d’un tableau de bord de révision permettant de visualiser la progression dans le temps (statistiques, graphes),

*  définition d’un historique des sessions (date, liste révisée, nombre de cartes, score obtenu),

*  précision que les stats doivent être fiables (ne tenir compte que des sessions complètes).

2. Contribution à la clarification des règles pour la fonctionnalité “Tableau de statistiques” :

* chaque session de révision d’un deck doit enregistrer : deck utilisé, date de la session, nombre total de cartes, nombre d’échecs, pourcentage de réussite,

les sessions interrompues ne sont pas prises en compte dans les statistiques.

#### Relecture et qualité

Le cahier des charges a été relu pour vérifier que la fonctionnalité implémentée (dashboard + graphe) respecte bien l’esprit :

* outil simple et lisible,

* stats utiles pour la motivation (visualisation d’une amélioration dans le temps).

## 2. Séance 1 — Diagramme UML

### À quelles parties du diagramme avez-vous collaboré ?

Modélisation de la partie “statistiques de révision” :

* ajout d’une entité correspondant à une session de révision, liée à un deck, 
* réflexion sur la manière de relier cette entité aux classes existantes Form, Deck et StorageManager.


## 3. Séance 2 — Base OO

Source du commit : https://github.com/maxeouw/Dev-2-flash-Cards/commit/8c917cabaa1882829de69c8584b2004c3eb1b620

### Principes orientés-objet : définir, instancier et utiliser.

1. Création et utilisation d’une nouvelle classe pour l’interface :

#### StatsPage : page de tableau de bord (hérite de ttk.Frame) qui affiche :

* un tableau des sessions de révision (date, deck, nombre total de cartes, nombre d’échecs, pourcentage de réussite),

* un Combobox permettant de sélectionner un deck,

* un bouton “Voir graphe” qui affiche, dans la même page, un graphique de l’évolution du pourcentage de réussite pour le deck choisi.​

1. Intégration dans la fenêtre principale MainWindow :

* la page est instanciée et enregistrée dans le dictionnaire self.pages["Stats"], en même temps que les autres pages de l’application,

* le bouton “Tableau de bord” du menu principal appelle controller.show_page("Stats") pour afficher cette page

<img width="520" height="54" alt="image" src="https://github.com/user-attachments/assets/7ad88271-e995-46da-af73-131cf6adbdb8" />

## 4. Séance 2 — @property

1. Utilisation de getters / setters avec @property.

1. Classe Form : 

* @property titre 
* @property reponse avec un setter, qui manipule en interne une liste reponses 

2. Ajout d’une classe Stats pour représenter une session de révision dans core/models.py

<img width="702" height="344" alt="image" src="https://github.com/user-attachments/assets/4bde898f-a2de-4fd8-b0ce-5a48a9e44f01" />

* fail_rate est une propriété calculée qui permet d’obtenir à la demande le pourcentage d’échec à partir du taux de réussite, sans dupliquer la logique.

## 5. Séance 2 — Containers

### Structures de données en Python (listes, dictionnaires…).

1. Utilisation de listes :

* liste de fiches dans FormsManager.fiches,

* liste de decks dans FormsManager.decks,

* liste d’objets Stats renvoyée par StorageManager.load_stats_for_deck.

2. Utilisation de dictionnaires pour les mappings :

* deck_name_to_id dans StatsPage pour associer le texte affiché dans le Combobox à l’ID du deck,

<img width="431" height="205" alt="image" src="https://github.com/user-attachments/assets/d4ee4a54-015a-4d0c-b491-fdf806fa4ac8" />

* decks = {d.id: d.nom for d in self.forms_manager.tous_les_decks()} pour retrouver le nom d’un deck à partir de son ID lors de l’affichage des sessions.

3. Listes pour le graphe :

* success_values = [s.success_rate for s in stats]

* cumulated = [...] pour calculer la moyenne cumulative de réussite et tracer une courbe d’amélioration

## 6. Séance 2 — Exception

1. Définition de l’exception spécifique aux stats

2. Méthode get_last_stats_for_deck(deck_id) dans StorageManager :

* récupère toutes les stats pour un deck,

* si la liste est vide, lève StatsNotFoundError,

* sinon renvoie la dernière session (la plus récente).

* Cette exception distingue clairement le cas “pas de données de stats pour ce deck” d’un simple “0 ligne retournée” et permet de le tester proprement.

<img width="834" height="298" alt="image" src="https://github.com/user-attachments/assets/5c38548a-2b9c-413e-a176-fb8d29e5c803" />

## 7. Séance 2 — Avancé
### Utilisation de fonctionnalités avancées (lambda, compréhensions…).

### Fonctions lambda :

dans MainWindow et les pages Tkinter, pour définir des callbacks :

lambda: controller.show_page("Stats") pour le bouton “Tableau de bord”,

<img width="558" height="160" alt="image" src="https://github.com/user-attachments/assets/4d57df9b-91b0-4bf4-b713-c5a004f85731" />


### Compréhensions de listes / dictionnaires :

decks = {d.id: d.nom for d in self.forms_manager.tous_les_decks()} pour construire un mapping ID → nom,

<img width="715" height="91" alt="image" src="https://github.com/user-attachments/assets/22aef750-5c37-48a2-997b-bdda8f192499" />

### Extraire les pourcentages de réussite pour le graphe : 

<img width="582" height="67" alt="image" src="https://github.com/user-attachments/assets/b18210f4-e2b7-4a08-aae5-713eedb6ea91" />

Propriété calculée (Stats.fail_rate) comme fonctionnalité Python avancée pour encapsuler un calcul.

<img width="673" height="123" alt="image" src="https://github.com/user-attachments/assets/60e00a90-74f9-4afc-9e33-690e42264381" />

## 8. Séance 3 — Spécifications et tests unitaires
### Spécifications

### 1. Enregistrement d’une session de révision terminée

> Def: Quand une session de révision d’un deck se termine (l’utilisateur a répondu à toutes les cartes), l’application enregistre une ligne dans la table stats_revision avec : l’ID du deck, la date de la session, le nombre total de cartes, le nombre de cartes échouées et le pourcentage de réussite.

#### Implémentation :

* RevisionSessionPage compte session_total_cards et session_failed_cards,

* à la dernière question, _sauvegarder_stats_session() appelle storage.add_stats_session(deck_id, total, fails),

* StorageManager.add_stats_session insère les données dans stats_revision et calcule success_rate.

### 2. Gestion de l’absence de stats pour un deck

> def:Quand on demande la dernière statistique d’un deck qui n’a jamais été révisé, la méthode get_last_stats_for_deck(deck_id) doit lever une exception "StatsNotFoundError".

#### Implémentation :

* get_last_stats_for_deck appelle load_stats_for_deck(deck_id) et lève StatsNotFoundError si la liste est vide.

## Tests unitaires

### Fichier : Tests/unittest_denis.py.

* test_add_stats_session_success_rate

* crée une session de stats avec 6 cartes dont 4 échecs,

* vérifie que success_rate est bien égal à (6−4)/6∗100(6−4)/6∗100 (avec assertAlmostEqual).

* test_get_last_stats_for_deck_exception

* appelle get_last_stats_for_deck avec un deck_id inexistant,

* vérifie que StatsNotFoundError est levée (with self.assertRaises(...))

source:https://github.com/maxeouw/Dev-2-flash-Cards/commit/24def43a44d4e8993029d6a3f261fd101a95073d

Exemple : 
<img width="933" height="186" alt="image" src="https://github.com/user-attachments/assets/38e7567a-c9f0-42e0-b4c5-da3394b4c21c" />

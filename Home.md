# Titre du projet

## 1. Introduction
FlashCard est une application d'aide à la mémorisation de fiches de révision. Elle comprends les fonctionnalités suivantes:
- Création, modification et sauvegarde de "cartes" sous format question-réponse.
- Création, modification et sauvegarde de "decks" afin de pouvoir répartir les cartes par thémes
- Révision des cartes par deck ou par toutes les cards en une fois
- Visualisation de la liste de cards et des decks
- Statistiques et historique des révision pour le suivi de la connaissance.

## 2. Équipe
* Eloin Bastien -développeur
* Gay Edward -développeur
* Gérard Liam -développeur
* Sabaceag Denis   -développeur


## 3. Cahier des charges

(Voir page cahier des charges)

## 4. Contraintes techniques

(Voir cahier des charges)

## 5. Schéma/Architecture

Arborescence du projet:

```bash
jean_memorator/
│
├── main.py                          # Point d'entrée de l'application
│
├── core/                            # Logique métier
│   ├── __pycache__/
│   ├── audio_manager.py             # Gestion audio/accessibilité
│   ├── formManager.py               # Gestion des fiches et decks
│   ├── models.py                    # Classes Fiche, Deck, Utilisateur, etc.
│   └── storage.py                   # Sauvegarde/chargement (JSON, SQLite)
│
├── ui/                              # Interface graphique (Tkinter)
│   ├── __pycache__/
│   ├── main_window.py               # Fenêtre principale (menu, navigation)
│   ├── fiches_view.py               # Vue de gestion des fiches
│   ├── add_form_page.py             # Ajout de nouvelle fiche
│   ├── edit_format_page.py          # Édition d'une fiche
│   ├── forms_list.py                # Liste des fiches
│   ├── paquets_list.py              # Liste des decks
│   ├── add_paquet_page.py           # Ajout nouveau deck
│   ├── edit_decks_page.py           # Édition d'un deck
│   ├── revision_view.py             # Vue de sélection révision
│   ├── revision_session_page.py     # Session de révision active
│   ├── end_session_page.py          # Résultats fin de session
│   └── stats_page.py                # Tableau de bord / statistiques
│
├── Tests/                           # Tests unitaires
│   ├── __pycache__/
│   ├── unittest_bastien.py
│   ├── unittest_denis.py
│   ├── unittest_edward.py
│   └── unittest_liam.py
│
├── .gitignore                       # Fichiers à ignorer dans Git
├── README.md                        # Documentation du projet
├── storage.db                       # Base de données SQLite

```

## 6. Données (structure, exemples)

Les cards et decks sont stockées sous forme de liste dans une base de donnée locale.

## 7. Planning
- Semaine 1 : Cahier des charges, UML et MVP
- Semaine 2 : Avancements techniques
- Semaine 3 : GUI, fichiers, testing, git, orga
- Semaine 4 : Projet global

## 8. Répartition des tâches

Nous avons fait usage de [github Projects](https://github.com/users/maxeouw/projects/2) pour la repartition des taches

## 9. Ressources utilisées / Documentation
Référencer les liens, docs, tutos utiles.

## 10. Annexes

### Diagramme UML

<img width="772,5" height="771" alt="image" src="https://github.com/user-attachments/assets/14cd5533-f667-493a-bf53-1f589c25a59d" />
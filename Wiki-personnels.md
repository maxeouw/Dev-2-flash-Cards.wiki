# Edward

## Réalisation du layout de base de l'application (Conception/analyse)

```bash
jean_memorator/
│
├── main.py                  # Point d’entrée de l’application
│
├── core/                    # Logique métier
│   ├── models.py            # Classes Fiche, Tag, Utilisateur, etc.
│   ├── spaced_repetition.py # Système de révision espacée
│   └── storage.py           # Sauvegarde/chargement local (JSON, SQLite)
│
├── ui/                      # Interface graphique
│   ├── main_window.py       # Fenêtre principale (menu, navigation)
│   ├── fiches_view.py       # Vue de gestion des fiches
│   ├── revision_view.py     # Vue de révision
│   └── dashboard_view.py    # Tableau de bord / statistiques
│
├── assets/                  # Images, sons, icônes, etc.
│
└── data/                    # Données locales (fichiers JSON / DB)
    └── fiches.json

```

## GUI de base (MVP)

<img width="597" height="383" alt="image" src="https://github.com/user-attachments/assets/2e20276c-5e19-4405-adac-0217c8748375" />
 
## Ajout de fiches et stockage par session (MVP)

<img width="579" height="329" alt="image" src="https://github.com/user-attachments/assets/c0981c10-9caf-4bc4-bec6-5682d0b3c4b7" />

Et affichage en console de l'ajout:

<img width="323" height="92" alt="image" src="https://github.com/user-attachments/assets/4ef95066-b060-4159-9d2d-60c240a142fd" />

## Révision de base en console (MVP)

Bouton de lancement de la révision (gui):

<img width="268" height="195" alt="image" src="https://github.com/user-attachments/assets/da13174a-e095-4bb2-af11-c67c8ae2766b" />

Révision en console:

<img width="314" height="413" alt="image" src="https://github.com/user-attachments/assets/d536c206-701d-46a0-b8b1-ee64cf011a92" />

# Denis

## Implementation du systéme de révision espacée

Création de la classe spacedRepetitionEngine:

Contenu de la classe:

1. Identification de la fiche à réviser

2. Présentation de la fiche à l’utilisateur

3. Évaluation de la réponse de l’utilisateur (bonne / difficile / oubliée)

4. Mise à jour la fiche selon l’algorithme SRS utilisé

5. Planification de la prochaine révision

Utilisation de l'algorithme SM-2 (Anki, SuperMemo)

## A venir: amélioration de l'interface ergonomique

# Liam

## Implémentation du système de création de fiches de base

<img width="1323" height="180" alt="image" src="https://github.com/user-attachments/assets/492caff9-e839-4687-b1a7-667dcca9c924" />

Ce système basique qui a été amélioré depuis permettait de créer/modifier/supprimer une fiche. Ce nouveau système permettait également que l'onglet de modification des fiches s'affiche sur l'onglet déja ouvert et n'en crée pas un nouveau.

J'ai également travaillé à améliorer le cahier des charges suites aux remarques et recommandations du professeur.

<img width="956" height="763" alt="image" src="https://github.com/user-attachments/assets/78b41032-4cd9-42b8-b918-58b532f5b321" />

<img width="804" height="536" alt="image" src="https://github.com/user-attachments/assets/da3fa48c-2f6c-43a0-97ab-c9df37629d68" />


# Bastien

## Implémentation de base du système de stockage 
Création de la base de donnée avec la table "fiche"  et avec les colonnes utilisée en python 

## Création de la base de donnée interactive
J'ai améliorer la base de donnée pour qu'elle soit entièrement fonctionnelle et qu'elle interagisse avec les fiches qu'on crée dans le programme. Maintenant les fiches ne sont plus stockées en mémoire temporaire. Mais elles sont stockées dans une base de donnée locale. Après j'ai également crée la table deck et mis en place le système pour enregistrer les decks dans la base de donnée. Également possible de lier une fiche à un deck qui sera enregistré dans la DB.

## Exception pour pouvoir supprimer la DB
Petite exception simplement pour supprimer les tables de la db car j'ai du ajouter des colonnes dans certaines table
<img width="409" height="646" alt="image" src="https://github.com/user-attachments/assets/69684e8c-549f-4da2-8e14-f592a900d4b5" />
 

## Lier fiche à un/plusieurs Decks
Maintenant il est possible de lier une fiche à un ou plusieurs Decks. De façon à plus tard ajouter la fonctionnalité pour étudier seulement 1 deck à la place de d'office étudier toutes les fiches.

<img width="782" height="397" alt="image" src="https://github.com/user-attachments/assets/d87bd1f7-6a03-4bd5-8954-48e35408b421" />

## Fonctionnalité "étudier seulement ce deck là" 
Grâce à cet ajout il est possible d'étudier seulement 1 deck de façon à faire seulement les fiches du deck géographie par exemple. Tous les affichages sont également interactif.

<img width="606" height="309" alt="image" src="https://github.com/user-attachments/assets/da3497f5-9cf8-4661-987d-e2d9f6fd610b" />


## Système de vrai ou faux
Ajout qui permet de savoir si notre réponse est vraie ou fausse. N'est pas sensible aux espaces ou à la cassé

<img width="323" height="416" alt="image" src="https://github.com/user-attachments/assets/df70a8a3-705a-46c5-991e-8ee30b4f0978" />
<img width="315" height="402" alt="image" src="https://github.com/user-attachments/assets/0dd36a17-eb16-4720-8c5b-d7f6eb921134" />


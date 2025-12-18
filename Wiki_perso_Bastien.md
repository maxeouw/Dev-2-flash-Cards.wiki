# Wiki personnel - Eloin Bastien

## Nom de l'étudiant
Eloin Bastien

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
Le code respecte les principes OO (constructeurs, méthodes).
*   **Agrégation** : `StorageManager` gère des listes de `Form` sans posséder leur cycle de vie.
*   **Encapsulation** : Usage d'attributs privés `_rate` et `_actif` dans `AudioManager`.
[Lien vers le fichier audio_manager.py](lien_github)

### 4. Séance 2 — @property
Utilisation de getters/setters pour valider les données.
*   `rate` : Vérifie que la vitesse est entre 50 et 300.
*   `actif` : Vérifie que l'état est un booléen.
[Lien vers le commit](lien_github)

### 5. Séance 2 — Containers
*   **Listes** : Utilisées pour stocker les résultats de la BDD (`fetchall()`) et les widgets.
*   **Tuples** : Utilisés pour les paramètres SQL immuables.
[Lien vers le code](lien_github)

### 6. Séance 2 — Exception
Création d'exceptions personnalisées `DatabaseError` et `AudioError`.
Elles sont levées (`raise`) dans le backend en cas d'erreur technique et attrapées (`try/except`) dans l'interface.
[Lien vers le commit](lien_github)

### 7. Séance 2 — Avancé
1.  **Lambda** : Utilisées pour les bindings d'événements dynamiques dans `setup_full_accessibility`. [Lien](lien_github)
2.  **List Comprehension** : Utilisée pour extraire efficacement les IDs des fiches (`[f[0] for f in rows]`). [Lien](lien_github)
3.  **Threading & Lock** : Gestion de la synthèse vocale asynchrone pour ne pas bloquer l'UI. [Lien](lien_github)

## Valider le code produit

### 8. Séance 3 — Spécifications et tests
*   **Spécifications** : Rédigées en format PRE/POST/EXCEPTIONS pour les setters de `AudioManager`.
*   **Tests Unitaires** : 10 tests exécutés avec succès (`unittest`) couvrant les cas nominaux et les erreurs.
[Lien vers test_audio_manager.py](lien_github)


## Bonus
Implémentation d'une base de données **SQLite** relationnelle au lieu de fichiers plats.


### 4. Accessibilité et Déontologie

Amélioration de **l'accessibilité** de l'application :
- Intégration de `AudioManager` pour mode audio
- Lecture des questions et réponses
- Interface adaptée pour utilisateurs en situation de handicap (naviguer dans les menus via les touches directionnelles)

[lien commit (simplement dans le menus principal)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/b4b0fa27a1bbd69f045408b3298ae27bf692382a...87a09ea54af8787c35d54011639cf88cf64fdaff)

[lien commit (ajouté l'accessibilité en mode révision)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/87a09ea54af8787c35d54011639cf88cf64fdaff...18bb4f34d683f219f49621f6dfba3929ea34e60b)
19f49621f6dfba3929ea34e60b)

# Wiki personnel - Eloin Bastien

## Nom de l'étudiant
Eloin Bastien

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 1. Implémentation de la Base de Données

J'ai implémenté la **persistance des données** avec SQLite dans `storage.py` :
- Création des tables (fiches, decks)
- Sauvegarde et chargement des données
- Gestion des relations entre fiches et decks

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/cfbacd8c619fedad7995fdcb37275013915fa26c...8ae9a55558ab1ffaf9b014f7e20c98064cc95c7e)

### 2. Relation entre Fiches et Decks

J'ai développé la **liaison des fiches aux decks** :
- Méthode `ajouter_fiche_a_deck()` dans `FormManager`
- Permet d'organiser les fiches par thème/catégorie

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/e0d4156596183ec0ef131a7a1645beb86f7be92b...ea169e10051020548a6e0480db629f06da4a155e)

### 3. Encapsulation avec @property

Implémentation des **getters/setters** dans `AudioManager` :
- Attributs privés `_actif` et `_rate`
- Validation des données (booléen, plage 50-300)

[lien commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/18bb4f34d683f219f49621f6dfba3929ea34e60b...d87b68c210e806bdfaf365579821ad3065703a3c)

### 4. Accessibilité et Déontologie

Amélioration de **l'accessibilité** de l'application :
- Intégration de `AudioManager` pour mode audio
- Lecture des questions et réponses
- Interface adaptée pour utilisateurs en situation de handicap (naviguer dans les menus via les touches directionnelles)

[lien commit (simplement dans le menus principal)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/b4b0fa27a1bbd69f045408b3298ae27bf692382a...87a09ea54af8787c35d54011639cf88cf64fdaff)

[lien commit (ajouté l'accessibilité en mode révision)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/87a09ea54af8787c35d54011639cf88cf64fdaff...18bb4f34d683f219f49621f6dfba3929ea34e60b)

# Wiki personnel - Eloin Bastien

## Nom de l'étudiant
Eloin Bastien

---
### 1. Séance 1 — Cahier des charges
#### Participation à la définition des besoins d'accessibilité
- Identification du besoin de rendre l'application utilisable sans souris (navigation complète au clavier)
- Définition du besoin de retour vocal (Text-to-Speech) pour les utilisateurs malvoyants ou pour l'apprentissage auditif
- Précision sur les modes d'interaction : l'application doit lire automatiquement les questions/réponses lors de la navigation
#### Persistance des données
- Proposition de remplacer le stockage volatile (RAM) par une base de données persistante (SQLite)
- Nécessité de conserver les données (Decks, Fiches, Stats) même après la fermeture de l'application

### 2. Séance 1 — UML
Modélisation de la transition vers SQLite pour la persistance des données. Architecture de la relation entre Fiches et Decks via une table de liaison (lier_fiche_deck). Construction de la classe StorageManager pour centraliser la gestion du stockage et la séparer de la logique métier.

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
Le code respecte les principes de la programmation orientée objet : chaque classe possède un constructeur et des méthodes claires.
*   **Agrégation** : La classe `StorageManager` gère les fiches et les decks sous forme de listes, sans contrôler leur cycle de vie, ce qui correspond à une relation d’agrégation.
<img width="583" height="174" alt="image" src="https://github.com/user-attachments/assets/89911699-eddf-4904-bd39-629ea020554f" />

*   **Encapsulation** : Dans `AudioManager`, les attributs `_rate` et `_actif` sont privés et accessibles uniquement via des propriétés, ce qui protège l’état interne de la classe.
<img width="642" height="453" alt="image" src="https://github.com/user-attachments/assets/210bb47e-6180-4ffa-89d2-06208107234e" />

[Lien vers le commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/18bb4f34d683f219f49621f6dfba3929ea34e60b...d87b68c210e806bdfaf365579821ad3065703a3c)

### 4. Séance 2 — @property
Les décorateurs `@property` sont utilisés pour valider les valeurs avant de les affecter aux attributs privés.
*   `rate` : Vérifie que la vitesse est entre 50 et 300.
*   `actif` : Vérifie que l'état est un booléen.

[Lien vers le commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/18bb4f34d683f219f49621f6dfba3929ea34e60b...d87b68c210e806bdfaf365579821ad3065703a3c?diff=unified&w#diff-7b72ca3311e33c26ac4270f0b537d936191b3c270f9a2d2103a69e8bd9371902)

<img width="642" height="453" alt="image" src="https://github.com/user-attachments/assets/bd9ac8b0-1fca-4ffa-aeb3-3c800ada861d" />


### 5. Séance 2 — Containers
**Listes** : Utilisées pour stocker et manipuler les résultats de la base de donnée (`fetchall()`) ainsi que les widgets (boutons, éléments UI).
[Lien vers le code](https://github.com/maxeouw/Dev-2-flash-Cards/compare/a2ea1f320a04e9133ea71710a19a2dc3b430a8f1...e4fa747cfb248fada6b290ca35d77353c11b91e1#diff-8d4f664048c17521f71fb48286799c359d10955be7d8b9b8f449f159029de882R149)

<img width="429" height="142" alt="image" src="https://github.com/user-attachments/assets/0fc941f5-4596-4c7b-8a6c-01be2037eda2" />


### 6. Séance 2 — Exception

La gestion des exceptions est cruciale pour assurer la stabilité de l'application. Nous avons appliqué ici le principe de programmation par contrat.

Dans la méthode `_speak_one_shot` présente dans `audio_manager.py`, nous avons défini un contrat pour l'exécution de la parole :

* **PRE** : Le texte doit être une chaîne valide et le moteur audio doit être disponible (verrouillé par un `threading.Lock`).
* **POST** : Le message est prononcé par le moteur TTS à la vitesse définie.
* **RAISE** : Si le moteur audio rencontre une défaillance interne (ex: `RuntimeError`), une exception personnalisée `AudioSynthesisError` est levée.

<img width="420" height="63" alt="image" src="https://github.com/user-attachments/assets/e1a72c25-8ae8-44a6-b987-f1faf3b7c2c4" />

Concrètement, nous utilisons un bloc `try/except` pour encapsuler l'appel à la librairie `pyttsx3`. Si une erreur technique survient, elle est capturée et "transformée" en `AudioSynthesisError`. Cela permet aux couches supérieures de l'application de savoir qu'il y a eu un problème audio sans avoir à gérer les erreurs obscures de la librairie.


<img width="420" height="63" alt="image" src="https://github.com/user-attachments/assets/8828f527-dd02-46b4-affa-93e5b62c40fe" />

[Lien vers le commit](https://github.com/maxeouw/Dev-2-flash-Cards/compare/6816a40f8de6293a1e8da660f88c6403375c4f34...f28e6f451dec44edf966fe1ae583a36fd8e9b52e)


### 7. Séance 2 — Avancé
1.  **Lambda** : Utilisées pour les bindings d'événements dynamiques dans `setup_full_accessibility`. [Lien](https://github.com/maxeouw/Dev-2-flash-Cards/compare/87a09ea54af8787c35d54011639cf88cf64fdaff...18bb4f34d683f219f49621f6dfba3929ea34e60b)
<img width="783" height="310" alt="image" src="https://github.com/user-attachments/assets/262e9a48-00cb-4629-bc05-1148416746fa" />

2.  **List Comprehension (Map)** : Utilisée pour extraire efficacement les IDs des fiches (`[f[0] for f in rows]`). [Lien](https://github.com/maxeouw/Dev-2-flash-Cards/commit/e4fa747cfb248fada6b290ca35d77353c11b91e1)
<img width="904" height="215" alt="image" src="https://github.com/user-attachments/assets/0b7e6391-f78b-4d4f-b163-db2ac35798ab" />

3.  **Threading & Lock** : Gestion de la synthèse vocale asynchrone pour ne pas bloquer l'UI. [Lien](https://github.com/maxeouw/Dev-2-flash-Cards/compare/b4b0fa27a1bbd69f045408b3298ae27bf692382a...87a09ea54af8787c35d54011639cf88cf64fdaff)
<img width="753" height="162" alt="image" src="https://github.com/user-attachments/assets/d71032b9-a0f9-4f4f-8d52-3795d7692ad3" />

## Valider le code produit

### 8. Séance 3 — Spécifications et tests
*   **Spécifications** : Rédigées en format PRE/POST pour les setters de `AudioManager`.
*   **Tests Unitaires** : 10 tests exécutés avec succès (`unittest`) couvrant les cas nominaux et les erreurs.
[Lien vers fichier de test](https://github.com/maxeouw/Dev-2-flash-Cards/compare/97911deba393a0adddb061ed8a6d83a7c553134f...ab03b4f5f0f93984e7b6d3dd422809f708672c42)
<img width="1004" height="97" alt="image" src="https://github.com/user-attachments/assets/e871b115-4d3e-4e03-a995-dfdd61da3c8b" />

### 9. Séance 3 — Participation

J'ai pris en charge l'**accessibilité complète** de l'application à travers trois contributions principales :

**AudioManager (Threading & Synchronisation)**
J'ai conçu le module `AudioManager` qui gère la synthèse vocale sans bloquer l'interface. Implementation d'une architecture multi-threaded avec synchronisation (`threading.Lock`) et gestion d'une file d'attente d'ID de messages pour éviter que les messages audio ne se chevauchent. Encapsulation stricte des propriétés (`rate`, `actif`) avec validation.

**Navigation Clavier**
Implémentation d'une navigation complète au clavier pour tous les formulaires et listes :
- Bindings clavier standardisés via `setup_full_accessibility()`
- Navigation dans les Treeview et boutons avec les flèches
- Annonce vocale au focus de chaque élément (accessibilité pour malvoyants)

**Migration RAM vers SQLite**
Passage d'un stockage en RAM à une **base de données SQLite locale** avec schéma relationnel. Implémentation de la classe `StorageManager` pour la persistance des données (fiches, decks, relations).


### 10. Séance 3 — Git

#### Formats de noms de commit:

Mes commits sont à chaque fois écrit de façon à comprendre ce qui a été modifié en quelques mots

#### Nombre de commits:

17 commits au total, chacun correspondant à une fonctionnalité ou correction spécifique

#### Utilisation des branches

Nous avons décidé de travaillé sur la branche main. Étant une petite équipe et que nous communiquons beaucoup, cette approche a bien fonctionné. Les règles simples que nous avons respectées :
- Pull régulièrement
- Communiquer ce qu'on a fait pour éviter les conflits
- Tester si tout est fonctionnel avant de push


## Bonus

### Github Project

Nous avons utilisé github project pour répartir les taches en User Stories.

[Lien du github project](https://github.com/users/maxeouw/projects/2)

### Model View Controller (MVC)

Notre application intégre bien les pratiques du MVC, notre logique métiers est placée dans un dossier core et séparée de l'interface utilisateur placée dans un dossier ui.
### Amélioration de **l'accessibilité** de l'application :
- Intégration de `AudioManager` pour mode audio
- Lecture des questions et réponses
- Interface adaptée pour utilisateurs en situation de handicap (naviguer dans les menus via les touches directionnelles)
- Lors d'un appui sur la touche "F" au lancement du jeu vous passez en mode "accessibilité activer" sans avoir besoin de toucher la souris

[lien commit (ajouté l'accessibilité en mode révision)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/87a09ea54af8787c35d54011639cf88cf64fdaff...18bb4f34d683f219f49621f6dfba3929ea34e60b)

[lien commit (ajouté l'accessibilité dans les nouveaux menus)](https://github.com/maxeouw/Dev-2-flash-Cards/compare/2d841490ca1dcfbf09ee678e0fe1ea8616940ec2...966e3ce024d7f47ffbbe3d5d12089a55d93336ce)


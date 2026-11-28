# Jeux Bibliques

Application de jeux bibliques pour toute l'église : jouer, apprendre et méditer la Parole de Dieu.

## Les jeux

- **Quiz biblique** : questions par thème (50 par thème), en trois niveaux (facile, moyen, difficile). Chaque réponse montre le verset, un enseignement et une question « Pour ma vie ».
- **Versets à compléter** : retrouver le mot manquant d'un verset clé, avec une méditation.
- **Qui suis-je ?** : deviner un personnage biblique avec le moins d'indices possible.

Les meilleurs scores sont gardés sur l'appareil.

## Utilisation

Ouvrir `index.html` dans un navigateur. Il n'y a rien à installer.

## Ajouter du contenu

Chaque thème du quiz a son propre fichier dans le dossier `questions/` (par exemple `questions/foi-et-salut.js`). La bonne réponse est toujours la première de la liste : l'application mélange les réponses à l'affichage. Les versets à compléter et les personnages sont dans `index.html`, dans les listes `VERSETS` et `PERSONNAGES`. Pour ajouter une question, il suffit de copier un bloc existant et de le modifier.

Les citations bibliques viennent de la version Louis Segond 1910.

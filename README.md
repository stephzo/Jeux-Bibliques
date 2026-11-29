# Jeux Bibliques

Application de jeux bibliques pour toute l'église : jouer, apprendre et méditer la Parole de Dieu.

## Méditation du jour

Chaque jour, un passage biblique avec cinq étapes : lire, comprendre, réfléchir (trois questions), prier et agir. Un carnet personnel permet d'écrire ce que Dieu a montré ; les notes restent sur le téléphone. 30 méditations qui recommencent chaque mois (`questions/meditations.js`).

## Les jeux

- **Quiz biblique** : plus de 400 questions réparties en thèmes, chacun en trois niveaux (facile, moyen, difficile). Chaque réponse montre le verset, un enseignement et une question « Pour ma vie ».
  - La foi et le salut (100 questions)
  - La prière (100 questions)
  - Vie et miracles de Jésus (100 questions)
  - Héros de l'Ancien Testament (100 questions)
  - Culture biblique générale (15 questions)
- **Versets à compléter** : plus de 100 versets clés, de la Genèse à l'Apocalypse, chacun avec une méditation.
- **Qui suis-je ?** : 100 personnages bibliques à deviner avec le moins d'indices possible.
- **Mots croisés** : une nouvelle grille à chaque partie, tirée d'une banque de mots bibliques avec leurs définitions (`questions/mots-croises.js`).
- **Anagrammes** : remettre les lettres dans l'ordre pour retrouver un mot de la Bible, à partir de la même banque de mots.

Chaque partie tire 10 éléments au hasard. Les meilleurs scores sont gardés sur l'appareil.

## Utilisation

Ouvrir `index.html` dans un navigateur. Il n'y a rien à installer.

## Ajouter du contenu

Tout le contenu se trouve dans le dossier `questions/` :

| Fichier | Contenu |
|---|---|
| `foi-et-salut.js`, `priere.js`, `jesus.js`, `heros-at.js` | Un thème du quiz par fichier |
| `versets.js` | Les versets à compléter |
| `personnages.js` | Les personnages de « Qui suis-je ? » |
| `meditations.js` | Les méditations du jour |

Dans les fichiers du quiz, la bonne réponse est toujours la première de la liste : l'application mélange les réponses à l'affichage. Pour ajouter un thème, copier un fichier existant, changer son `id` et son `titre`, puis l'ajouter dans `index.html` avec une ligne `<script src="questions/....js"></script>`.

Les citations bibliques viennent de la version Louis Segond 1910.

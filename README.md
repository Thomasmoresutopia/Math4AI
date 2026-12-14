# Math4AI

Un jeu éducatif en pixel art pour apprendre, **en partant de zéro**, les mathématiques qui permettent de comprendre l'intelligence artificielle.

On avance de niveau en niveau sur une carte de monde, on manipule des graphiques pour accomplir des quêtes, on gagne de l'XP et des étoiles, puis on bat un boss en répondant à un quiz.

## Lancer l'application

L'application tient dans un seul fichier, sans installation ni étape de compilation.

1. Télécharge ou clone le dépôt.
2. Ouvre `index.html` dans un navigateur récent.

Une connexion Internet n'est utile que pour charger les polices (Google Fonts). Sans elle, des polices de secours sont utilisées.

Pour la publier sur GitHub Pages : *Settings → Pages → Deploy from a branch → `main` / racine*.

## Le parcours : 20 niveaux

**Monde 1, Fondations (de zéro au niveau lycée)**
Nombres et fractions · Lettres et équations · Repère et distances · Fonctions et droites · Puissances et sommes Σ · Cosinus et sinus · Exponentielle et logarithme · Hasard et fréquences · Moyenne et écart-type

**Monde 2, Parcours IA**
Vecteurs · Matrices · Dérivées · Descente de gradient · Probabilités · Fonctions d'activation · Le neurone · Softmax · Réseau et rétropropagation · Attention · Comment fonctionne une IA (boss final)

Chaque niveau contient :

- un encadré **« En clair »** : l'idée expliquée sans jargon, avec une image de la vie courante ;
- les **prérequis**, avec un rappel express de chacun ;
- une **leçon** avec les formules et un encadré « Dans l'IA » ;
- un **graphique interactif** à manipuler (curseurs, points à faire glisser, entraînement en direct) ;
- des **quêtes** à accomplir dans le graphique ;
- un **quiz** sous forme de boss, avec des explications à chaque réponse.

S'y ajoutent un **lexique** de notions et de symboles, huit **succès** et une barre d'XP avec onze titres de niveau.

## Ce que l'on y manipule

Produit scalaire et similarité cosinus, transformations par matrices, tangente et dérivée, descente de gradient sur un paysage de perte, théorème de Bayes, loi normale, fonctions d'activation, entraînement d'un neurone, softmax et température, petit réseau de neurones qui apprend XOR, cercle et spirale, mécanisme d'attention, et un mini modèle de langage qui écrit mot par mot.

## Compatibilité

Prévu pour fonctionner sur ordinateur, tablette et téléphone, à la souris, au doigt et au clavier, de 320 px à 2560 px de large.

- **Navigateurs visés :** versions de Chrome, Edge, Firefox, Safari (macOS et iOS), Samsung Internet et Opera sorties depuis environ 2021.
- **Sur un navigateur plus ancien :** les styles récents (`clamp()`, `min()`, `max()`, `aspect-ratio`, `inset`) ont des valeurs de repli, `ResizeObserver` est remplacé par un écouteur de redimensionnement, et un message invite à mettre à jour le navigateur si l'application ne peut pas démarrer. Sans JavaScript, un message l'indique.
- **Appareils :** zones sûres des écrans à encoche, cibles tactiles de 44 px minimum, pas de zoom accidentel au double tap, déblocage du son sur iOS.
- **Accessibilité :** navigation au clavier, focus visible, animations désactivées si le système le demande.
- **Si le navigateur bloque le stockage ou le son :** le jeu reste jouable, sans sauvegarde ni effets sonores.

Testé avec Chromium, en émulation d'iPhone SE et 13, Pixel 5, Galaxy S9+ et iPad, et sur des largeurs de 320 à 2560 px (aucune erreur, aucun débordement horizontal). Les tests sur de vrais Firefox et Safari restent à faire : les retours sont bienvenus.

## Détails techniques

- Un seul fichier HTML : HTML, CSS et JavaScript, sans framework ni dépendance.
- Graphiques dessinés avec `<canvas>`, pixel art en SVG généré par le code, sons synthétisés avec Web Audio.
- La progression est enregistrée dans le `localStorage` du navigateur. Elle ne se synchronise pas entre appareils.
- Les animations sont désactivées si le système demande de réduire les animations.
- Interface en français.

## Contribuer

Les contributions sont bienvenues : corrections, nouveaux niveaux, nouvelles questions de quiz, traductions.

Les niveaux sont des objets JavaScript dans `index.html` (titre, leçon, quêtes, questions). Chaque graphique est une fonction `W.nom` qui reçoit un élément du DOM. Ouvre une *issue* pour discuter d'une idée, ou une *pull request* directement.

## Licence

[MIT](LICENSE)

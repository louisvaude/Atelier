# Atelier — dessin sur tablette

Application web (PWA) de dessin, sans installation ni dépendance : `index.html` contient tout le code.

## Fonctions
- **Calques** : ajouter, dupliquer, monter/descendre, fusionner vers le bas, vider, supprimer, masquer, verrouiller, opacité, mode de fusion, renommer (double-tape sur le nom).
- **Outils** : pinceau, crayon (grain), aérographe, fondu (estompe), gomme, remplissage (tient compte des contours de tous les calques), pipette, main. Pression du stylet gérée.
- **Textures** : outil Texture (touche T) qui peint avec un motif teinté de la couleur choisie ; 12 textures intégrées (papier, toile, hachures, hachures croisées, trame de points, pointillé, craie, briques, bois, vagues, damier, écailles). Le motif grandit avec la taille de l'outil ; « Échelle » l'ajuste en plus. Le remplissage peut aussi remplir avec une texture (« Remplir avec une texture ») : il a sa propre texture et son curseur « Taille de la texture » (25–400 %). Textures générées par l'app : rien à télécharger, fonctionne hors connexion.
- **Tracés (vectoriel)** : outil Tracé (touche L) : le trait à main levée devient une courbe lissée (réglage « Lissage »), les angles vifs sont gardés ; une pause en fin de trait, stylet immobile, le transforme en ligne droite, ou en forme propre si le trait est fermé (cercle, ellipse, carré, rectangle, triangle, polygone). Menu « Forme » : ligne, cercle, ellipse, carré, rectangle, triangle, losange, hexagone, étoile, tracés en glissant d'un coin à l'autre. Épaisseur, couleur, pression. Les tracés vont sur un calque de tracés (créé automatiquement). Outil Sélection (touche V) : toucher n'importe quel tracé du dessin (tous les calques de tracés visibles) pour le choisir ; glisser le tracé pour le déplacer, un point pour changer la trajectoire, une poignée pour changer l'arrondi ; bouton « Ajouter des points » : appuyer sur un tracé y crée un point qu'on tire aussitôt ; double-tape sur le tracé = ajouter un point, sur un point = le supprimer ; changer l'épaisseur, la pression, la couleur ; supprimer (Suppr). La gomme efface les tracés touchés en entier. Pinceaux et remplissage restent sur les calques normaux.
- **Modèle** : import d'une image (bouton image en haut, menu, coller ou glisser-déposer) → calque « Modèle » verrouillé à 60 %, avec un calque de dessin au-dessus. « Nouveau dessin → Depuis une image » crée la feuille à la taille du modèle.
- **Onglets** : plusieurs dessins ouverts en même temps (barre du haut). `+` = nouveau dessin, tape = changer, double-tape sur l'onglet actif = renommer, `×` = fermer (supprime le dessin de la tablette). Ouvrir un projet `.atelier` l'ouvre dans un nouvel onglet. Les 3 onglets les plus récents restent en mémoire ; les autres sont relus depuis la tablette (leur historique d'annulation est alors perdu).
- **Feuille** : par défaut à la taille de l'écran et affichée à 100 % (1 pixel du dessin = 1 pixel de l'écran). Tape sur le pourcentage = bascule 100 % / ajusté. Menu → « Taille de la feuille… » pour agrandir ou réduire (raccourcis +25 %, +50 %, ×2, largeur/hauteur ×2, taille de l'écran ; choix du côté où la feuille s'étend). Annulable.
- **Tous supports** : téléphone (portrait et paysage), tablette, ordinateur. Sur écran étroit, les onglets passent sur leur propre ligne.
- **Grille** : bouton grille en haut (ou touche `#`) → taille de case, lignes repères toutes les N cases, opacité, couleur. Simple guide à l'écran, jamais exportée.
- **Gestes** : stylet détecté → les doigts déplacent / zooment ; tape à 2 doigts = annuler, 3 doigts = rétablir.
- **Sauvegarde** : automatique dans la tablette (IndexedDB) ; projet `.atelier` (calques conservés) ; export PNG.
- Clavier : B P A T L V S E G I H, `[` `]` taille, Ctrl+Z / Ctrl+Y, Ctrl+S, 0 = ajuster.

## Test local
`pwsh -File tools\serve.ps1` puis http://localhost:8765/

## Mise en ligne
Copier `index.html`, `manifest.webmanifest`, `sw.js` et `icons\` sur n'importe quel hébergement HTTPS statique. Sur la tablette : ouvrir l'URL puis « Ajouter à l'écran d'accueil » → l'app s'ouvre en plein écran et marche hors connexion.
À chaque mise à jour, incrémenter `VERSION` dans `sw.js`.

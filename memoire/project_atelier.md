---
name: project_atelier
description: "Atelier : app web (PWA) de dessin pour la copine de l'utilisateur — tablette, téléphone, PC ; dépôt louisvaude/Atelier publié sur GitHub Pages"
metadata:
  node_type: memory
  type: project
  originSessionId: 1e817454-9e08-4280-b499-b6d73c6be0cd
  modified: 2026-11-30T09:52:13.069Z
---

App de dessin web, créée le 2026-11-30 pour la copine de l'utilisateur (petite partie des fonctions d'InDesign, pas une solution complète). En test chez eux ; l'utilisateur doit faire des retours.

- **Code** : `C:\Users\s9qer6\_Claude\atelier` — tout dans `index.html` (+ `manifest.webmanifest`, `sw.js`, `icons\`, `tools\serve.ps1` serveur local port 8765, config `atelier` dans `_Claude\.claude\launch.json`).
- **En ligne** : https://louisvaude.github.io/Atelier/ (dépôt public `louisvaude/Atelier`, branche `main`, Pages « deploy from branch » / root).
- **Push** : token = ligne `atelier :` de `_Claude\token_git.txt`, passé en `http.extraheader` le temps du push (jamais stocké). Le token a Contents + Pages, **pas Administration** → les réglages du dépôt (activer Pages…) sont faits par l'utilisateur.
- **À chaque mise à jour** : incrémenter `VERSION` dans `sw.js` (v6 au 2026-11-30), sinon l'app installée garde l'ancienne version.
- **Fonctions** : calques (opacité, fusion, verrou, dupliquer, fusionner), pinceau / crayon / aérographe / fondu / gomme / remplissage / pipette, pression stylet, gestes (pan/zoom à 2 doigts, tape 2 doigts = annuler), import de modèle (calque verrouillé 60 %), grille, onglets (3 en mémoire max), feuille = taille de l'écran à 100 % par défaut, « Taille de la feuille » (agrandir avec ancre, annulable), responsive téléphone, sauvegarde auto IndexedDB, projet `.atelier`, export PNG.
- **Choix validés** : manifeste en `standalone` (le `fullscreen` laissait une bande noire sur téléphone) ; le calque Fond reste **non verrouillé** (l'utilisateur a refusé le verrouillage par défaut) ; la confusion « dessin sur le mauvais calque » venait de l'usage, pas d'un bug.

**Why:** projet perso hors packaging ; éviter de redemander l'hébergement, le token ou les choix déjà tranchés.
**How to apply:** pour toute évolution, partir du dépôt local, tester via le serveur `atelier` (émulation téléphone/tablette), bumper `sw.js`, pousser, attendre la publication Pages et vérifier l'URL.
**Sauvegarde de cette fiche** : dans le dépôt `louisvaude/Atelier` (`memoire/project_atelier.md`), **pas** dans `packaging` (consigne 2026-11-30, voir [[feedback_save_memory_github]]). Le dépôt Atelier est **public** : n'y mettre aucun secret.

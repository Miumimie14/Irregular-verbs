# 🐰 Verbes irréguliers

Mini-site de révision des verbes irréguliers anglais (49 verbes, de *arise* à *get*) : **flashcards**, **QCM** et **Associer**. Fonctionne sur téléphone, s'installe comme une appli et marche hors-ligne. La progression est enregistrée dans le navigateur.

## Fichiers
- `index.html` : toute l'application (liste des verbes, styles, code)
- `manifest.json` : installation sur l'écran d'accueil
- `sw.js` : fonctionnement hors-ligne
- `icon-192.png`, `icon-512.png` : icônes

## Mise en ligne (GitHub Pages)
1. Créer un dépôt, y déposer tous les fichiers à la racine.
2. *Settings → Pages → Deploy from a branch → main / (root)*.
3. Le site est disponible sur `https://<pseudo>.github.io/<depot>/`.

## Modes
- **Flashcards** : verbe → on retourne : traduction, V1/V2/V3, définition. « Je sais » / « À revoir ».
- **QCM** : deux réponses à donner (prétérit et participe passé), deux choix à chaque fois.
- **Associer** : 5 verbes par manche, relier chaque V1 à son V2 puis à son V3.
- **Gérer** : liste complète et bouton « Tout recommencer ».

## Modifier la liste
Dans `index.html`, tableau `RAW` : `["français","V1","V2","V3","définition"]`. Plusieurs formes acceptées : `"burned/burnt"`. Après modification, changer `CACHE` dans `sw.js` (`v2`, `v3`…) pour forcer la mise à jour chez l'élève.

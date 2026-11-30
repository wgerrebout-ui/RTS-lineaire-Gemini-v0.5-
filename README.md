# Warcraft III-Style RTS — Ultra Graphics, Audio & Hero Campaigns

Architecture complète, shaders cartoon / toon stylisés, moteur audio spatialisé WebAudio, système de 4 campagnes didactiques (1 par faction mettant en scène chaque héros) et suite de tests automatisés prêts pour GitHub.

## Contenu de l'archive

- `src/graphics/cartoonShader.js` — Shader stylisé inspiré de Warcraft III (quantification lumineuse, rim light, contour / outline, brouillard de guerre / fog of war).
- `src/audio/soundEngine.js` — Moteur sonore procédural & spatialisé (WebAudio API : impacts, sorts, voix/accords de sélection de héros, ambiance de faction, master/SFX/music).
- `src/campaigns/campaignManager.js` — Gestionnaire des **4 campagnes didactiques** (1 par faction, chaque campagne présentant et utilisant chaque héros de la faction, avec étapes tutorielles et critères de validation).
- `src/core/gameEngine.js` — Boucle de simulation RTS, gestion des factions, héros, ressources, sélection, commandes et état de test.
- `tests/game.test.mjs` — Suite de tests unitaires et d'intégration (Node.js `node:test` / `node:assert/strict`) couvrant les 5 axes demandés.
- `.github/workflows/ci.yml` — Pipeline GitHub Actions exécutant automatiquement les tests à chaque `push` ou `pull_request`.

## Démarrage rapide

```bash
npm test
```

## Notes importantes

- Aucun fichier de jeu existant n'ayant été fourni dans la conversation, cette archive fournit une base modulaire propre et testable prête à être intégrée dans votre dépôt GitHub (ou à être étendue selon votre moteur actuel : Three.js, Babylon.js, Phaser, Godo, etc.).
- Les sons sont générés synthétiquement via WebAudio (aucun asset binaire externe requis pour fonctionner immédiatement en navigateur ou passer les tests).

# TODO — Kanban Classe

Fork de [Kanban Markdown](https://github.com/LachyFS/kanban-markdown-vscode-extension) v1.15.1 (MIT). Dernier amont examiné : v1.15.1.
Cible : tableau kanban partagé par une équipe d'élèves dans l'espace **Commun** de la classe (réseau IACA), sans compte ni synchronisation externe.

# À faire

1. ⬜ Publier 2026.11.0 sur le Marketplace et Open VSX : jeton Marketplace expiré (401). Frank : `npx vsce login electropol-fr`, puis `npm run publier`.
2. ⬜ Étape 1 — robustesse en dossier partagé (`storage.ts`), voir le plan ci-dessous.
3. ⬜ Traduire l'interface en français (fichiers `l10n/`, `package.nls.fr.json`).
4. ⏳ Test d'intégration local impossible tel quel : le lanceur (`@vscode/test-electron`, `shell: true`) casse sur l'espace de `C:\- VS Code`.
5. ⏳ `scripts/release.ts` (semver, hérité de l'original) n'est plus appelé par aucun script npm : à déplacer dans `A Examiner/` si Frank le confirme.

# Journal

# v2026.11.0 — 2026.11.0.2

1. ✅ CI : la tâche `build` échouait (`code: not found`) car `npm run package` installe le `.vsix`. CI et `release.yml` appellent désormais `package -- --no-install` ; chemin de l'artefact corrigé (`releases/*.vsix` → `*.vsix`, le `.vsix` sort à la racine).

# v2026.11.0 — 2026.11.0.1

1. ✅ Passage en calver : version publique `2026.11.0`, `buildNumber` `2026.11.0.1`, manifeste `private`.
2. ✅ CHANGELOG vidé et réécrit en français : section 2026.11.0 + chapitre « Avant le fork » résumant les fonctions héritées de Kanban Markdown 1.15.1.
3. ✅ Règles communes aux extensions de Frank : `npm run publier` (Marketplace + Open VSX, `scripts/publier.mjs`), `npm run package` (`.vsix` au buildNumber, installé, `scripts/paquet.mjs`), `.vsix` ignorés par git, `.vscodeignore` refait (README désormais inclus, `A Examiner/` et `Archives/` exclus).
4. ✅ Scripts npm `pnpm run` → `npm run` (pnpm n'est pas dans le PATH du poste ; fonctionne avec les deux).
5. ✅ `release.yml` (amont) en lancement manuel seulement : il publiait sur chaque étiquette `v*`, doublon avec `publier`.
6. ✅ Version GitHub `v2026.11.0` avec le `.vsix` (29/11/2026).
7. ⬜ Publication Marketplace + Open VSX : `npm run publier` refusé (401), jeton `electropol-fr` expiré. Renouveler (`npx vsce login electropol-fr`) puis relancer `npm run publier`.

# v0.1.0 (avant calver)

1. ✅ Clone, renommage des identifiants `kanban-markdown` → `kanban-classe`, publisher `electropol-fr`.
2. ✅ Attribution MIT conservée (LICENSE : LachyFS + fork).
3. ✅ Icône 3D (`resources/icon.webp`, `icon.png` 256 px pour le Marketplace, `icon.svg` source).
4. ✅ Nom définitif : **Kanban Classe** (`kanban-classe`), sans marque tierce.
5. ✅ Intégration continue : identifiant `LachyFS.kanban-classe` oublié au renommage (test d'activation + bouton Réglages du panneau) → `electropol-fr.kanban-classe` ; matrice 3 OS (ajout macOS) avec `fail-fast: false`.
6. ✅ Dépôt GitHub `FrankSAURET/Kanban-Classe` (public), `upstream` = LachyFS.
7. ✅ README en français avec crédits LachyFS.

# Plan

## Contexte retenu

- Tâches : un fichier `.md` par tâche dans `V:\…\Commun\…` (lecture/écriture pour toute la classe, aucune restriction de droits possible).
- Configuration (acteurs, colonnes, modèles) : `Ressources` (lecture seule élèves, écrite par le professeur).
- Postes : VS Code installé ; extension installée par compte **et** par poste → prévoir un déploiement simple.
- Commun est sauvegardé par le lycée.
- Identification automatique par l'identifiant de session Windows (code IACA).

## Constat de l'audit (28/11)

- ✅ Déplacer une carte n'écrit **que** son fichier (`_moveFeature`, index fractionnaire `order`). Bon pour l'écriture concurrente.
- ✅ Surveillance des fichiers déjà présente (`createFileSystemWatcher` sur `**/*.md`, anti-rebond).
- ⚠️ Aucune vérification avant écriture : la dernière écriture écrase silencieusement (`workspace.fs.writeFile` direct, ~10 appels dans `KanbanPanel.ts`).
- ⚠️ Pas de vérification périodique : sur lecteur réseau, des événements peuvent être manqués.
- ⚠️ `_deleteFeature` supprime réellement le fichier.
- ⚠️ La migration des anciens `order` entiers réécrit **toutes** les cartes au chargement (sans danger sur un tableau neuf, à neutraliser).
- ❌ `assignee: string | null` (un seul acteur) dans `src/shared/types.ts` et `featureFrontmatter.ts`.
- ❌ Ni points de vérification, ni estimation, ni prérequis, ni vue tableau.
- Base saine : `pnpm typecheck` OK, 215 tests unitaires OK, build OK.

## Étape 1 — Robustesse réseau partagé (priorité 1, avant toute fonctionnalité)

- ⬜ Centraliser toutes les écritures dans un module `storage.ts` (une seule fonction `writeTask`)
- ⬜ Écriture atomique : fichier temporaire `.tmp-<poste>` puis `rename`
- ⬜ Contrôle optimiste : mémoriser `mtime` + taille (ou hash) à la lecture ; si changé au moment d'écrire → recharger, avertir, ne pas écraser
- ⬜ Vérification de secours toutes les 5 s (liste des fichiers + `mtime`), en plus du watcher
- ⬜ Suppression = déplacement dans `_archive/` (jamais de `delete`)
- ⬜ Historique léger : copie de la version précédente dans `.historique/<id>/<date>.md` (nombre de versions limité)
- ⬜ Désactiver la migration « order entier » quand le dossier est partagé
- ⬜ Test : 2 instances VS Code sur le même dossier réseau, déplacements et éditions simultanés

## Étape 2 — Modèle de données

- ⬜ `assignees: string[]` (lecture rétro-compatible de `assignee`)
- ⬜ Points de vérification pondérés dans le corps : `- [x] Câblage {3}` (poids 1 par défaut) → `progress` calculé, jamais stocké
- ⬜ `estimate` (ex. `2h`, `30min`, `1.5j`), modifiable
- ⬜ `requires: [id, …]` + `dueDate` (déjà présent)
- ⬜ Mettre à jour `parseFeatureFile` / `serializeFeature` et les tests unitaires

## Étape 3 — Configuration et identité

- ⬜ Réglages `kanban-classe.tasksPath` (Commun) et `kanban-classe.configPath` (Ressources)
- ⬜ `config.yml` (Ressources) : équipe, acteurs `{ login: prénom/initiales }`, colonnes, poids par défaut
- ⬜ Lire `os.userInfo().username` → acteur courant ; filtre « Mes tâches » par défaut
- ⬜ Champ `modifiedBy` (traçabilité, utile pour l'évaluation)

## Étape 4 — Interface

- ⬜ Carte : pastilles acteurs multiples, barre de progression %, estimation, échéance, icône 🔒 si prérequis non terminé
- ⬜ Éditeur : liste des points de vérification avec poids, sélection multiple d'acteurs, choix des prérequis
- ⬜ Avertissement (pas de blocage) si on passe en « En cours »/« Terminé » une tâche dont un prérequis n'est pas terminé
- ⬜ Filtre par acteur incluant les tâches partagées
- ⬜ Images (collées ou dans `assets/`) et liens dans la description — vérifier le comportement de Tiptap

## Étape 5 — Vue tableau synchronisée

- ⬜ Onglet « Tableau » dans le webview : une ligne par tâche (titre, acteurs, estimation, échéance, prérequis, %, statut)
- ⬜ Édition en ligne → écriture dans le fichier de la tâche (même chemin que l'étape 1)
- ⬜ Ajout rapide de lignes pour construire le kanban en début de projet
- ⬜ Totaux : charge estimée par acteur, % global de l'équipe

## Étape 6 — Déploiement au lycée

- ✅ Générer le `.vsix` (`npm run package` ; publication : `npm run publier`)
- ⬜ Script d'installation pour élève (`code --install-extension kanban-classe.vsix`) déposé dans Ressources, ou à demander à l'administrateur IACA
- ⬜ Fiche élève d'une page + fiche professeur (création d'un tableau, config.yml)
- ⬜ Note RGPD : données internes au lycée, prénoms/initiales, finalité pédagogique (information du DPD si usage généralisé)

## Plus tard

- Burndown / charge par acteur (idées reprises de Kanbn, MIT)
- Export PDF/CSV pour l'évaluation

# TODO — Kanban Classe

Fork de [Kanban Markdown](https://github.com/LachyFS/kanban-markdown-vscode-extension) v1.15.1 (MIT), branche `kanban-classe`.
Cible : tableau kanban partagé par une équipe d'élèves dans l'espace **Commun** de la classe (réseau IACA), sans compte ni synchronisation externe.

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

## Étape 0 — Préparation (fait / à finir)

- [x] Clone, branche `kanban-classe`, renommage des identifiants `kanban-markdown` → `kanban-classe`, publisher `electropol-fr`, version 0.1.0
- [x] Attribution MIT conservée (LICENSE : LachyFS + fork)
- [x] Icône 3D (`resources/icon.webp`, `icon.png` 256 px pour le Marketplace, `icon.svg` source)
- [x] Nom définitif : **Kanban Classe** (`kanban-classe`), sans marque tierce
- ✅ Intégration continue : identifiant `LachyFS.kanban-classe` oublié au renommage (test d'activation + bouton Réglages du panneau) → `electropol-fr.kanban-classe` ; matrice 3 OS (ajout macOS) avec `fail-fast: false`
- ⏳ Test d'intégration local impossible tel quel : le lanceur (`@vscode/test-electron`, `shell: true`) casse sur l'espace de `C:\- VS Code`
- [ ] Créer le dépôt GitHub `electropol-fr/kanban-classe`, pousser la branche, garder `upstream` = LachyFS
- [ ] Traduire l'interface en français (fichiers `l10n/`, `package.nls.fr.json`)
- [ ] Mettre à jour README (usage en classe, crédits LachyFS)

## Étape 1 — Robustesse réseau partagé (priorité 1, avant toute fonctionnalité)

- [ ] Centraliser toutes les écritures dans un module `storage.ts` (une seule fonction `writeTask`)
- [ ] Écriture atomique : fichier temporaire `.tmp-<poste>` puis `rename`
- [ ] Contrôle optimiste : mémoriser `mtime` + taille (ou hash) à la lecture ; si changé au moment d'écrire → recharger, avertir, ne pas écraser
- [ ] Vérification de secours toutes les 5 s (liste des fichiers + `mtime`), en plus du watcher
- [ ] Suppression = déplacement dans `_archive/` (jamais de `delete`)
- [ ] Historique léger : copie de la version précédente dans `.historique/<id>/<date>.md` (nombre de versions limité)
- [ ] Désactiver la migration « order entier » quand le dossier est partagé
- [ ] Test : 2 instances VS Code sur le même dossier réseau, déplacements et éditions simultanés

## Étape 2 — Modèle de données

- [ ] `assignees: string[]` (lecture rétro-compatible de `assignee`)
- [ ] Points de vérification pondérés dans le corps : `- [x] Câblage {3}` (poids 1 par défaut) → `progress` calculé, jamais stocké
- [ ] `estimate` (ex. `2h`, `30min`, `1.5j`), modifiable
- [ ] `requires: [id, …]` + `dueDate` (déjà présent)
- [ ] Mettre à jour `parseFeatureFile` / `serializeFeature` et les tests unitaires

## Étape 3 — Configuration et identité

- [ ] Réglages `kanban-classe.tasksPath` (Commun) et `kanban-classe.configPath` (Ressources)
- [ ] `config.yml` (Ressources) : équipe, acteurs `{ login: prénom/initiales }`, colonnes, poids par défaut
- [ ] Lire `os.userInfo().username` → acteur courant ; filtre « Mes tâches » par défaut
- [ ] Champ `modifiedBy` (traçabilité, utile pour l'évaluation)

## Étape 4 — Interface

- [ ] Carte : pastilles acteurs multiples, barre de progression %, estimation, échéance, icône 🔒 si prérequis non terminé
- [ ] Éditeur : liste des points de vérification avec poids, sélection multiple d'acteurs, choix des prérequis
- [ ] Avertissement (pas de blocage) si on passe en « En cours »/« Terminé » une tâche dont un prérequis n'est pas terminé
- [ ] Filtre par acteur incluant les tâches partagées
- [ ] Images (collées ou dans `assets/`) et liens dans la description — vérifier le comportement de Tiptap

## Étape 5 — Vue tableau synchronisée

- [ ] Onglet « Tableau » dans le webview : une ligne par tâche (titre, acteurs, estimation, échéance, prérequis, %, statut)
- [ ] Édition en ligne → écriture dans le fichier de la tâche (même chemin que l'étape 1)
- [ ] Ajout rapide de lignes pour construire le kanban en début de projet
- [ ] Totaux : charge estimée par acteur, % global de l'équipe

## Étape 6 — Déploiement au lycée

- [ ] Générer le `.vsix` (`pnpm vsce package`)
- [ ] Script d'installation pour élève (`code --install-extension kanban-classe.vsix`) déposé dans Ressources, ou à demander à l'administrateur IACA
- [ ] Fiche élève d'une page + fiche professeur (création d'un tableau, config.yml)
- [ ] Note RGPD : données internes au lycée, prénoms/initiales, finalité pédagogique (information du DPD si usage généralisé)

## Plus tard

- Burndown / charge par acteur (idées reprises de Kanbn, MIT)
- Export PDF/CSV pour l'évaluation
- Publication Marketplace (après validation du nom)

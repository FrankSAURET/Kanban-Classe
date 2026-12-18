# Kanban Classe — mémoire du projet

Extension VS Code : kanban partagé par une équipe d'élèves (STI2D SIN) dans un dossier réseau commun du lycée.
Fork de [Kanban Markdown](https://github.com/LachyFS/kanban-markdown-vscode-extension) v1.15.1 (LachyFS, licence MIT).

- Dépôt : https://github.com/FrankSAURET/Kanban-Classe (public, branche `main`)
- Remote `upstream` : LachyFS (pour récupérer ses corrections)
- Local : `C:\- VS Code\Extensions\Kanban-Classe` — dépôt Git **indépendant**, imbriqué dans `C:\- VS Code\Extensions` qui est lui-même un dépôt (`abriand-sin`, ne suit que son README). Toujours vérifier `git rev-parse --show-toplevel` avant une commande Git scriptée.
- Identifiant d'extension : `kanban-classe` (réglages et commandes `kanban-classe.*`), nom affiché « Kanban Classe », publisher `electropol-fr`
- Versions : règles communes aux extensions de Frank (calver public `2026.11.0` + `buildNumber` à 4 segments `2026.11.0.N` incrémenté à chaque lot, CHANGELOG français sous « prochaine publication »). Version GitHub `v2026.11.0` le 29/11/2026 ; jamais publiée sur le Marketplace ni Open VSX (l'étiquette `v2026.11.0` existe déjà : la première publication se fera sous une nouvelle version, `2026.12.0`).
- Livraison : `npm run package` (`.vsix` au buildNumber, installé), `npm run publier` (pose l'étiquette, voir « Publication » ci-dessous). `release.yml` est en lancement manuel et ne publie plus sur les places de marché : la version GitHub se crée à la main (`gh release create`) avec le `.vsix`.
- pnpm n'est pas dans le PATH du poste : `corepack pnpm …` (les scripts npm appellent `npm run`).
- Le plan de travail détaillé est dans `TODO.md`.

## Publication — Trusted Publishing, AUCUN PAT (depuis le 02/12/2026)
Les PAT Marketplace et Open VSX sont **supprimés** : plus de publication depuis le poste. La seule voie : une étiquette `v<version>` déclenche [publier.yml](.github/workflows/publier.yml) (GitHub Actions, OIDC, environnement `marketplace`), qui publie sur le Marketplace PUIS sur Open VSX.
1. « On prépare la publication » : version calver du jour dans package.json, CHANGELOG daté, CLAUDE.md (état des versions), TODO, typecheck + build, enregistrement + envoi sur `main`.
2. « Publie » : `npm run publier` (vérifie CHANGELOG, enregistrement envoyé, étiquette libre, puis pose et envoie `v<version>`). `npm run publier -- --dry-run` construit le `.vsix` sans rien poser.
3. **J'approuve moi-même** (Frank, 18/12/2026) : `gh run list --limit 1` pour l'id, puis `gh api -X POST repos/FrankSAURET/Kanban-Classe/actions/runs/<id>/pending_deployments -F "environment_ids[]=29293647476" -f state=approved -f comment="Publication <version>"` (environnement `marketplace`, `prevent_self_review` faux donc auto-approbation permise, `gh` connecté en FrankSAURET). Puis je surveille (`gh run watch <id> --exit-status`) et je vérifie en ligne jusqu'à ce que la version soit visible : `curl https://open-vsx.org/api/electropol-fr/kanban-classe/<version>` (200) et `npx @vscode/vsce show electropol-fr.kanban-classe` (~15 min d'affichage). Je ne rends la main qu'à ce moment, avec le lien du travail. Si l'API refuse l'approbation : donner à Frank le lien *Review deployments*. Tout ceci **seulement sur ordre explicite de Frank** (règle globale `versions-publication.md`).
4. Échec avant toute publication → corriger, retirer l'étiquette (`git push origin :v<version>` + `git tag -d`) et la reposer. Open VSX seul en échec → « Re-run jobs » (`--skip-duplicate` saute le Marketplace).
- **`@vscode/vsce` ≥ 4.1.1** obligatoire : la 4.0.0 envoie l'échange OIDC sans `api-version` (400 de la Marketplace). Versions figées exactes dans package.json : vsce `4.1.1`, ovsx `1.3.0`.
- Côté sites (une fois) : politique Trusted Publishing sur la Marketplace (éditeur electropol-fr) et sur open-vsx.org, triplet `FrankSAURET/Kanban-Classe` / `publier.yml` / `marketplace`.

## Pourquoi ce fork (décisions prises le 28-29/11/2026)

Aucune extension ne couvrait les besoins. Comparées : Kanbn (fork samgiz), Kanban Markdown (LachyFS), Backlog.md + extension, Sharable Kanban Boards, mkloubert/vscode-kanban (archivée en 2022, JSON unique).
LachyFS retenue pour son **modèle de stockage** : un fichier `.md` (en-tête YAML) par carte, statut et ordre (index fractionnaire `order`) stockés **dans la carte** → déplacer une carte n'écrit que ce fichier. Kanbn écarté à cause de son `index.md` central réécrit à chaque déplacement. Stack moderne : TypeScript, esbuild, React 18, Vite, Tailwind, Zustand, Tiptap.
Les idées de Kanbn (relations, charge, burndown) peuvent être reprises (MIT des deux côtés).

Nom : « IACA » abandonné (logiciel réseau existant, conçu dans l'académie de Reims, risque de confusion/marque) → « Kanban Classe ».
Licence : la GPL n'aurait pas empêché la publication Marketplace ; on reste en MIT, attribution LachyFS conservée dans `LICENSE`.

## Besoins fonctionnels (validés)

1. Libre
2. Déplacement des cartes à la souris
3. % d'avancement calculé à partir de **points de vérification pondérés**
4. Filtre par acteur, incluant les tâches partagées
5. **Plusieurs acteurs** par tâche
6. **Estimation** de durée (retouchable) — pas de chronométrage
7. **Tableau récapitulatif synchronisé** dans les deux sens (vue calculée, jamais un fichier partagé)
8. Échéance + prérequis (autre tâche terminée) → **simple avertissement**, pas de blocage
9. Images et liens dans une tâche

## Contexte de déploiement (contraintes fortes)

- Réseau pédagogique IACA du lycée. Par classe : `Ressources` (lecture seule élèves), `Travail` (privé par élève), `Commun` (tout le monde peut tout faire, **impossible de restreindre les droits**, un Commun par classe).
- Tâches dans **Commun** ; configuration (acteurs, colonnes, poids) dans **Ressources**.
- Les élèves ne travaillent qu'au lycée. OneDrive, Nuage (apps.education.fr), Git/GitHub, Live Share écartés : comptes à créer ou partage non souhaité.
- Commun est sauvegardé par le lycée.
- VS Code installé sur les postes ; une extension s'installe **par compte et par poste** → prévoir un `.vsix` + script d'installation.
- Identification automatique de l'acteur via l'identifiant de session Windows (`os.userInfo().username`) : **validée**. Dans les tâches, utiliser prénoms ou initiales (minimisation RGPD).

## Audit du code d'origine (points à corriger)

- `src/extension/KanbanPanel.ts` : ~10 `vscode.workspace.fs.writeFile` directs, sans aucun contrôle → la dernière écriture écrase les autres sans prévenir.
- Watcher `createFileSystemWatcher('**/*.md')` avec anti-rebond, mais pas de vérification périodique (peu fiable sur lecteur réseau).
- `_deleteFeature` supprime réellement le fichier.
- La migration des anciens `order` entiers réécrit toutes les cartes au chargement.
- `assignee: string | null` (un seul acteur) dans `src/shared/types.ts` et `src/shared/featureFrontmatter.ts`.

## Priorité absolue : robustesse en dossier partagé (étape 1 du TODO)

Avant toute nouvelle fonctionnalité :
- toutes les écritures passent par un module unique `storage.ts`
- écriture atomique (fichier temporaire puis `rename`)
- contrôle optimiste : `mtime` + taille (ou hash) mémorisés à la lecture ; si changé → recharger et avertir, ne jamais écraser
- vérification de secours toutes les ~5 s en plus du watcher
- suppression = déplacement dans `_archive/` ; historique léger dans `.historique/`
- jamais de fichier central réécrit par tout le monde

## Formats prévus dans les fichiers de tâches

```yaml
assignees: [ab, cd]   # lecture rétro-compatible de l'ancien champ assignee
estimate: 2h
requires: [id-tache]
dueDate: 2026-12-15
```
Points de vérification dans le corps : `- [x] Câblage {3}` (poids 1 par défaut) → % calculé, jamais stocké.

## Commandes

```
pnpm install
pnpm typecheck
pnpm test          # 215 tests unitaires (vitest) verts après le fork
pnpm build
```
F5 dans VS Code pour lancer l'hôte de développement.

## Méthode de travail / conventions

- Frank programme le plus souvent en Python ; projet TypeScript ici. Préférer des explications étape par étape et des compromis exposés honnêtement.
- Langue de l'interface et de la doc : français.
- PowerShell sur le PC : les outils (gh, git) écrivent leur progression sur stderr → `NativeCommandError` sans gravité ; utiliser `$ErrorActionPreference='Stop'` et vérifier le dépôt courant dans les scripts.
- Ne pas pousser sur GitHub sans accord (dépôt public).

## État au 29/11/2026

- Fait : fork, renommage complet en `kanban-classe`, icône 3D (`resources/icon.webp`, `icon.png` 256 px pour le Marketplace, `icon.svg` source), `TODO.md`, publication GitHub.
- Prochain : README en français + crédits (dépôt désormais public), puis étape 1 (`storage.ts`).

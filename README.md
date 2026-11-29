<div align="center">

<img src="resources/icon.png" alt="Kanban Classe" width="80" />

# Kanban Classe

Tableau kanban partagé pour les projets d'équipe en classe, dans VS Code.

</div>

> **En cours de développement.** L'extension reprend pour l'instant les fonctions de Kanban Markdown ; les adaptations au travail en classe sont en préparation (voir [TODO.md](TODO.md)).

## Principe

Une équipe d'élèves suit son projet sur un tableau kanban commun, stocké dans un dossier partagé du réseau du lycée. Pas de compte à créer, pas de service externe : chaque tâche est un simple fichier Markdown, lisible et modifiable hors de l'extension.

Chaque tâche porte son propre statut et sa position. Déplacer une carte ne modifie que le fichier de cette carte, ce qui limite les conflits quand plusieurs élèves travaillent en même temps.

## Fonctions disponibles

- Colonnes personnalisables, déplacement des cartes à la souris.
- Éditeur intégré (texte enrichi) ou éditeur Markdown de VS Code.
- Priorité, échéance, étiquettes, regroupement par épopée.
- Recherche plein texte et filtres (priorité, acteur, étiquette, échéance).
- Mise à jour automatique quand un fichier change.
- Thème clair ou sombre selon VS Code.

## Fonctions prévues

- Écriture sûre en dossier partagé : écriture atomique, détection des modifications concurrentes, jamais d'écrasement silencieux.
- Suppression remplacée par un archivage.
- Plusieurs acteurs par tâche, identification automatique de l'élève par sa session Windows.
- Avancement calculé à partir de points de vérification pondérés.
- Estimation de durée, prérequis entre tâches, avertissement en cas de retard.
- Tableau récapitulatif modifiable, synchronisé avec les cartes.

## Format d'une tâche

```markdown
---
status: "in-progress"
priority: "high"
assignees: [ab, cd]
estimate: 2h
dueDate: 2026-12-15
requires: [cablage-carte]
---

# Programmer le capteur

- [x] Câblage {3}
- [ ] Code de lecture {2}
- [ ] Tests
```

Les champs `assignees`, `estimate`, `requires` et les poids `{n}` appartiennent aux fonctions prévues. Dans les tâches, utiliser prénoms ou initiales plutôt que des noms complets.

## Installation

L'extension n'est pas encore publiée. Une fois le fichier `.vsix` construit :

```bash
code --install-extension kanban-classe-<version>.vsix
```

Puis, dans la palette de commandes : **Open Kanban Board**.

## Développement

Prérequis : Node.js 20.19+ ou 22.12+, pnpm.

```bash
pnpm install       # dépendances
pnpm dev           # construction en continu
pnpm build         # construction de production
pnpm typecheck     # vérification des types
pnpm test          # tests unitaires
```

`F5` dans VS Code lance l'hôte de développement.

Technologies : TypeScript, API VS Code, esbuild ; vue web en React 18, Vite, Tailwind CSS, Zustand, Tiptap.

## Crédits

Kanban Classe est un dérivé de [Kanban Markdown](https://github.com/LachyFS/kanban-markdown-vscode-extension) (version 1.15.1), créé par LachyFS et ses contributeurs. Merci à eux.

## Licence

[MIT](LICENSE) — attribution de l'œuvre d'origine conservée.

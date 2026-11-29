# Change Log

Format Calver : **ANNÉE.MOIS.incrément**, l'incrément repartant à 0 chaque mois.

## 2026.11.0 (29 novembre 2026)

### Nouveauté

- Première publication de **Kanban Classe**, fork de Kanban Markdown 1.15.1 (LachyFS, licence MIT). Les fonctions sont pour l'instant celles de l'original, résumées ci-dessous ; les adaptations au travail d'équipe en classe (dossier réseau partagé, plusieurs acteurs, points de vérification pondérés, estimation, prérequis, tableau récapitulatif) arrivent dans les versions suivantes.

## Avant le fork — fonctions héritées de Kanban Markdown 1.15.1

Historique détaillé de l'original : [CHANGELOG de Kanban Markdown](https://github.com/LachyFS/kanban-markdown-vscode-extension/blob/main/CHANGELOG.md).

**Stockage**

- Une tâche = un fichier Markdown avec en-tête YAML (statut, priorité, acteur, échéance, étiquettes, ordre), lisible et modifiable hors de l'extension.
- Déplacer une carte n'écrit que le fichier de cette carte (ordre par index fractionnaire).
- Dossier des tâches réglable, sous-dossier `done` pour les tâches terminées, motif de nom de fichier réglable (avec migration).
- Date de fin (`completedAt`) enregistrée quand une tâche passe à « terminé », affichée en temps relatif.
- Fins de ligne CRLF gérées.

**Tableau**

- Vue en panneau ou dans la barre latérale.
- Colonnes personnalisables (nom, couleur, statut), repliables ; menu de colonne : tout déplacer, archiver les cartes.
- Déplacement des cartes à la souris entre colonnes et dans une colonne ; option pour insérer les nouvelles cartes en haut.
- Badges de priorité, acteur (couleur constante), échéance, étiquettes, nom de fichier ; mode compact ; zoom réglable.
- Recherche plein texte et filtres (priorité, acteur, étiquette, sans étiquette, échéance).
- Mise à jour automatique quand un fichier change ; réglages appliqués en direct.
- Thème clair ou sombre selon VS Code.

**Édition**

- Éditeur intégré en texte enrichi (Tiptap) avec enregistrement automatique, ou éditeur Markdown natif de VS Code.
- Images Markdown (locales ou HTTPS), cases à cocher interactives, liens relatifs ouverts dans le tableau ou l'éditeur.
- Gestion des étiquettes : suggestions, renommage, suppression.
- Annulation d'une suppression ; bouton d'ouverture du fichier source ; détection des modifications externes.
- Raccourcis clavier (`n` pour une nouvelle carte, enregistrer et fermer).

**Divers**

- Lancement d'un agent IA sur une carte (Claude, Codex, OpenCode, Copilot, Cursor), désactivable.
- Interface traduite en anglais, espagnol, portugais et russe.

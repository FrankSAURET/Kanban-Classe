# Comparatif des solutions de partage du kanban

Document de décision (29/11/2026). Question : où stocker les cartes pour qu'une équipe d'élèves les partage au lycée, et le réseau IACA (dossier `Commun`) est-il le bon choix ?

## Contraintes rappelées

1. Élèves sur les postes du lycée uniquement, VS Code installé, extension installée par compte et par poste.
2. Aucun compte supplémentaire à créer pour les élèves, pas de partage hors établissement souhaité.
3. Plusieurs élèves modifient le même tableau en même temps (séances de TP).
4. Données sauvegardées, minimisation RGPD (prénoms ou initiales).
5. Aucun droit d'administration réseau pour l'enseignant : on fait avec ce qui existe.

## Les solutions

### 1. IACA — dossier `Commun` de la classe (choix actuel)

Fichiers `.md` dans un dossier réseau (partage Windows SMB) accessible en écriture par toute la classe ; configuration dans `Ressources` (lecture seule élèves).

- **Pour** : déjà en place, aucun compte, sauvegardé par le lycée, données restent dans l'établissement, l'extension n'a besoin que du système de fichiers, le modèle « un fichier par carte » limite les conflits.
- **Contre** : aucun verrou ni arbitrage — deux élèves qui enregistrent la même carte s'écrasent si l'extension ne contrôle pas ; notifications de modification (watcher) peu fiables sur lecteur réseau → vérification périodique obligatoire ; latence SMB ; n'importe quel élève peut effacer ou abîmer le dossier (droits non restreignables) ; un `Commun` par classe → pas de projet inter-classes ; accès limité au lycée.
- **Inconnues à lever** : lettre de lecteur identique sur tous les postes ou chemin UNC (`\\serveur\...`) ? VS Code bloque par défaut les chemins UNC hors liste blanche (réglage `security.allowedUNCHosts`) ; fichiers « hors connexion » Windows actifs ou non (copie locale qui se synchronise en différé = conflits) ; quota ; antivirus qui verrouille les fichiers juste écrits ; profil itinérant (l'extension suit-elle l'élève d'un poste à l'autre ?).

### 2. Nuage (apps.education.fr, Nextcloud)

Dossier Nextcloud partagé, synchronisé sur le poste par le client de bureau ou monté en WebDAV.

- **Pour** : hébergement souverain Éducation nationale, accès depuis la maison possible, historique des versions côté serveur.
- **Contre** : comptes élèves non fournis ou à créer, client de synchronisation à installer sur chaque poste, synchronisation différée → fichiers en conflit (`carte (conflicted copy).md`) que l'extension devrait gérer.

### 3. OneDrive / Teams (Microsoft 365 Éducation)

- **Pour** : synchronisation intégrée à Windows, historique des versions.
- **Contre** : comptes Microsoft élèves non disponibles ou non souhaités, données hors établissement, même problème de copies en conflit que Nuage.

### 4. Git (GitHub ou Forge des communs numériques éducatifs)

Le tableau est un dépôt ; chaque élève récupère, modifie, enregistre, envoie.

- **Pour** : historique complet, fusion automatique des fichiers texte, aucune perte silencieuse, intégré à VS Code, cohérent avec la filière SIN.
- **Contre** : comptes à créer, manipulations (récupérer/envoyer) que les élèves oublieront → tableau jamais à jour en séance, conflits de fusion à résoudre à la main, inadapté à un usage « temps réel » en TP.
- **Variante** : dépôt Git *local* dans `Commun` sans serveur — même fragilité qu'IACA plus la corruption possible du dossier `.git` par accès simultanés. À écarter.

### 5. Live Share

L'enseignant (ou un élève) héberge une session, les autres s'y joignent et voient le même tableau.

- **Pour** : vrai temps réel, aucun conflit (un seul exemplaire des fichiers).
- **Contre** : compte Microsoft ou GitHub pour chacun, l'hôte doit rester connecté toute la séance, rien ne fonctionne s'il est absent, services Microsoft externes.

### 6. Petit serveur local (poste enseignant ou Raspberry Pi)

Un service HTTP sur le réseau du lycée détient les cartes ; l'extension devient un client qui lit et écrit via ce service.

- **Pour** : arbitrage centralisé (versions, verrous, temps réel par WebSocket), plus aucun conflit d'écriture, journal fiable.
- **Contre** : demande l'accord et l'aide de l'administrateur réseau (port ouvert, adresse fixe), serveur à maintenir allumé et sauvegardé, gros travail de développement (serveur + protocole), panne du serveur = tableau inaccessible.

### 7. Outil web existant, hors VS Code

Exemples : Digipad (La Digitale, sans compte élève), Kanboard ou Wekan auto-hébergés, Trello.

- **Pour** : rien à développer, temps réel natif, multi-utilisateur éprouvé.
- **Contre** : ne couvre pas les besoins validés (points de vérification pondérés, plusieurs acteurs, estimation, prérequis, récapitulatif synchronisé) ; hors de l'environnement de travail des élèves ; comptes ou hébergement selon l'outil ; Trello = données hors UE.

### 8. Éléa (Moodle de l'Éducation nationale)

Plateforme Moodle académique, élèves connectés par l'ENT ou ÉduConnect. Deux usages possibles.

- **Éléa comme stockage de l'extension** : passer par les services web de Moodle (API REST). Ils exigent un jeton par utilisateur et une activation par l'administrateur de la plateforme, presque toujours désactivée pour les élèves. Aucune activité ne sert de dépôt de fichiers modifiables par tous. **Impasse.**
- **Éléa à la place de l'extension** : un kanban directement dans un parcours. Deux possibilités : l'activité **Base de données** (une fiche par tâche, champs statut, acteurs, échéance, mais pas de colonnes ni de glisser-déposer) ou le greffon **Kanban** (`mod_kanban`) s'il est installé sur la plateforme de l'académie (à vérifier, l'enseignant ne peut pas l'ajouter lui-même).
- **Pour** : comptes existants, hébergement Éducation nationale, sauvegardé, accessible depuis la maison, droits gérés par Moodle (pas de casse possible), temps réel ou presque, rien à installer sur les postes.
- **Contre** : hors de VS Code ; points de vérification pondérés, estimation, prérequis et récapitulatif absents ou à bricoler ; dépend de ce que l'académie a installé.

## Tableau de synthèse

Notation : ✅ bon, ⚠️ moyen ou à vérifier, ❌ bloquant.

| Critère | IACA Commun | Nuage | OneDrive | Git | Live Share | Serveur local | Outil web | Éléa |
|---|---|---|---|---|---|---|---|---|
| Sans compte élève | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ⚠️ | ✅ |
| Disponible tout de suite | ✅ | ⚠️ | ❌ | ⚠️ | ⚠️ | ❌ | ✅ | ✅ |
| Données dans l'établissement | ✅ | ✅ | ❌ | ⚠️ | ⚠️ | ✅ | ⚠️ | ✅ (académie) |
| Modifications simultanées | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | ✅ |
| Risque de perte silencieuse | ⚠️ | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Protection contre la casse | ❌ | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ |
| Sauvegarde | ✅ | ✅ | ✅ | ✅ | ❌ | ⚠️ | ⚠️ | ✅ |
| Couvre les besoins 1 à 9 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Utilisable par l'extension | ✅ | ⚠️ | ⚠️ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Effort de développement | moyen | moyen | moyen | moyen | faible | élevé | nul | nul |
| Dépendance à un tiers | lycée | académie | Microsoft | forge | Microsoft | enseignant | éditeur | académie |

## Recommandation

IACA `Commun` reste la seule solution disponible sans compte ni administrateur, et ses faiblesses (écrasement, watcher peu fiable) se traitent dans l'extension : c'est précisément l'étape 1 du TODO (`storage.ts`, écriture atomique, contrôle optimiste, vérification périodique, archive au lieu de suppression). Sa vraie faiblesse non corrigeable est la casse volontaire ou accidentelle du dossier : la sauvegarde du lycée et le dossier `.historique/` la compensent en partie.

Deux précautions :

1. **Valider IACA par un essai réel avant de coder l'étape 1** (voir protocole ci-dessous). Une seule inconnue bloquante — chemin inaccessible depuis VS Code, fichiers hors connexion actifs — change la décision.
2. **Regarder Éléa en parallèle** : si le greffon Kanban est installé dans l'académie, il offre un plan B immédiat, robuste et sans développement, au prix des besoins 3, 6, 7 et 8.
3. **Isoler le stockage derrière une interface** (`storage.ts`) : lire, écrire avec contrôle de version, lister, archiver. Si un serveur local (solution 6) devient possible plus tard, il remplacera ce module sans toucher au reste.

## Protocole d'essai IACA (une séance, 2 ou 3 postes)

1. Ouvrir `Commun` dans VS Code depuis une session élève : par lettre de lecteur, puis par chemin UNC. Noter les messages d'avertissement éventuels.
2. Vérifier sur deux postes que le chemin du dossier est identique.
3. Vérifier que les fichiers hors connexion Windows sont désactivés sur `Commun` (icône de synchronisation, Centre de synchronisation).
4. Créer un fichier sur le poste A : mesurer le délai avant que le poste B le voie dans l'explorateur de VS Code.
5. Enregistrer le même fichier presque simultanément depuis A et B : constater qu'une des deux modifications disparaît sans message (comportement à corriger par l'extension).
6. Tester un renommage de fichier temporaire vers un fichier existant (base de l'écriture atomique) : réussite, durée, verrou antivirus éventuel.
7. Se connecter avec le même compte élève sur un autre poste : l'extension installée est-elle toujours là ?
8. Lire `os.userInfo().username` sur un compte élève : format de l'identifiant (prénom.nom, matricule…).

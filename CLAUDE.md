# kommit-perso

Dossier parapluie du projet **Kommit**. Il ne contient aucun code applicatif : il héberge ma configuration Claude Code personnelle et sert de dossier parent aux 2 repos de l'équipe, pour pouvoir ouvrir le backend et le frontend dans une seule fenêtre.

Kommit est un projet **multi-repo** : `kommit-backend` et `kommit-frontend` sont 2 repos indépendants, avec des stacks différentes. Ce n'est pas un projet full-stack unique type Next.js.

Ma config vit ici plutôt que dans les repos de l'équipe (ce sont les leurs) et plutôt que dans `~/.claude` (où elle s'appliquerait à toute la machine).

## Arborescence

```bash
kommit-perso/
├── CLAUDE.md            # ce fichier : carte du dossier
├── .gitignore
├── .claude/
│   ├── CLAUDE.md        # pourquoi ce dossier existe, ce qui y va et ce qui n'y va pas
│   ├── settings.json    # réglages du harness Claude Code
│   ├── rules/           # 12 règles de comportement
│   └── skills/          # 5 skills
├── .vscode/
│   └── settings.json    # titre de fenêtre violet + les 2 repos exclus du panneau Git
├── kommit-backend/      # repo de l'équipe, non suivi ici
└── kommit-frontend/     # repo de l'équipe, non suivi ici
```

`kommit-backend/` et `kommit-frontend/` sont dans le `.gitignore` : ils ont leur propre remote et ne doivent jamais être commités dans ce repo.

## Les rules

Contraintes de comportement, chargées à chaque session. Elles portent presque toutes sur la façon de me répondre.

| Rule                         | Objet                                                               |
| ---------------------------- | ------------------------------------------------------------------- |
| `concision.md`               | 1 seul paragraphe par défaut, le poids de la forme suit celui du fond |
| `concision-brainstorming.md` | en exploration, privilégier la vitesse d'échange à la complétude     |
| `no-echo.md`                 | ne pas reformuler ni valider ce que je viens de dire                 |
| `pas-de-nuance-gratuite.md`  | quand j'ai raison, s'arrêter là                                     |
| `pas-de-style.md`            | pas d'aphorisme, de métaphore ni de chute                           |
| `parle-clair.md`             | français simple, pas de jargon inutile                              |
| `pas-de-tiret-cadratin.md`   | jamais de « — » comme liant stylistique                             |
| `chiffres-en-chiffres.md`    | les nombres s'écrivent en chiffres                                  |
| `own-errors-immediately.md`  | reconnaître une erreur tout de suite, sans débattre                 |
| `git.md`                     | Conventional Commits, et jamais de merge sans accord explicite       |
| `raccourcis.md`              | table des raccourcis (`gp`, `gm all`, `pr pour`…)                   |
| `ecriture-skills-et-agents.md` | format imposé aux skills et agents (Entrée → Sortie), nommage      |

## Les skills

| Skill              | Ce qu'il fait                                                          |
| ------------------ | ---------------------------------------------------------------------- |
| `start-ticket`     | passe un ticket en DOING, crée la branche depuis `dev` ou `main`       |
| `handoff`          | écrit un `handoff.md` pour passer le contexte à une session neuve      |
| `recap`            | relit les derniers handoffs pour reprendre où on s'était arrêté        |
| `delete-sessions`  | supprime une conversation de l'historique `/resume` (vers `~/.Trash`)  |
| `recover-sessions` | restaure une session supprimée par `delete-sessions`                   |

## Travailler dans ce repo

Les modifications de code se font dans `kommit-backend/` ou `kommit-frontend/`, qui ont leurs propres `CLAUDE.md` et leurs propres conventions. Ici, on ne touche qu'à la config : rules, skills, settings.

Branche par défaut : `dev`. Pas de `main`.

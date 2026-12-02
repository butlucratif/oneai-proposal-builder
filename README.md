# OneAI Proposal Builder

Skill pour Codex et Claude Code qui transforme le brief produit par OneAI R1 Analyzer en landing page commerciale personnalisée pour le R2.

## Utilisation simple

Après installation, joins ou colle le brief du R1 et écris :

```text
Crée la proposition commerciale.
```

Le skill construit la page dans ton projet, signale les informations manquantes et n'invente ni prix, ni ROI, ni engagement.

## Installation

Donne l'URL de ce dépôt à Codex ou Claude Code et demande-lui de l'installer comme skill utilisateur.

Installation manuelle : copie ce dossier complet dans :

- Codex : `~/.agents/skills/oneai-proposal-builder/`
- Claude Code : `~/.claude/skills/oneai-proposal-builder/`

Redémarre ensuite la session de l'agent.

## Publication

Le skill crée et prévisualise la proposition localement. Il ne la publie pas et ne l'envoie pas au prospect sans autorisation explicite.

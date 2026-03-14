# WARP.md

Ce fichier donne des indications à WARP (warp.dev) pour travailler avec le code de ce dépôt.

## Ce que contient ce dépôt

Ce dépôt est un **skill Claude Code / Cursor** implémenté entièrement en Markdown.

L’artefact « exécutable » est `SKILL.md` : Claude Code / Cursor lit le frontmatter YAML (métadonnées + outils autorisés) puis les instructions (prompt) qui suivent.

`README.md` est destiné aux humains : installation, utilisation et résumé des patterns.

## Fichiers principaux

- **`SKILL.md`**
  - Définition du skill.
  - Commence par un frontmatter YAML (`---` … `---`) avec `name`, `version`, `description` et `allowed-tools`.
  - Ensuite : prompt d’édition juridique, liste détaillée des patterns avec exemples avant/après.

- **`README.md`**
  - Instructions d’installation et d’utilisation.
  - Tableau récapitulatif des 17 patterns et historique des versions.

Pour tout changement de fond ou de comportement, considérer `SKILL.md` comme source de vérité et mettre à jour `README.md` en conséquence.

## Commandes utiles

### Installer le skill

Claude Code (recommandé : clone dans le répertoire des skills) :
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/VOTRE_ORG/Lawyer-scrib.git ~/.claude/skills/lawyerscrib
```

Cursor (copie du fichier skill uniquement) :
```bash
mkdir -p ~/.cursor/skills/lawyerscrib
cp SKILL.md ~/.cursor/skills/lawyerscrib/
```

### « Exécution » (Claude Code / Cursor)

- Invoquer le skill : `/lawyerscrib` puis coller le texte à humaniser.

## Modifications et versioning

- Le champ `version:` dans le frontmatter de `SKILL.md` et la section « Historique des versions » de `README.md` doivent rester cohérents.
- En modifiant `SKILL.md`, garder un frontmatter YAML valide et une numérotation des patterns stable (le README y fait référence).

## Licence

MIT © LegalFab

# Folder instructions starter (CLAUDE.md / AGENTS.md)

Use this only inside a deliberate, bounded project or umbrella folder. Never place it directly in the home folder, Documents, Desktop, or the root of a cloud-storage service. Name the file for the product: **`CLAUDE.md`** on Claude, **`AGENTS.md`** on Codex. Copy the block below, replace every `{{placeholder}}`, and delete sections that do not apply. Keep cross-folder identity, language, communication, and safety preferences in the computer-wide file from `global-instructions-starter.md`.

```markdown
# {{Folder name}}: instructions

## What this folder is for

{{The work the agent helps with here, and what a good output looks like.}}

## How the agent works here

- {{Folder-specific workflow, review step, or output requirement.}}
- Use relative paths for references within this folder so the folder can move or be shared.

## System map

| Folder or file | What is in it |
|---|---|
| {{folder}} | {{purpose}} |

## Rules

- Always: {{...}}
- Never: {{...}}

## Context

{{Anything specific to this folder, project, organization, or collaborators that the agent should know.}}

## What comes later

{{Useful next step after the folder has been used, such as adding a connector, saving a repeated workflow as a skill, or rerunning the ZPT Workspace Kit for a check-up.}}
```

> Cross-folder rules belong once in the computer-wide file. This local file contains only this folder's purpose, map, context, rules, and exceptions.

> If the computer-wide file was explicitly declined, offer a separately approved minimal local-only fallback for the identity, language, communication, and safety context this folder needs. Label that limitation and do not present it as a completed computer-wide foundation.

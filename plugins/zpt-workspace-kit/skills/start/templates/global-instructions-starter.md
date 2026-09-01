# Computer-wide instructions starter

Use this for the small private settings file that applies to every agent session on the computer. Resolve the active product settings folder first:

- Claude: `CLAUDE.md` inside `CLAUDE_CONFIG_DIR` when configured. Otherwise use `~/.claude/CLAUDE.md` on Mac or Linux and `%USERPROFILE%\.claude\CLAUDE.md` on Windows.
- Codex: `AGENTS.md` inside `CODEX_HOME` when configured. Otherwise use `~/.codex/AGENTS.md` on Mac or Linux and `%USERPROFILE%\.codex\AGENTS.md` on Windows. Check `AGENTS.override.md` in the same folder first because a non-empty override loads instead of the normal file. Include any override in the review and resolve its intended role before writing.

When a Codex override is no longer needed, deactivate it only with approval and keep durable content in `AGENTS.md`. When it must remain active, fill the override as the complete effective file because the base is ignored. Never split required active sections between the two files.

A `CLAUDE.md` or `AGENTS.md` directly in the home folder is not the normal computer-wide destination. The Claude file can act too broadly through ancestor loading; the Codex file is misplaced and usually is not the effective global file for repository work. Replace every `{{placeholder}}`, remove sections that do not apply, and show the filled version for approval before writing it.

```markdown
# Computer-wide agent instructions

This file applies across all folders on this computer. Instructions inside a specific folder add local context and exceptions, and they load only when the session is in that folder, so this file names where they live.

## Person and language

- Name: {{name}}
- Stable role or areas of responsibility: {{short description}}
- Preferred conversation language: {{language}}
- Preferred language for saved files: {{language}}
- Other languages used when relevant: {{optional}}

## How the agent communicates

- {{stable preference for answer length, tone, or format}}
- Explain unfamiliar terms in plain language before using them.
- Adapt teaching depth to the task and the person's stated preference; confirm when the right level is unclear.

## How the agent changes things

- Show a short plan and get approval before creating, moving, renaming, or editing files.
- Treat permission to inspect folders as read-only access, not permission to change them.
- Restate irreversible actions and actions affecting other people or external systems, then confirm before proceeding.
- Keep passwords, credentials, and other secrets out of ordinary files.

## File and folder conventions

- {{stable naming and organization conventions}}
- Use relative paths in portable or shared project files.
- Platform-appropriate home-relative paths are allowed in this private computer map when a machine-specific location is deliberate, such as `~/work` on Mac or Linux and `%USERPROFILE%\Work` on Windows.

## Computer and workspace map

| Location | Purpose | Own instructions file | Private or shared | Backup or sync |
|---|---|---|---|---|
| `{{actual platform-appropriate home-relative path}}` | {{what belongs here}} | {{yes / no}} | {{private / shared with whom}} | {{service or none}} |
| `{{~/work/{{project}}}}` | {{the project worked on most}} | yes | {{shared with the team}} | {{service or none}} |

- A folder's own instructions file is not guaranteed to load when the session starts somewhere else. For work belonging to a folder above, open the session in that folder, or read its instructions file first and follow it.

## Privacy and sharing boundaries

- {{what must never be stored or shared}}
- {{folders or information that need extra care}}

## Product roles

- {{optional stable division of work between Claude, Codex, or other tools}}

## Maintenance and sources of truth

- Confirm facts that may have changed before relying on them.
- Update this file and the computer map after a major structural change.
- Sources of truth: {{durable files or systems that define the current setup}}
```

Keep only durable, genuinely cross-folder information. Leave project rules, client details, temporary journey state, secrets, and unresolved placeholders out. A compact operating manual for the person and computer is the target, not a history of every task.

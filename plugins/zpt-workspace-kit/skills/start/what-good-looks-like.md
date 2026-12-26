# What good looks like

The standard a healthy agent setup is measured against. Read the computer-wide standard on every normal journey. When the path includes improving, use the full file in Orient to judge what exists and in Propose to shape the target.

## A healthy setup at a glance

- Clear **computer-wide and local instructions files** that work together: the computer-wide file says who the person is and captures durable preferences; each local file explains that folder's work, map, context, and exceptions.
- A computer-wide file that **names the work folders carrying their own instructions**, and says to open the session there or read that file first, because a local file does not load when the session starts elsewhere.
- A **folder structure** that matches the work, no bigger than it needs to be.
- **Context files** that hold the business knowledge the agent needs to stay useful.
- A **computer-wide layer** in the active product settings folder, respecting `CLAUDE_CONFIG_DIR` or `CODEX_HOME` when configured, holding durable identity, both language preferences, cross-folder rules, and a high-level computer map.
- A **confirmed current-state map** based only on an approved read-only look, information supplied by the person, or both, with the evidence source and unchecked areas labeled.
- **Memory** that persists useful facts across sessions, indexed so it does not duplicate.
- **Readable filenames** a non-technical teammate understands at a glance.
- **Portable paths** in shared project files, with home-relative machine paths allowed only in the private computer-wide map when deliberate.
- A few **conventions** that make the agent predictable.

## The instructions files

The agent reads the applicable layers at the start of a session, and which layers apply depends on where the session opened. Together they cover:

- **Who the person is** and what they do, stored once in the computer-wide file.
- **What the work is** and what good output looks like.
- **A system map**: what lives where and when to read it.
- **Rules**: durable rules in the computer-wide file, local rules and exceptions in the relevant folder.
- **Context**: stable personal context computer-wide, with folder, project, organization, and collaborator context kept local.

A local instructions file belongs inside a deliberate, bounded project or umbrella folder. Do not create one directly in the home folder, Documents, Desktop, or the root of a cloud-storage service.

## Folder structure

Sensible, optional building blocks. Use only what the work needs:

- `company-context/` (or `context/`): business knowledge the agent reads to stay aware.
- `workflows/`: end-to-end processes, documented.
- `output/`: what the agent produces.
- `templates/`: reusable skeletons.
- `example-docs/`: real reference documents, used but not changed.
- `_archived/`: retired material, kept for reference, never deleted in place.

### One business or many

- **One coherent area** (personal life, or a single business): one folder.
- **Several businesses** (for example a holding company over a few brands): either an **umbrella** (one top-level folder, a subfolder per business, shared context and skills at the root) when they share contacts, voice, or process; or **separate folders** with the truly-global rules in the hidden global `.claude` folder when they are genuinely independent. Full guidance in `key-concepts.md`.
- A giant "everything" folder with no structure is a smell, not a target.

### Consolidating scattered folders into an umbrella

When the right move is to pull several scattered folders into one umbrella, do it safely so a non-technical user does not break paths or lose work:

- **Copy, do not move.** Bring a copy into the new structure and verify it before touching the original.
- **Keep originals** in `_archived/` (or untouched) until the new layout is confirmed working.
- **One area at a time.** Migrate, verify, then move to the next; no big-bang move.
- **Re-check relative paths** after each move, since files that referenced each other may now sit at a different depth.

### The global layer

A healthy setup uses the active product settings folder for a small computer-wide operating manual. Claude uses `CLAUDE_CONFIG_DIR` when configured, otherwise `~/.claude` on Mac or Linux and `%USERPROFILE%\.claude` on Windows. Codex uses `CODEX_HOME` when configured, otherwise `~/.codex` on Mac or Linux and `%USERPROFILE%\.codex` on Windows. The durable filenames are `CLAUDE.md` and `AGENTS.md`; a non-empty Codex `AGENTS.override.md` takes precedence and is normally temporary. A home-root `CLAUDE.md` can act too broadly through Claude's ancestor loading, while a home-root `AGENTS.md` is misplaced and usually is not Codex's effective global file for repository work.

A good computer-wide file passes every check below:

- The exact destination is correct for the active product, including the Codex override check.
- The person's durable identity and stated preferred conversation and saved-file languages are present.
- Communication, approval, safety, file conventions, privacy, and sharing rules are clear and actionable.
- The high-level computer map contains only confirmed locations and labels purpose, sharing, and backup or sync status.
- Platform-appropriate home-relative paths are used for private machine locations, such as `~/work` on Mac or Linux and `%USERPROFILE%\Work` on Windows; hardcoded username paths are avoided unless deliberately required.
- Project rules, client details, temporary journey state, secrets, and passing task notes are absent.
- Cross-folder rules appear once here, not copied into local files, and no ancestor or local file contradicts them silently.
- When both Claude and Codex are in use, shared identity, language, map, safety, and file rules agree across both computer-wide files; only genuine product-specific responsibilities differ.
- No unresolved placeholders remain.

A full review also reports relevant `skills/`, memory, and configuration without treating every hidden setting as something to change. After a write, reopen the file and check for unintended stray instruction files at broad roots. Then require a fresh neutral-folder session that confirms the exact computer-wide source, followed by a fresh target-folder session that confirms computer-wide and local layering. Claude can expose loaded `CLAUDE.md` paths through the product's memory view; Codex must identify whether `AGENTS.override.md` or `AGENTS.md` loaded. When either check cannot run, label the result **written, not yet verified**.

## Memory

A mature setup remembers across sessions instead of starting cold each time:

- **Working memory** is the instructions file read at the start of every session.
- **A knowledge base** is small note files written over time, kept in the memory area of the hidden global folder, with a `MEMORY.md` index that points to them rather than copying their contents.

What good looks like: one fact per note, no duplicates, an index that points rather than repeats, and durable facts captured (not passing chatter). A setup with no memory at all is a maturity gap worth naming; a memory store full of duplicates or stale facts is worth tidying.

## Skills vs workflows vs plain docs

- **Plain doc**: reference knowledge the agent reads. Most setups need these first.
- **Workflow**: an end-to-end process written down (for example, "monthly reporting").
- **Skill**: a reusable task the agent can run on command. These come later, once the process is clear.

Start with a strong instructions file and a few plain docs. Add workflows and skills only when a process has proven itself.

**Where a skill lives matters.** A project skill (`.claude/skills/`) works only in that folder; a global skill under `skills/` in the active Claude settings folder works everywhere. When a global and a project skill share a name, Claude Code runs the global one. Plugin skills carry their plugin name in front, so they never clash. So the same skill copied into several folders usually belongs in the global folder once, and a global skill can silently shadow a project one of the same name.

## Naming

- Descriptive, lowercase, hyphenated: `meeting-notes.md`, `deal-pipeline.md`.
- Must pass the non-technical-reader test: the name alone says what the file holds.
- No `README.md`, `INDEX.md`, `MAIN.md`, `NOTES.md`. `overview.md` only when it truly is an overview.

## Paths

- Use relative paths inside portable or shared project files. In a private computer-wide map, platform-appropriate home-relative paths such as `~/work` on Mac or Linux and `%USERPROFILE%\Work` on Windows are allowed because they describe the actual machine without hardcoding a username. Avoid fully resolved username paths unless a machine-specific absolute path is deliberately required.

## Conventions worth having

These conventions are cross-cutting: they should hold in every folder, so the healthy home for them is the **global instructions file**, set once, rather than re-typed into each local file. When the improve path finds them only in local files (or repeated across several), the fix is to lift them up to the global layer.

- **No pronouns in files**: names and the agent's name, never "I" or "you".
- **Short answers**: punchy and to the point, never an essay.
- **Planning protocol**: discuss before building, ask questions in small batches, list steps first, get approval before implementing.
- **Sketch before restructuring**: a folder tree or simple diagram in the chat before anything is created or moved.
- **Confirm before executing**: restate a task and confirm before anything multi-step or irreversible. Each workflow doc also opens with its own gate section, because the more specific instruction wins at the point of use.
- **🔴 to flag what the person must do**, on its own line, in bold.
- **Portable paths in local files**, with home-relative paths allowed in the private computer-wide map.
- **Descriptive, readable filenames**: no `README.md` or `INDEX.md` (see Naming).

Personal writing preferences belong in the global file too, offered as examples rather than imposed: a preferred date style (such as "May 8th, 2026"), or punctuation the person never wants the agent to use. Project-specific rules (a client's confidentiality terms, a folder's output format) stay in that folder's local instructions file.

## Intentional exceptions (when to leave it alone)

Some of the rules above are defaults, not laws. The most common reason to keep something that looks wrong is that it deliberately mirrors a system the person already uses.

- **Mirroring an external system of record.** If a folder structure or naming scheme matches the organization's existing SharePoint, shared drive, VDR, or CRM taxonomy (for example numbered, spaced deal folders like `1. Legal`, `3. Model & Analysis`), that is a feature, not a defect. Matching what the team already knows beats imposing the generic convention. Leave it.
- **A scheme the team has standardized on.** An established internal convention the whole team reads fluently is worth more than the "ideal" one.

The test is intent and consistency: a deliberate, consistent mirror of how the organization already works is correct. A one-off `README.md` or a stray `/Users/...` path mirrors nothing, so it still gets flagged. When unsure whether something is deliberate, ask the person rather than changing it.

## Signs a setup needs work

- No effective computer-wide or local instructions file, or the combined layers fail to identify the person and the work.
- An empty, misplaced, or unexamined computer-wide layer, including a marker-only file or a stray `CLAUDE.md` or `AGENTS.md` at the home root.
- A local instructions file placed directly at the home folder, Documents, Desktop, or a cloud-storage root instead of inside a bounded area.
- A computer-wide file missing either stated language preference, containing temporary journey state, unresolved placeholders, secrets, or project-specific rules.
- The same cross-cutting rules copied across several local instructions files instead of set once globally.
- A computer map that uses invented paths, hides its evidence source, or presents unchecked areas as verified.
- No memory at all (every session starts cold), or a memory store full of duplicates and stale facts.
- The same skill duplicated into several folders, or a global skill shadowing a project one of the same name.
- Skills and notes scattered with no map tying them together.
- Duplicate or orphaned files.
- Hardcoded `/Users/...` paths.
- Tech-convention filenames a non-technical teammate cannot read.
- A workflow that automates a bad process. Automating a bad workflow only makes it faster, so fix the process first.

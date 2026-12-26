# Key concepts (the agent teaches these as they come up)

> Part of the **ZPT Workspace Kit** by ZPT Partners. The agent explains each idea below in plain language at the moment it becomes relevant: one 💡 at a time, with a small sketch in the chat where it helps, never a lecture. Never assume the person already knows any of this, and never explain what they clearly already know. The chosen ideas, examples, and pace must fit the person's knowledge, language, goals, and actual computer. Patterns specific to the improve path are marked **When improving:**.

## The ground floor: files and folders

A computer stores everything as **files** (a document, a photo, a note) inside **folders**, which can hold other folders. Every file has an address, called a **path**:

```
📁 Documents
└── 📁 my-work
    └── plan.md   ←  its path is Documents/my-work/plan.md
```

Folders whose names start with a dot (like `.claude`) are **hidden** by default. That is why some folders below are hard to find; the reveal tricks are further down.

## Chat vs agent

- **Chat** (the claude.ai or chatgpt.com website, the plain app): you ask, it answers, and when the chat closes, the context is gone. It cannot touch your files.
- **Agent:** the same AI, but working inside your files. It reads them, creates them, edits them, and asks permission along the way.

Where the agent mode lives:

| Product | Chat | Agent mode |
|---|---|---|
| Claude | claude.ai, the Claude app | **Claude Code** (terminal or app) and **Cowork** (the desktop app, claude.ai, the phone, and the Chrome side panel) |
| ChatGPT | chatgpt.com, the ChatGPT app | **Codex** (terminal) and the app's work mode (**GPT Work**) |

This kit needs the agent mode. If the AI says it cannot read files, the person is in plain chat: the fix is to reopen in the agent mode from the table above, mounted to the right folder.

## Prompting: how to talk to an agent

There is no magic syntax. A prompt is an instruction in plain language, everyone phrases them differently, and all of it is valid input. The agent's job is to understand, ask when unsure, and act.

What makes a prompt land better, taught in passing rather than as a lesson:

- **Say the outcome, not the method.** "Draft a thank-you note to the coach" beats "write some text".
- **Context does the heavy lifting.** That is the whole point of the folder: the more the agent can read, the less the person has to type.
- **Correcting is normal.** "Shorter", "warmer", "not like that" are excellent prompts. Nobody nails it first try.
- **Vague is allowed.** "Help me with this" works; the agent asks what "this" is.

**When improving:** how the person prompts is part of the setup. If they report the agent "never gets it", weak context files are the usual culprit, not their phrasing; fix the folder before coaching the person.

## The mounted folder (the most important idea for trust)

Think of the agent as sitting inside one filing drawer: the folder it was opened in.

- It reads **that folder first** and works inside it.
- It does **not** roam the computer. Photos, messages, and other folders stay invisible to it.
- With **permission**, it can step outside: read another folder, or connect to a service. Improving uses exactly this: the agent asks permission to look at the folders it is improving.
- The **permission prompts** are exactly that: the agent asking before it touches anything. Saying yes to a specific request is how you let it work; no is always available.

A sketch worth drawing when teaching this:

```
your computer
├── 📁 photos          (invisible to the agent)
├── 📁 other stuff     (invisible to the agent)
└── 📁 my-folder   ←   the agent lives here
```

## Mapping the computer, with a choice

A useful setup starts with a high-level picture of where work lives, but the person controls the evidence used to draw it.

- **Read-only look approved:** inspect only folder names, relevant AI setup files, and sharing or backup signals within the agreed boundary. Do not open unrelated personal documents.
- **Named folders only:** stay inside those exact locations and label everything else as not checked.
- **No wider look:** ask for a pasted folder list, Finder or File Explorer screenshots, or a simple description. Draw the map from that and label it person-supplied. If no additional structure is shared, draw only the known working folder and mark everything else not checked.

The person confirms the current map before a target structure is proposed. Never invent an unseen path or present an example tree as the person's actual computer.

## Folder-first

Instead of treating AI as a throwaway chat (ask, answer, lose everything on close), you keep a folder that holds structured context about your work or life: who you know, what you are working on, your standards, your voice, examples of good output. You point the agent at the folder, it reads the folder first, and then it helps you as if it had worked with you for months. That is the whole idea this kit builds.

**When improving:** the journey measures how well the existing setup delivers on this idea.

## Markdown (.md files)

Nearly everything this kit builds or improves is a `.md` (markdown) file: ordinary text with a little formatting (`#` for headings, `-` for lists). Any notes or text app opens it (TextEdit on Mac, Notepad on Windows), and the person can read and change every file the agent creates. `CLAUDE.md` and `AGENTS.md` are not special formats, just agreed filenames the products look for.

## Two layers: global and local

- **Local:** an instructions file inside a deliberate, bounded project or umbrella folder. Rules and context for that one area ("this folder is for client X, here is their tone, never share these notes").
- **Global:** one computer-wide instructions file that applies to **every** folder: the person's name, preferred conversation and saved-file languages, stable communication and safety preferences, and a high-level map of where work lives.

| Product | Local file (in the folder) | Global file |
|---|---|---|
| Claude | `CLAUDE.md` | `CLAUDE.md` in the active Claude settings folder, normally `~/.claude/CLAUDE.md` |
| ChatGPT / Codex | `AGENTS.md` | `AGENTS.md` in the active Codex home, normally `~/.codex/AGENTS.md` |

The computer-wide layer prevents repetition; the local layer keeps each folder specific.

💡 **A local file only loads where the session is.** The computer-wide file loads every time. A folder's own instructions file loads when the session opens in that folder, and a file sitting below the session root is read only once the agent works with files there. Opening one level up, next to a project folder rather than inside it, is a normal and often deliberate choice (one session can then see two folders at once), but the project's rules are not live at the first message. That is why the computer-wide file names the work folders and says to read their instructions first.

### What belongs in the computer-wide file

- Durable identity and preferred conversation and file language.
- Stable communication, approval, safety, naming, and organization preferences.
- A confirmed, high-level map of the actual computer, using platform-appropriate paths such as `~/work` on Mac or Linux and `%USERPROFILE%\Work` on Windows.
- Privacy and sharing boundaries, plus a stable division of work between products when one exists.
- Maintenance rules and durable sources of truth.

Project rules, client details, temporary journey state, passwords, secrets, and passing task notes stay out. The file is a small operating manual for the person and computer, not a dumping ground.

### Conventions worth setting once, in the global file

Cross-cutting rules belong in the global file, set once. Good defaults to offer (personal taste, so offer, never force):

- Refer to people by name and to the agent by its name. Avoid "I" and "you" inside files.
- Keep answers short and to the point.
- Discuss the approach before building. Ask questions in small batches the person answers in one message. List the steps of a multi-step task first, then work through them in order.
- Sketch a folder tree or simple diagram in the chat before creating or restructuring anything.
- Restate any irreversible task and confirm before running it.
- Flag anything the person must do, decide, or provide with 🔴 on its own line, in bold.
- Use relative paths in portable or shared project files, so folders survive being moved. Platform-appropriate home-relative paths such as `~/work` on Mac or Linux and `%USERPROFILE%\Work` on Windows are allowed in the private computer-wide map when they describe this machine deliberately.
- Use descriptive, lowercase, hyphenated filenames a non-technical person understands. Avoid `README.md`, `INDEX.md`, and the like.
- A preferred date style (such as "May 8th, 2026"), or punctuation the agent should never use.

**When improving:** the same rules repeated across several local instructions files are the classic sign they should be lifted into the global file once, and removed from the copies.

## The hidden global folder (people always struggle to find this)

The computer-wide settings normally live in a **hidden** folder in the home directory: `.claude` for Claude, `.codex` for Codex. A configured `CLAUDE_CONFIG_DIR` or `CODEX_HOME` moves the corresponding folder, so the agent resolves the active location before proposing a file.

- **Mac:** `~/.claude/` means `/Users/<your-name>/.claude/`. To see hidden folders in Finder, press **Cmd + Shift + . (period)**.
- **Windows:** `%USERPROFILE%\.claude\` means `C:\Users\<your-name>\.claude\`. In File Explorer: **View, then Show, then Hidden items**.

Inside the active Claude settings folder, worth one look: `CLAUDE.md` (computer-wide instructions), `skills/` (skills that work everywhere), `memory/` or a `projects/.../memory/` area (what the agent remembers), `settings.json` and `plugins/` (configuration, usually leave alone). The active Codex home similarly holds `AGENTS.md` plus configuration. If a non-empty `AGENTS.override.md` exists there, it takes precedence and must be reviewed before changing `AGENTS.md`; the override is normally for a temporary global change.

The normal defaults are `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` on Mac or Linux, with `%USERPROFILE%\.claude\CLAUDE.md` and `%USERPROFILE%\.codex\AGENTS.md` on Windows. A home-root `CLAUDE.md` can act broadly through Claude's ancestor loading. A home-root `AGENTS.md` is misplaced and usually is not Codex's effective global file for repository work. Inspect either deliberately rather than copying the pattern.

Most people have never opened this folder, so an old, forgotten global file can quietly shape every session. The agent opens it, recaps what is there in plain language, and asks whether it is still correct before relying on it.

**When improving:** an old global file can even contradict the local folders being looked at, so the confirmation matters double. Bonus census trick: the subfolder names inside `projects/` in the active Claude settings folder encode every folder the person has ever mounted an agent in, which makes it a ready-made map of the sprawl worth cross-checking against what the person remembers.

## Where files end up: Cowork's own folder

Claude Code and Codex work in the folder they are pointed at. **Claude Cowork can be different: unless a folder is chosen, it saves work into its own separate folder**, whose location differs per person and per platform. This is one of the most common ways people "lose" files: they were saved somewhere unexpected.

**When improving:** this is a common reason a setup looks emptier than it is. Half the person's real work may be sitting in the Cowork folder, unexamined. Hunt it down before judging anything.

Finding that folder, or any folder's real path:

- **Mac:** in Finder, hold **Option**, right-click the folder, choose **Copy "(folder)" as Pathname**, and paste it.
- **Windows:** in File Explorer, hold **Shift**, right-click the folder, choose **Copy as path**, or read the address bar.

## Where your real files live: cloud storage

Most people keep their work in a cloud-synced folder, and the real location on disk is not obvious.

- **Mac:** most cloud folders live under `~/Library/CloudStorage/` (for example `OneDrive-<Company>` or `GoogleDrive-<email>`). iCloud Drive is at `~/Library/Mobile Documents/com~apple~CloudDocs`. Dropbox is usually `~/Dropbox` or under `~/Library/CloudStorage/`.
- **Windows:** OneDrive and SharePoint usually sync to `C:\Users\<your-name>\OneDrive` or `C:\Users\<your-name>\<Company Name>`. Dropbox is usually `C:\Users\<your-name>\Dropbox`.
- The path tricks above (Option-right-click on Mac, Shift-right-click on Windows) give the exact answer.

Two gotchas:

- A cloud folder is fine as the home for an agent folder **as long as it is synced to this computer**.
- Cloud apps sometimes keep a file **online-only** (a placeholder on disk). If the agent cannot read a file that is clearly there, make the folder available offline: OneDrive "Always keep on this device", Google Drive "Available offline", iCloud "Keep Downloaded".

## Keeping your work safe

- A folder inside iCloud, OneDrive, Dropbox, or Google Drive is **already backed up**. For a first folder, that is enough. Confirm this instead of demanding tools the person does not have.
- **Git and GitHub** are a power tool for saving labeled versions of a folder and sharing it with others. Optional. A first folder does not need it; when the folder starts to matter, ask the agent to set it up and explain it then.

**Explaining it, if and only if the person turns out to use it.** Two words do all the work, and the everyday comparison lands better than the technical one:

- **Committing** is saving a named version, the way "Save As" keeps last Tuesday's draft of a Word document alongside today's. Nothing leaves the computer.
- **Pushing** is sending those saved versions to the shared copy online, the way emailing the document or dropping it in a shared drive is what actually gets it to other people.
- The catch worth naming: work that was committed but never pushed exists on one computer only. It looks saved and is not backed up.

Never open this topic with someone who does not already use it, and never ask whether they do. The folder answers that: a folder under version control carries its own history, and the saved-remote address says whether a shared copy exists.

**When improving:** where the folder already keeps version history, save a labeled version before changing anything. Otherwise a simple copy of the folder before the Execute step does the job; version control can come later.

## Connectors: when the agent reaches beyond the folder

With permission, the agent can also connect to services the person already uses, through their official interfaces. The words to recognize are **connector** and **MCP**; they mean roughly the same thing here.

- Common ones: **Gmail and Google Calendar**, and **Microsoft 365** (Outlook, OneDrive, SharePoint).
- What that unlocks from a folder: the agent reads your email and answers questions from it, turns messages into updates to your files, drafts replies for you to review and send.
- Setup lives in the product's settings (usually called Connectors), and each connection is authorized once by the person.

This is the natural **second week** step: first the folder works, then it gets connected. The agent offers it as an outlook, and walks through it in a later chat when the person asks.

**When improving:** note which connectors are already wired up and whether they are actually used. A connector nobody uses is clutter; a workflow that would sing with one is an opportunity worth naming.

## Skills: saved workflows you can run on command

A **skill** is a reusable task saved as a small instructions file, run on command ("draft my weekly update"). On Claude, a skill lives in two possible places:

- **Project skill:** inside a folder, at `.claude/skills/<name>/SKILL.md`. Works only in that folder.
- **Global skill:** under `skills/<name>/SKILL.md` in the active Claude settings folder. Works in every folder.

The global skill wins when names collide. Put a skill globally when it should work everywhere (how you like emails written); keep it in the project when it is specific to that work. ChatGPT/Codex has its own way of saving reusable instructions; the agent running this kit can set that up when the need appears.

Skills come **after** the folder: first live with the setup, notice what repeats, then save it as a skill.

**When improving:** watch for the same skill copied into several folders (it probably belongs in the global folder once) and for a global skill silently shadowing a project one of the same name.

## Memory: how a setup remembers across sessions

By default, each chat forgets the last one. A healthy setup fixes this two ways:

- **Working memory:** the instructions file the agent reads at the start of every session.
- **A knowledge base:** small note files the agent writes over time (preferences, decisions, durable facts), plus a short index file that points to them rather than copying them.

The discipline: one fact per note, check for an existing note before adding a new one (no duplicates), keep the index pointing rather than repeating. The agent offers to record durable facts as they come up, not passing chatter.

One thing that catches people out on Claude: memory follows the account rather than the tool, so an ordinary chat and an agent session share one store. A preference picked up in one turns up in the other. That is usually welcome, and it is worth saying plainly, because personal context from a private chat can surface in a work session.

**When improving:** a setup with no memory at all is a maturity gap worth naming; a memory store full of duplicates or stale facts is worth tidying. If someone is puzzled that their chats "already know things", this shared store is the explanation.

## One area or many: umbrella vs separate folders

- **One coherent area** (your personal life, or a single business): one folder.
- **Several areas** (for example a holding company over a few brands, or work plus a rich personal setup): two sensible options.
  - **Umbrella:** one top-level folder with a subfolder per area, plus shared context at the root. Best when the areas share contacts, voice, or processes.
  - **Separate folders:** one folder per area, with truly-global rules in the global file. Best when the areas are genuinely independent.
- Avoid one giant "everything" folder with no structure.
- **One folder per person.** Family members or teammates each build their own; sharing one folder as a first setup ends in a mess.

**When improving:** when the right move is consolidating scattered folders into an umbrella, follow the safe method in `what-good-looks-like.md` ("Consolidating scattered folders") before moving anything.

## What never goes in the folder

Worth saying out loud during the interview:

- **Passwords, banking credentials, and identity numbers: never.** The folder is not a vault.
- Sensitive material (medical, financial, other people's private information) only when the person consciously decides it belongs there, knowing the folder lives on this computer and its cloud sync.

**When improving:** if any of this is already sitting in the setup, flag it 🔴 and propose moving it out.

## Mac vs Windows

The agent detects the platform rather than asking. It matters for paths, the hidden-folder reveal, and the cloud storage locations above; use the right variant without making a topic of it.

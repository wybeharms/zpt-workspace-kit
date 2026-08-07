# Install the ZPT Workspace Kit

The plugin requires an agent with access to the folder being built or improved. It uses no separate credentials and changes nothing without approval.

## Claude

In the Claude desktop app, open **Customize**, **Connectors**, **Plugins**, then **Code**. Search for `zpt-workspace-kit` and install the repository from `wybeharms`.

The terminal route is:

```text
claude plugin marketplace add wybeharms/zpt-workspace-kit
claude plugin install zpt-workspace-kit@zpt-workspace
```

Restart Claude, open an agent session in the intended folder, and say **start the ZPT Workspace Kit**. The explicit Claude command is `/zpt-workspace-kit:start`.

## Codex

Where Codex plugin commands are available, run:

```text
codex plugin marketplace add wybeharms/zpt-workspace-kit
codex plugin add zpt-workspace-kit@zpt-workspace
```

Start a fresh Codex task in the intended folder and say **start the ZPT Workspace Kit**.

## Former ZPT Kit users

The former `zpt-kit@zpt-partners` installation does not migrate automatically. Install this plugin once, then remove the former plugin after confirming the new one starts correctly. Existing `session-notes.md` files and journey markers remain compatible.

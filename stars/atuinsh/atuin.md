---
project: atuin
stars: 33039
description: ✨ Shell history and AI agent sessions, searchable, resumable and synced across machines
url: https://github.com/atuinsh/atuin
---

_Search your shell history and coding agent sessions across machines_

* * *

**Shell history:** Press Ctrl+R to search past commands. Filter by directory, host or exit code, and see how long each command took.

**Atuin Threads:** You and your coding agents can search the same session history. Run `atuin resume` to pick up where you left off, or ask your agent to look up past work through Atuin’s MCP server.

Atuin stores shell history and Threads locally in SQLite. Both work offline without an account. Sync is optional and end-to-end encrypted.

Quick Start
===========

curl --proto '\=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh

The installer runs `atuin setup`. Choose what to record and whether to import existing history. If you enable shell history, **restart your shell**.

History
-------

Alongside each command, Atuin records the time it ran, how long it took, its exit code, working directory, hostname, username and terminal session ID. When available, it records the shell, who wrote the command (a person or an agent) and their stated reason for running it. You can also save command output.

Press Ctrl+R and type part of a command. Press Tab to edit the selected command or Enter to run it.

To find successful `make` commands since 3 pm yesterday:

atuin search --exit 0 --after "yesterday 3pm" make

Atuin supports Zsh, Bash, fish, Nushell, Xonsh and PowerShell.

Threads
-------

Atuin Threads keeps a searchable history of prompts, replies and tool calls across Claude Code, Codex, OpenCode and other coding agents.

Run `atuin resume` to find a conversation and reopen it. To switch agents, choose **Continue in**. You can continue a Claude Code session in Codex without changing the original conversation.

Your agents can use that same history as memory across sessions. With Atuin’s MCP server connected, you can ask Claude Code which tests passed in Codex last week. Claude can look up the recorded test results without you having to find and paste them into chat.

To search messages and tool calls for an error:

atuin threads search 'connection refused'

Supported harnesses are Claude Code, Codex, Opencode, Copilot, Grok, Hermes, and many more.

Sync
----

Sync shell history and Threads across machines with Atuin Cloud or host your own sync server. In both cases, sync is end-to-end encrypted.

MCP
---

Agents connected to Atuin over MCP can also search your shell history and saved command output.

See the documentation or ask for help in the community.

Related projects
----------------

-   Catpuccin for Atuin
-   eshell-atuin
-   mob (tiny creatures in your terminal)

Please open a PR for any others!

Community
=========

Contributors
------------

We are very grateful to all our contributors!

_Made with contrib.rocks._

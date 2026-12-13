---
project: atuin
stars: 33007
description: ✨ Shell history and AI agent sessions, searchable, resumable and synced across machines
url: https://github.com/atuinsh/atuin
---

_making your terminal magical_

* * *

Atuin gives you, and your agents, a history of everything that happened in your terminal.

**Shell history:** Atuin replaces your shell history with a SQLite database that records exit codes, working directories, hosts and durations. Hit Ctrl+R and find any command you've ever run, on any machine.

**Agent threads:** Atuin captures your Claude Code, Codex, OpenCode and other agent sessions. Start a thread on your laptop, then `atuin resume` it on a different machine, in a different harness.

Your agents can, optionally, search everything that's ever happened through the built-in MCP server.

Atuin can also sync both history and threads across all of your machines, end-to-end encrypted. Or it can work totally offline!

Quick Start
===========

curl --proto '\=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh

Then, **restart your shell**.

History
-------

Atuin captures everything you do in the terminal, storing it into a SQLite database. Hitting Ctrl+R opens a pretty pane with all your bash history. Atuin logs your _exit codes_, _working directories_, _hostnames_, _command duration_ and much much more. You can hit Enter to execute a command, Tab to edit any highlighted command.

As well as the search UI, `atuin` has a CLI interface for searching commands:

# search for all successful \`make\` commands, recorded after 3pm yesterday
atuin search --exit 0 --after "yesterday 3pm" make

Finally, agents can search your history too, through our MCP.

Atuin supports Zsh, Bash, fish, Nushell, Xonsh and PowerShell.

### Sync

Atuin can sync all your shell activity, across all your machines (even ephemeral ones). You can either use the official Atuin Hub or you can self-host the sync server. **Everything it syncs is end-to-end encrypted.**

Threads
-------

Atuin captures what your agents do. Automatically move your context and thread history from one machine to another, or from one harness to another.

With _Atuin Threads_, your agent has access to your full history, and the built-in Atuin MCP gives your agent context on everything you've ever done.

You can take a session you started on your personal computer in Claude Code, and `$ atuin resume` it in a remote machine inside Codex.

Similarly to the history index, you can search through your _threads_:

atuin threads search 'c++'

Tip

AI functionality is completely opt-in: `atuin setup` will ask you if you want threads support, or, if you want your binary to have zero AI features, disable the `ai` feature flag during compilation:

cargo install atuin --locked --no-default-features \\
  --features client,sync,check-update,daemon,pty-proxy

Supported harnesses are Claude Code, Codex, Opencode, Copilot, Grok, Hermes, and many more.

Atuin does so much more and we have extensive documentation! If you ever need help, reach out to us through our communities.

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

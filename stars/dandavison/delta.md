---
project: delta
stars: 33094
description: An interface for git, diff, blame, grep/ripgrep, and local code review
url: https://github.com/dandavison/delta
---

Get Started
-----------

Install it (the package is called "git-delta" in most package managers, but the executable is just `delta`) and add this to your `~/.gitconfig`:

\[core\]
    pager \= delta

\[interactive\]
    diffFilter \= delta \--color-only

\[delta\]
    navigate \= true  # use n and N to move between diff sections
    dark \= true      # or light = true, or omit for auto-detection

\[merge\]
    conflictStyle \= zdiff3

Commands to write the config

git config --global core.pager delta
git config --global interactive.diffFilter 'delta --color-only'
git config --global delta.navigate true
git config --global delta.dark true  # or \`delta.light true\`, or omit for auto-detection
git config --global merge.conflictStyle zdiff3

Alternatively, delta can be used as a TUI based on gitu, with many keybindings for exploring `git diff`, `git show`, and `git log` views, the ability to stage directly from delta-rendered diffs (including side-by-side), reorder and fixup commits in your native log view, and all of gitu's other git operations (commit, push, pull, rebase, etc). This is a much more powerful way to use delta:

\[pager\]
    diff \= delta tui
    show \= delta tui
    log \= delta tui

The TUI is experimental: unlike delta itself, the TUI will for the time being make breaking changes to its UI, CLI, and config as it evolves.

See below for videos.

**A complete tui config with ideas for making it look nice**

\[pager\]
    diff \= delta tui
    show \= delta tui
    log \= delta tui
    status \= delta tui
    blame \= delta tui

\[sequence\]
    # Edit \`git rebase -i\` todo lists in delta tui.
    editor \= delta tui sequence-editor

# Everything below is optional: suggestions to show what is available.

\[pretty\]
    commit-format \= tformat:%n%n▸ %h %C(blue)%an %C(blue)%ar%C(auto)%d%C(reset)%n%n    %C(green)%s%C(auto)
    commit-format-full \= tformat:%n%n▸ %h %C(blue)%an %C(blue)%ar%C(auto)%d%C(reset)%n%n%w(0,4,4)%C(green)%s%C(reset)%n%+b

\[delta\]
    # Must match the first line of the \[pretty\] formats above, so that each
    # commit is one cursor stop.
    commit-regex \= ^(▸|commit )
    commit-decoration-style \= blue ol
    # Styles go in a feature rather than here, so that themes (\`T\`) can
    # override them.
    features \= my-theme

    # The TUI's own settings. delta itself does not use them.
    # Arguments of the git log and git show that the TUI runs itself
    # (\`l l\`, \`right\` on a commit).
    log-args \= \--stat
    log-args \= \--date=relative
    log-args \= \--pretty=commit-format
    show-args \= \--pretty=commit-format-full
    # Show a folded file as delta's file header, rather than its diffstat row.
    # file-folded-style = file-style
    # A view of your own; use H to bind features, views, and commands to keys.
    view \= ignore-whitespace {command} \-w

\[delta "my-theme"\]
    file-decoration-style \= magenta ul
    file-added-label \= •
    file-modified-label \= •
    file-removed-label \= •
    file-renamed-label \= •

# delta's collection of themes, for \`T\` to step through:
# \[include\]
#     path = /path/to/delta/themes.gitconfig

Delta has many features and is very customizable; please see `delta -h` (short help) or `delta --help` (full manual), or the online user manual.

Features
--------

-   Interactive TUI (`delta tui`)
-   Language syntax highlighting
-   Word-level diff highlighting
-   Side-by-side view with line-wrapping
-   Line numbering
-   `n` and `N` keybindings to move between files in large diffs, and between diffs in `log -p` views (`--navigate`)
-   Improved merge conflict display
-   Improved `git blame` display (syntax highlighting; `--hyperlinks` formats commits as links to hosting provider etc. Supported hosting providers are: GitHub, GitLab, SourceHut, Codeberg)
-   Syntax-highlights grep output from `rg --json`, `rg`, `git grep`, `grep`, etc
-   Support for Git's `--color-moved` feature.
-   Code can be copied directly from the diff (`-/+` markers are removed by default).
-   `diff-highlight` and `diff-so-fancy` emulation modes
-   Commit hashes can be formatted as terminal hyperlinks to the hosting provider page (`--hyperlinks`). File paths can also be formatted as hyperlinks for opening in your OS.
-   Stylable box/line decorations to draw attention to commit, file and hunk header sections.
-   Style strings (foreground color, background color, font attributes) are supported for >20 stylable elements, using the same color/style language as git
-   Handles traditional unified diff output in addition to git output
-   Automatic detection of light/dark terminal background

A syntax-highlighting pager for git, diff, and grep output
----------------------------------------------------------

Code evolves, and we all spend time studying diffs. Delta aims to make this both efficient and enjoyable: it allows you to make extensive changes to the layout and styling of diffs, as well as allowing you to stay arbitrarily close to the default git/diff output.

  

delta with `line-numbers` activated

  

delta with `side-by-side` and `line-numbers` activated

Here's what `git show` can look like with git configured to use delta:

  

"Dracula" theme

"GitHub" theme

  
  

### Syntax-highlighting themes

**All the syntax-highlighting color themes that are available with bat are available with delta:**

  

`delta --show-syntax-themes --dark`

`delta --show-syntax-themes --light`

  

### Side-by-side view

\[User manual\]

\[delta\]
    side-by-side \= true

By default, side-by-side view has line-numbers activated, and has syntax highlighting in both the left and right panels: \[config\]

Side-by-side view wraps long lines automatically:

### Line numbers

\[User manual\]

\[delta\]
    line-numbers \= true

### Merge conflicts

\[User manual\]

### Git blame

\[User manual\]

### Ripgrep, git grep

\[User manual\]

### TUI mode

\[User manual\]

`delta tui` is an interactive git client and pager that renders with delta: navigate, fold, stage and discard in delta's output. Its codebase started as a fork of gitu by altsem, the UI of which was inspired by Magit.

The TUI is experimental: unlike delta itself, the TUI will for the time being make breaking changes to its UI, CLI, and config as it evolves.

### git diff

Folding files, side-by-side, color themes, line numbers.

01-diff-dark.mp4

### Changing what git diff shows

Context lines, editing the git command, hiding files, whole functions, `gh pr diff`.

02-diff-commands-dark.mp4

### git log

Searching, opening a commit, interactive rebase, `git log -p`.

03-log-dark.mp4

### Staging and committing

Staging files, hunks and lines; committing and amending.

04-commit-dark.mp4

### More features

Help, toggling delta features such as +/- markers, blame, filtering files.

05-features-dark.mp4

### Your own views

git commands of your own, opened from keys, with the commit or file under the cursor.

06-views-dark.mp4

Light-mode videos
-----------------

### git diff

Folding files, side-by-side, color themes, line numbers.

01-diff-light.mp4

### Changing what git diff shows

Context lines, editing the git command, hiding files, whole functions, `gh pr diff`.

02-diff-commands-light.mp4

### git log

Searching, opening a commit, interactive rebase, `git log -p`.

03-log-light.mp4

### Staging and committing

Staging files, hunks and lines; committing and amending.

04-commit-light.mp4

### More features

Help, toggling delta features such as +/- markers, blame, filtering files.

05-features-light.mp4

### Your own views

git commands of your own, opened from keys, with the commit or file under the cursor.

06-views-light.mp4

### Installation and usage

Please see the user manual and `delta --help`.

### Maintainers

-   @dandavison
-   @th1000s

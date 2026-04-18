---
name: emacs-master
description: Use when user says "using emacs-master" or asks to add Emacs functionality, install Emacs packages, or enhance their Emacs configuration - guides package research, selection, installation, and configuration in a literate org-babel Emacs setup
---

# Emacs Master

Interactive workflow for adding functionality to a literate Emacs configuration. Researches packages, presents choices, installs the selection, and offers popular configurations.

## When to Use

- User says "using emacs-master I want emacs to do X"
- User asks to add a capability or package to their Emacs config
- User wants to enhance their Emacs setup with new functionality

## Workflow

```dot
digraph emacs_master {
    rankdir=TB;
    node [shape=box];

    research [label="1. Research packages that solve the need"];
    present [label="2. Present 3-5 options with pros/cons"];
    wait_choice [label="3. Wait for user to choose" shape=diamond];
    install [label="4. Install chosen package in config.org"];
    verify [label="5. Verify config loads without errors"];
    configs [label="6. Present popular configurations"];
    wait_config [label="7. Wait for user to choose configs" shape=diamond];
    apply [label="8. Apply selected configurations"];
    done [label="9. Verify final config loads cleanly"];

    research -> present -> wait_choice -> install -> verify;
    verify -> configs -> wait_config -> apply -> done;
}
```

## Step Details

### 1. Research

- Search for well-known Emacs packages that provide the requested functionality
- Consider: MELPA popularity, active maintenance, Emacs 29+ compatibility, community reputation
- Include built-in options when they exist

### 2. Present Options

Use AskUserQuestion or formatted list with for each package:
- **Name** and one-line description
- **Pros**: strengths, performance, integration, community
- **Cons**: weight, complexity, maintenance status, dependencies
- Note if any is the community consensus/standard choice

**Do NOT install anything yet.** Wait for the user's choice.

### 3. Install

- Read the current `config.org` to find the correct section
- Add the `use-package` declaration in the **appropriate existing section** of `config.org`
- If no section fits, create a new top-level org heading
- Never modify `init.el`
- Run `emacs --batch --load <path-to>/init.el` to verify no errors
- **On failure**: read the error from `*Messages*` output, fix the source block, and re-verify. If the package itself is broken, inform the user and suggest an alternative.

### 4. Present Popular Configurations

After successful install, research and present common configurations for the chosen package:
- List 3-5 popular settings, tweaks, or companion packages
- Explain what each does in one line
- Use AskUserQuestion with multiSelect so user can pick multiple
- **Companion packages** (e.g. `vterm-toggle` for `vterm`) are included here as configuration options — they don't need a separate research/selection cycle

**Do NOT apply configurations without user approval.**

### 5. Apply and Verify

- Add selected configurations to the same source block or a sub-heading in `config.org`
- Run batch verification again
- Report what was installed and configured

## Rules

- All config goes in `config.org`, never in `init.el`
- Use `use-package` for all package declarations
- Always verify with `emacs --batch` after changes
- Present choices and WAIT — never auto-install without user input
- Keep source blocks focused — one concern per block

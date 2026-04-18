# emacs-master

A Claude Code skill for adding and configuring Emacs functionality in a literate Org-based setup.

## What it does

`emacs-master` helps extend an Emacs configuration by guiding the user through a safe workflow:

1. Research packages for the requested capability
2. Present 3–5 good options with pros and cons
3. Wait for the user to choose
4. Install the chosen package into `config.org`
5. Verify the config loads without errors
6. Offer popular configuration options
7. Apply selected tweaks
8. Verify the final config again

The skill is designed for literate Emacs setups where configuration lives in `config.org`, not `init.el`.  [oai_citation:0‡SKILL.md](sediment://file_000000005bf072468b867f760e5c2860)

## When to use

Use this skill when you want Claude Code to help with Emacs configuration tasks such as:

- adding new Emacs functionality
- installing Emacs packages
- improving an existing Emacs setup
- working with a literate Org-babel configuration

It is especially intended for requests like:

- “using emacs-master I want Emacs to do X”
- “add support for X in my Emacs config”
- “install and configure package X in my literate Emacs setup”  [oai_citation:1‡SKILL.md](sediment://file_000000005bf072468b867f760e5c2860)

## Key rules

This skill follows a few strict rules:

- all config changes go into `config.org`
- `init.el` should not be modified
- package declarations should use `use-package`
- Claude must not auto-install before the user chooses
- the config should be batch-verified after changes

These rules help keep the setup clean and predictable.  [oai_citation:2‡SKILL.md](sediment://file_000000005bf072468b867f760e5c2860)

## Example prompts

- `using emacs-master, add good completion UI to my Emacs`
- `using emacs-master, help me install a git interface in Emacs`
- `using emacs-master, add terminal support to my config`
- `using emacs-master, set up note-taking in my literate Emacs config`

## Repo structure

```text
skills/
  emacs-master/
    SKILL.md
   ```


## Installation

Copy the skill into your Claude skills directory:

 ```
 mkdir -p ~/.claude/skills/emacs-master
 cp skills/emacs-master/SKILL.md ~/.claude/skills/emacs-master/SKILL.md
```
## Recommended setup

This skill works best when your Emacs configuration:
- uses a literate config.org
- loads configuration from init.el
- uses use-package
- supports emacs --batch verification
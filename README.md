# Hackrfritz Dotfiles

Konfigurationsdateien für das Fedora 43 Setup "Hackrfritz".

## Inhalt

| Datei | Beschreibung |
|---|---|
| `zsh/.zshrc` | Zsh + Oh My Zsh + Powerlevel10k |
| `nvim/init.lua` | Neovim + lazy.nvim |
| `.gitconfig` | Git-Konfiguration |
| `claude/settings.json` | Claude Code Berechtigungen |

## Installation

```bash
# Zsh
cp zsh/.zshrc ~/.zshrc

# Neovim
mkdir -p ~/.config/nvim
cp nvim/init.lua ~/.config/nvim/init.lua

# Git
cp .gitconfig ~/.gitconfig

# Claude Code
cp claude/settings.json ~/.claude/settings.json
```

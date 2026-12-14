# dotfiles

Personal dotfiles managed with [dotbot](https://github.com/anishathalye/dotbot). Run `./install` from this directory to symlink everything into `$HOME` and `~/.config/`.

## Setup

```bash
git clone --recursive git@github.com:bailey-coding/dotfiles.git ~/src2/github.com/bailey-coding/dotfiles
cd ~/src2/github.com/bailey-coding/dotfiles/src
./install
```

Companion private dotfiles (Booking-internal config, secrets, work-only AGENTS.md) live in [`bailey-coding/private-dotfiles`](https://github.com/bailey-coding/private-dotfiles) — clone alongside this repo.

## What's here

| Path | What | Where it links |
|---|---|---|
| `zsh/` | Zsh config — zinit-based plugin manager, p10k prompt, fzf, zoxide, atuin, eza | `~/.zsh`, `~/.zshrc` |
| `shell/profile` | Login shell env (`PATH`, locale, brew shellenv, etc.) | `~/.profile`, `~/.zprofile` |
| `git/` | Git global config + ignore + attributes | `~/.gitconfig`, `~/.config/git/*` |
| `vim/` | Vim/Neovim config + plugin pack | `~/.vim`, `~/.vimrc`, `~/.config/nvim/init.vim` |
| `kitty/` | Kitty terminal config | `~/.config/kitty/kitty.conf` |
| `karabiner/` | Mac keyboard remapping (caps→backspace, grave/tilde swap) | `~/.config/karabiner/karabiner.json` |
| `zed/` | Zed editor settings | `~/.config/zed/settings.json` |
| `homebrew/Brewfile` | All brew formulae, casks, taps, VSCode extensions, Go installs | (manual `brew bundle install`) |
| `editorconfig` | Editorconfig defaults | `~/.editorconfig` |
| `install.conf.yaml` | dotbot manifest | — |

## Shell stack

Modern Rust-based replacements for traditional Unix tools, all loaded by `~/.zsh/zsh.d/zinit.zsh` and `~/.zshrc`:

```diagram
╭─────────╮  ╭──────╮  ╭────────╮  ╭─────╮
│  zinit  │  │ p10k │  │  fzf   │  │ rg  │  ← plugin mgr / prompt / fuzzy / search
╰────┬────╯  ╰───┬──╯  ╰────┬───╯  ╰──┬──╯
     │           │          │         │
     ▼           ▼          ▼         ▼
╭───────────────────────────────────────────╮
│                  zsh                       │
╰───────────────────────────────────────────╯
     ▲           ▲          ▲         ▲
     │           │          │         │
╭────┴────╮  ╭───┴──╮  ╭────┴───╮  ╭──┴──╮
│  atuin  │  │ eza  │  │ zoxide │  │ bat │  ← history / ls / cd / cat
╰─────────╯  ╰──────╯  ╰────────╯  ╰─────╯
```

## Quarterly review

Every ~3 months, verify these still match reality:

- `homebrew/Brewfile` matches what's actually installed (`brew bundle cleanup --file=homebrew/Brewfile` and `brew bundle check --verbose`).
- `zsh/zsh.d/zinit.zsh` plugins are still maintained (no abandoned repos).
- `karabiner/` remappings are still wanted.


## Credits

Inspired by:

- [@stormf's dotfiles](https://github.com/stormf/dotfiles)
- [@jessfraz's dotfiles](https://github.com/jessfraz/dotfiles)

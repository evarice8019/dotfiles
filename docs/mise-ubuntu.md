# Mise on Ubuntu only

## Goal

- **Ubuntu (including WSL):** CLI tools (fzf, ripgrep, …) come from mise.
- **CachyOS:** no mise. Tools come from pacman, so `cachy-update` keeps everything current.
- **macOS (future):** likely Homebrew, via a `Brewfile`. See [Future: macOS](#future-macos).
- **Problem being fixed:** `mise activate` only changes PATH in interactive shells.
  Other programs don't see mise tools. Examples: herdr custom commands, `sh -c`,
  desktop launchers, and editor subprocesses.
- **Fix:** put mise's shims directory (`~/.local/share/mise/shims`) on PATH
  for the whole session. Use `mise activate` in interactive shells and shims
  everywhere else.

## Status

| # | Change | Status |
|---|--------|--------|
| 1 | `.chezmoiignore`: mise files only on Ubuntu | ✅ Done |
| 2 | `dot_config/environment.d/10-mise.conf` | ✅ Done |
| 3 | `dot_zshenv` | ✅ Done |
| 4 | `mise activate zsh` in `config.zsh.tmpl` | ⏳ Pending: reviewing the file first |
| 5 | `ripgrep` in `dot_config/mise/config.toml` | ⏳ Pending |
| 6 | `chezmoi apply` + log out/in | ⏳ Pending |
| 7 | Verify | ⏳ Pending |

## Done

### 1. `.chezmoiignore`: skip mise files on non-Ubuntu machines

This rule sits inside the existing non-Windows `{{- else }}` branch.
`.chezmoi.osRelease` only exists on Linux, so `.chezmoi.os` is checked first.
The `or` stops early on macOS. WSL Ubuntu counts as `linux`/`ubuntu`.

```
{{- if or (ne .chezmoi.os "linux") (ne .chezmoi.osRelease.id "ubuntu") }}
.config/mise
.config/environment.d
{{- end }}
```

`docs/**` is also ignored, so this file is never copied to `$HOME`.

`config.toml` stays a plain file, not a `.tmpl`, so adding a tool takes two steps:

```sh
mise use -g <tool>@latest
chezmoi re-add ~/.config/mise/config.toml
```

If mise is later installed on CachyOS or macOS for development, it starts with
no global config there, so it won't duplicate pacman or brew tools. Use per-project
`mise.toml` files instead.

### 2. `dot_config/environment.d/10-mise.conf` (Ubuntu only)

```
PATH=${HOME}/.local/share/mise/shims:${PATH}
```

The systemd user manager reads `environment.d` at login. GNOME and KDE pass
it to everything started from the desktop session, including herdr and the
commands it runs. Format is plain `KEY=VALUE`, not shell syntax. See
`man environment.d`. SSH and text-console (TTY) logins don't get it. On WSL it
only works if systemd is enabled (`[boot] systemd=true` in `/etc/wsl.conf`).

### 3. `dot_zshenv`

Zsh reads `.zshenv` for every invocation, including `zsh -c`. This covers zsh
outside the desktop session, such as SSH, and matters if zsh becomes the login
shell. The line checks that the directory exists, so the same file is safe on CachyOS:

```zsh
[[ -d $HOME/.local/share/mise/shims ]] && path=($HOME/.local/share/mise/shims $path)
```

`~/.zshrc` stays in the home directory and keeps sourcing `~/.config/zsh/config.zsh`.

## Pending

### 4. `dot_config/zsh/config.zsh.tmpl`: activate mise in interactive zsh

Add near the top, before the `starship` / `zoxide` init lines:

```zsh
(( $+commands[mise] )) && eval "$(mise activate zsh)"
```

On CachyOS mise isn't installed, so this does nothing. It only affects interactive
zsh, so herdr and other non-interactive cases don't depend on it.

### 5. Add ripgrep to mise

ripgrep isn't installed on the Ubuntu machine at all yet.

```sh
mise use -g ripgrep@latest
chezmoi re-add ~/.config/mise/config.toml
```

### 6. Apply

Before applying, check `chezmoi diff` for changes you didn't expect. At the time
of writing, the repo's `dot_config/nvim/lua/config/options.lua` has a
`vim.opt.statuscolumn = ...` line that the local copy doesn't. If you removed it
on purpose, run `chezmoi re-add ~/.config/nvim/lua/config/options.lua` first.
Otherwise applying adds it back.

```sh
chezmoi diff
chezmoi apply
# log out and back in so environment.d takes effect
```

### 7. Verify

A shell that ran `mise activate` already finds the tools, so test from a clean environment:

```sh
systemctl --user show-environment | grep PATH   # shims dir should be listed
env -i HOME=$HOME PATH=/usr/bin:/bin:$HOME/.local/share/mise/shims sh -c 'command -v fzf rg'
```

Then retry the herdr custom command that uses fzf.

CachyOS: `chezmoi diff` should list nothing under `.config/mise` or
`.config/environment.d`.

## No change needed

- **fish:** `config.fish.tmpl` already wraps `mise activate fish` in
  `if command -q mise`. Fish reads `config.fish` for non-interactive shells
  too, and `activate` sets PATH as soon as it runs, so no `--shims` branch is needed.
- **CachyOS `FZF_BASE=/usr/share/fzf`** in `plugins.zsh.tmpl` is correct for pacman's fzf.

## CachyOS: install the tools the configs use

```sh
sudo pacman -S --needed fzf ripgrep zoxide starship eza bat
```

`fzf --fish` needs fzf ≥ 0.48, and Arch's version is newer than that.

## Optional (Ubuntu)

- Add the shims PATH line to `~/.profile` by hand for bash/sh login shells.
  That file is machine-specific, so it isn't managed by chezmoi.
- `FZF_BASE=/usr/bin` in `plugins.zsh.tmpl` points at apt's fzf, but fzf now
  comes from mise. Try removing it. Recent oh-my-zsh fzf plugins use
  `fzf --zsh` when it's available. Check that the zsh fzf keybindings still work.

## Future: macOS

- Use Homebrew with a `Brewfile` (`brew bundle`) for CLI tools and casks.
  Ignore it on non-macOS. Mise stays Ubuntu-only through the ignore rule above.
- `.chezmoi.osRelease` doesn't exist on macOS. Every template that branches
  on `osRelease.id` (`config.zsh.tmpl`, `plugins.zsh.tmpl`, `aliases.zsh.tmpl`)
  needs a `.chezmoi.os "darwin"` check first, plus Homebrew paths
  (`$(brew --prefix)/share/...` for zsh plugins).
- Fish: add Homebrew to PATH (`eval (/opt/homebrew/bin/brew shellenv)`) if
  the login shell doesn't already do that.

## Notes

- Shims add a few ms per call. Interactive shells skip them because
  `activate` puts the real binaries first.
- If a shim is missing after installing a tool, run `mise reshim`.

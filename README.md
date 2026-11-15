# dotfiles

My personal macOS configuration, written as literate [Org](https://orgmode.org) files.

Each `.org` file explains a config and contains the config itself in source blocks. Tangling a
file writes those blocks into `.files/`, a build directory that mirrors `$HOME` and is not
tracked by git. [GNU Stow](https://www.gnu.org/software/stow/) then symlinks `.files/` into
your home directory.

```
*.org  ──tangle──▶  .files/.config/...  ──stow──▶  ~/.config/...
```

## Contents

| File                         | Tool                                                                    | Tangles to                         |
|------------------------------|-------------------------------------------------------------------------|------------------------------------|
| `emacs/init.org`             | [Emacs](https://www.gnu.org/software/emacs/)                            | `~/.config/emacs/init.el`          |
| `emacs/test/init.org`        | Emacs (a separate config for trying out changes)                        | `~/.config/emacs-test/init.el`     |
| `emacs/emacs-plus/build.org` | [emacs-plus](https://github.com/d12frosted/homebrew-emacs-plus) build   | `~/.config/emacs-plus/build.yml`   |
| `aerospace.org`              | [AeroSpace](https://github.com/nikitabobko/AeroSpace) window manager    | `~/.config/aerospace/aerospace.toml` |
| `ghostty.org`                | [Ghostty](https://ghostty.org) terminal                                 | `~/.config/ghostty/config`         |
| `starship.org`               | [Starship](https://starship.rs) prompt                                  | `~/.config/starship.toml`          |
| `karabiner.org`              | [Karabiner-Elements](https://karabiner-elements.pqrs.org) via [Goku](https://github.com/yqrashawn/GokuRakuJoudo) | `~/.config/karabiner.edn` |

## Requirements

- Emacs, to tangle the Org files
- GNU Stow: `brew install stow`
- Whichever tools from the table above you want to use

Stow refuses to overwrite files that already exist. Move or delete any old configs first.

## Make targets

| Target        | What it does                               |
|---------------|--------------------------------------------|
| `make help`   | List the available targets                 |
| `make stow`   | Symlink `.files/` into `$HOME`             |
| `make unstow` | Remove the symlinks that `make stow` added |

## Notes

- **Karabiner:** run `goku` after tangling to turn `karabiner.edn` into Karabiner's
  `karabiner.json`.
- **emacs-plus:** `build.yml` is read when emacs-plus is installed, so reinstall it to apply
  changes.
- **Emacs test config:** start it with `emacs --init-directory ~/.config/emacs-test`
  (needs Emacs 29 or newer).

## License

[MIT](LICENSE)

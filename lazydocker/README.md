# lazydocker

Catppuccin Mocha theme for lazydocker (`config.yml`), matching `../lazygit`.

## Install

lazydocker reads `~/.config/lazydocker/config.yml`. `~/.config/lazydocker` is a symlink to this
folder, created by `setup/hardware.sh` (see
[setup/README.md](../setup/README.md#links-das-configs)). By hand:

```sh
ln -s ~/dotfiles/lazydocker ~/.config/lazydocker
```

Without this link lazydocker falls back to its default theme, where the
selected line background is ANSI `blue` (kitty `color4` = `#89b4fa`), which
makes the highlighted text hard to read. The theme here sets
`selectedLineBgColor` to `#313244`.

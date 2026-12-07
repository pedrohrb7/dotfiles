# lazygit

Catppuccin Mocha theme for lazygit (`config.yml`).

## Install

lazygit reads `~/.config/lazygit/config.yml`. `~/.config/lazygit` is a symlink to this
folder, created by `setup/hardware.sh` (see
[setup/README.md](../setup/README.md#links-das-configs)). By hand:

```sh
ln -s ~/dotfiles/lazygit ~/.config/lazygit
```

Without this link lazygit falls back to its default theme, where the selected
line background is ANSI `blue` (kitty `color4` = `#89b4fa`), which makes the
highlighted text hard to read. The theme here sets `selectedLineBgColor` to
`#313244`.

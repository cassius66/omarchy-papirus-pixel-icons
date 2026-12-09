# Papirus-Pixel for Omarchy

Unofficial. Papirus icons redrawn as 24 by 24 pixel art in the 16 colors of [Sweetie 16](https://lospec.com/palette-list/sweetie-16), as an Omarchy icon set.

![The Omarchy app launcher with Papirus-Pixel icons](screenshot.png)

## Setup

```bash
omarchy icons install https://github.com/cassius66/omarchy-papirus-pixel-icons
```

The set applies at once. Appearance, then Icons, switches between it and the other sets. `omarchy icons update` gets new versions.

### Every App, Folder and File Type

Optional. The set covers the apps Omarchy installs or offers. The full theme covers every app Papirus draws, and folders and file types inside apps. It is drawn for dark backgrounds.

```bash
omarchy pkg add papirus-icon-theme
rm -rf ~/.local/share/icons/Papirus-Pixel
cp -rs ~/.config/omarchy/icons/papirus-pixel/Papirus-Pixel ~/.local/share/icons/
omarchy hook install theme-set ~/.config/omarchy/icons/papirus-pixel/pixel/papirus-pixel-theme-set
bash ~/.config/omarchy/hooks/theme-set.d/papirus-pixel-theme-set
```

Omarchy sets the icon theme back to Adwaita on every theme switch. The hook sets it to Papirus-Pixel again. Run the `rm` and `cp` lines again after an update.

To remove it:

```bash
rm -f ~/.config/omarchy/hooks/theme-set.d/papirus-pixel-theme-set
rm -rf ~/.local/share/icons/Papirus-Pixel
omarchy-theme-set-gnome && omarchy-theme-set-qt
```

## License

Drawn from [Papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) by the Papirus Development Team, which builds on Paper by Sam Hewitt. `pixel/` holds the generator and the pinned Papirus version. Report problems with the pixel icons here, not to Papirus.

Every logo belongs to its trademark holder. NOTICE says how to ask for an icon to be removed.

GPL-3.0, as Papirus. See LICENSE, AUTHORS and NOTICE.

The icons keep their own 16 colors and do not follow the Omarchy theme.

# Papirus-Pixel for Omarchy

Unofficial. Papirus icons redrawn as 24 by 24 pixel art in the 16 colors of [Sweetie 16](https://lospec.com/palette-list/sweetie-16), as an Omarchy icon set. The icons keep their own colors and do not follow the Omarchy theme.

![The Omarchy app launcher with Papirus-Pixel icons](screenshot.png)

## Use

```bash
omarchy icons install https://github.com/cassius66/omarchy-papirus-pixel-icons
```

The set applies at once. Appearance, then Icons, switches sets. `omarchy icons update` gets new versions.

The set covers the apps Omarchy installs or offers. For every app Papirus draws, and folders and file types inside apps, drawn for dark backgrounds:

```bash
omarchy pkg add papirus-icon-theme
rm -rf ~/.local/share/icons/Papirus-Pixel
cp -rs ~/.config/omarchy/icons/papirus-pixel/Papirus-Pixel ~/.local/share/icons/
omarchy hook install theme-set ~/.config/omarchy/icons/papirus-pixel/pixel/papirus-pixel-theme-set
bash ~/.config/omarchy/hooks/theme-set.d/papirus-pixel-theme-set
```

The hook sets the icon theme back to Papirus-Pixel after each theme switch. Run the `rm` and `cp` lines again after an update. To remove it:

```bash
rm -f ~/.config/omarchy/hooks/theme-set.d/papirus-pixel-theme-set
rm -rf ~/.local/share/icons/Papirus-Pixel
omarchy-theme-set-gnome && omarchy-theme-set-qt
```

## License

GPL-3.0, as [Papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) by the Papirus Development Team, which builds on Paper by Sam Hewitt. See LICENSE, AUTHORS and NOTICE; NOTICE says how to ask for an icon to be removed. `pixel/` holds the generator and the pinned Papirus version. Report problems with the pixel icons here, not to Papirus.

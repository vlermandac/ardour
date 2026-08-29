<h3 align="center">
  <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/logos/exports/1544x1544_circle.png" width="100" alt="Catppuccin logo"/><br/>
  <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0" alt=""/>
  Catppuccin for <a href="https://github.com/Ardour/ardour">Ardour</a>
  <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/misc/transparent.png" height="30" width="0" alt=""/>
</h3>

<p align="center">
  <a href="https://github.com/vlermandac/ardour/stargazers"><img src="https://img.shields.io/github/stars/vlermandac/ardour?colorA=363a4f&colorB=b7bdf8&style=for-the-badge" alt="GitHub stars"></a>
  <a href="https://github.com/vlermandac/ardour/issues"><img src="https://img.shields.io/github/issues/vlermandac/ardour?colorA=363a4f&colorB=f5a97f&style=for-the-badge" alt="GitHub issues"></a>
  <a href="https://github.com/vlermandac/ardour/contributors"><img src="https://img.shields.io/github/contributors/vlermandac/ardour?colorA=363a4f&colorB=a6da95&style=for-the-badge" alt="GitHub contributors"></a>
</p>

<p align="center">
  <img src="assets/preview.webp" alt="Preview of the four Catppuccin themes for Ardour"/>
</p>

## Previews

<details>
<summary>🌻 Latte</summary>
<img src="assets/latte.webp" alt="Catppuccin Latte in Ardour"/>
</details>

<details>
<summary>🪴 Frappé</summary>
<img src="assets/frappe.webp" alt="Catppuccin Frappé in Ardour"/>
</details>

<details>
<summary>🌺 Macchiato</summary>
<img src="assets/macchiato.webp" alt="Catppuccin Macchiato in Ardour"/>
</details>

<details>
<summary>🌿 Mocha</summary>
<img src="assets/mocha.webp" alt="Catppuccin Mocha in Ardour"/>
</details>

## Installation

These themes target Ardour 9.8.

1. Download the desired theme:
   - [Latte](https://raw.githubusercontent.com/vlermandac/ardour/main/catppuccin_latte-ardour.colors)
   - [Frappé](https://raw.githubusercontent.com/vlermandac/ardour/main/catppuccin_frappe-ardour.colors)
   - [Macchiato](https://raw.githubusercontent.com/vlermandac/ardour/main/catppuccin_macchiato-ardour.colors)
   - [Mocha](https://raw.githubusercontent.com/vlermandac/ardour/main/catppuccin_mocha-ardour.colors)
2. Copy the `.colors` file into the appropriate user theme directory:
   - Linux (native): `${XDG_CONFIG_HOME:-$HOME/.config}/ardour9/themes/`
   - macOS: `~/Library/Preferences/Ardour9/themes/`
   - Windows: `%LOCALAPPDATA%\Ardour9\themes\`
3. Open Ardour and go to **Preferences → Appearance → Colors**.
4. Select the theme from the **Color Theme** list.

## FAQ

### What is the `legacy` directory?

The [`legacy/ardour8/`](legacy/ardour8/) directory contains the Ardour 8 version
of this port and its screenshots.

### I installed the Flatpak version. Where do I put the theme?

For the [Flathub build](https://flathub.org/apps/org.ardour.Ardour), use:

```text
~/.var/app/org.ardour.Ardour/config/ardour9/themes/
```

### Can I change an individual interface color?

Yes, under **Preferences → Appearance → Colors → Items**.

### Why do tracks from an existing project keep their old colors?

Ardour stores track colors in each session. Existing colors can be reassigned
with the track color picker.

## Development

The four current theme files are generated from
[`themes/ardour.tera`](themes/ardour.tera) with
[Catppuccin Whiskers](https://whiskers.catppuccin.com/).

Generate the themes:

```bash
whiskers themes/ardour.tera
```

Check that the generated files are current:

```bash
whiskers themes/ardour.tera --check
```

## Thanks to

- [vlermandac](https://github.com/vlermandac)

<p align="center">
  <img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" alt="Catppuccin footer"/>
</p>

<p align="center">
  Copyright &copy; 2021-present <a href="https://github.com/catppuccin">Catppuccin Org</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8" alt="MIT license"/></a>
</p>

<div align="center">
<h1>Green Night Theme for Ghostty</h1>

[![Version](https://img.shields.io/github/v/tag/enBonnet/green-night-theme-ghostty?color=4BEA9A&style=for-the-badge&label=Version)](https://github.com/enBonnet/green-night-theme-ghostty)
[![License](https://img.shields.io/github/license/enBonnet/green-night-theme-ghostty?color=C4B5FF&style=for-the-badge)](LICENSE)

<img src="https://raw.githubusercontent.com/enBonnet/green-night-theme-vscode/main/images/icon-gif.gif" alt="Green Night Theme" width="300">
</div>

## Table of Contents

- [About](#about)
- [Preview](#preview)
- [Installation](#installation)
- [Color Palette](#color-palette)
- [Related Projects](#related-projects)
- [Credits](#credits)
- [License](#license)

## About

Green Night Theme for [Ghostty](https://ghostty.org/) — a vibrant, greenish dark terminal theme based on the [Green Night Theme for VS Code](https://github.com/enBonnet/green-night-theme-vscode). Designed for long coding sessions with carefully balanced greens, mints, and sages.

## Preview

| Normal Colors | | |
|------|-------|-----|
| Black | Red | Green |
| Yellow | Blue | Magenta |
| Cyan | White | |

## Installation

Copy the `green-night` file to your Ghostty themes directory:

```bash
mkdir -p ~/.config/ghostty/themes
cp green-night ~/.config/ghostty/themes/
```

Then add the following to your Ghostty configuration (`~/.config/ghostty/config`):

```ini
theme = green-night
```

Or include it directly inline by sourcing the file:

```ini
config-file = ~/.config/ghostty/themes/green-night
```

## Color Palette

| Role | Color | Hex | Preview |
|------|-------|-----|---------|
| Background | Neutral dark gray | `#171C19` | ![#171C19](https://placehold.co/20x20/171C19/171C19) |
| Foreground | Bright Greenish-White | `#FAFFFB` | ![#FAFFFB](https://placehold.co/20x20/FAFFFB/FAFFFB) |
| Cursor | Bright Green | `#4BEA9A` | ![#4BEA9A](https://placehold.co/20x20/4BEA9A/4BEA9A) |
| Selection BG | Neutral selection | `#2D3831` | ![#2D3831](https://placehold.co/20x20/2D3831/2D3831) |
| Selection FG | Bright Greenish-White | `#FAFFFB` | ![#FAFFFB](https://placehold.co/20x20/FAFFFB/FAFFFB) |

### ANSI Terminal Colors

| ANSI | Name | Normal | Bright |
|------|------|--------|--------|
| 0/8 | Black | `#2D332F` | `#7FC99B` |
| 1/9 | Red | `#FF7A72` | `#FF9A92` |
| 2/10 | Green | `#4BEA9A` | `#6DFFC9` |
| 3/11 | Yellow | `#FFF06A` | `#FFF58F` |
| 4/12 | Blue | `#C4B5FF` | `#D5CAFF` |
| 5/13 | Magenta | `#FF8DB5` | `#FFA9C8` |
| 6/14 | Cyan | `#5FFFC0` | `#8BFFE2` |
| 7/15 | White | `#FAFFFB` | `#FFFFFF` |

## Related Projects

- [Green Night Theme for VS Code](https://github.com/enBonnet/green-night-theme-vscode) — The original Visual Studio Code theme

## Credits

- Based on the [Green Night Theme for VS Code](https://github.com/enBonnet/green-night-theme-vscode) by [Ender Bonnet](https://enbonnet.com)
- Inspired by the green color palette

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made with 💚 by <a href="https://enbonnet.com">Ender Bonnet</a>
</div>

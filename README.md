# Proton Docs Catppuccin Userstyle

An unofficial, independent adaptation of the [Catppuccin Proton userstyle](https://github.com/catppuccin/userstyles/tree/main/styles/proton), with added support for Proton Docs and its editor iframe.

## Features

- Catppuccin palettes for Proton Account, Mail, Drive, Calendar, Lumo and Docs.
- Configurable light and dark flavors and accent color (Mauve by default).
- Docs UI and editor styling, designed to coexist with [Proton Docs A4](https://github.com/Nekrux/Proton-Docs-A4) without replacing its page-background gradient.
- Screen-only styling for the added Docs rules; explicitly formatted text colors are preserved.

## Installation

1. Install the [Stylus](https://github.com/openstyles/stylus) browser extension.
2. Open the [UserCSS source](https://raw.githubusercontent.com/Nekrux/Proton-Docs-Catpuccin-Userstyle/main/proton-catppuccin-docs.user.less).
3. If Stylus presents the installation page, choose **Install style**. Otherwise, copy the complete raw source into Stylus using **Write new style as UserCSS** (not the ordinary CSS editor), then save.
4. Choose your preferred light/dark flavors and accent in Stylus. Disable the original Proton Catppuccin style if it is also active, to avoid overlapping rules.

The style uses the LESS preprocessor and imports the original Catppuccin LESS library. The local adaptation has no automatic update URL; check this repository for updates.

## Compatibility and limitations

This is a local visual customization, not an official Proton feature. The A4 pagination and [line-spacing userscript](https://github.com/Nekrux/Proton-Docs-Interlinea) are separate projects. Proton may change its page structure; the appearance and print/PDF behavior should be checked independently after updates. The theme does not modify the document's saved content.

## Version history

- **2026.08.16 (upstream baseline):** unmodified Catppuccin Proton userstyle.
- **1.0.0 (local adaptation):** added Proton Docs and editor support, with A4 compatibility.

## Credits and license

Original style by the [Catppuccin community](https://github.com/catppuccin/userstyles), copyright © 2021 Catppuccin. Independent adaptation. Distributed under the [MIT license](LICENSE). Not affiliated with Proton or the Catppuccin project.

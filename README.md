# Lukin

Application-independent reference for the Lukin color scheme.

## Attribution

Credit for the original [Lukin Theme for VS Code](https://marketplace.visualstudio.com/items?itemName=lukinco.lukin-vscode-theme)
goes to **Lukin Co.**, published as `lukinco`.

- [Original source repository](https://github.com/lukinco/lukin-vscode-theme)
- [Original theme file](https://github.com/lukinco/lukin-vscode-theme/blob/master/themes/lukin-color-theme.json)
- [Original MIT license](https://github.com/lukinco/lukin-vscode-theme/blob/master/license.md)

Copyright (c) 2020 Lukin Co.

This is a personal palette reference and collection of application adaptations,
not an official Lukin Co. release. Application-specific styling and derived diff
background tints are local adaptations. Retain the upstream copyright and MIT
license notice with any copied upstream theme material.

## Canonical palette

[palette.json](palette.json) contains every named color, the sRGB color space,
and the ordered 16-color ANSI mapping. 
When porting, use `colors` for named values and `ansi` for apps that need the
16 terminal colors in order. Resolve each ANSI name through `colors`.

## Color roles

- `background` and `foreground`: main canvas and text.
- `panel`, `cursorline`, and `selection`: panels and highlighted rows.
- `comment` and `gray`: subdued text, guides, and line numbers.
- `blue`, `cyan`, and `bright_cyan`: headings, borders, and folder accents.
- `red` and `green`: removals/errors and additions/success.
- `orange`: changes and warnings.
- `mint`: staged changes and secondary success accents.
- `purple` and `bright_purple`: conflicts and hunk headings.
- Other named accents remain available for syntax highlighting and future ports.


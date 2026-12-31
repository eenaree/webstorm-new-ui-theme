# WebStorm New UI Theme

This theme has been designed with color schemes similar to [WebStorm New UI](https://www.jetbrains.com/help/webstorm/new-ui.html).

The syntax highlighting follows the color palette of the WebStorm New UI, but there are some parts that purposely differentiate themselves from the WebStorm theme.

For example, I've applied italic styles to built-in objects, types and interfaces, making it easier to distinguish when writing code. There are more things besides this. Also, The syntax highlighting method between the dark theme and the light theme is slightly different.

## Preview

### Islands (Modern UI)

> Requires `"workbench.experimental.modernUI": true` in `settings.json`.

|                                                      Islands Light                                                      |                                                      Islands Dark                                                      |                                                         Islands New Darcula                                                         |
| :---------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------: |
| ![Islands Light](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_islands-light.png) | ![Islands Light](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_islands-dark.png) | ![Islands New Darcula](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_islands-new-darcula.png) |

### New

|                                                    New Light                                                    |                                                            New Light with Dark Header                                                            |                                                   New Dark                                                    |                                                     New Darcula                                                     |
| :-------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------------: |
| ![New Light](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_new-light.png) | ![New Light with Dark Header](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_new-light-with-darkHeader.png) | ![New Dark](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_new-dark.png) | ![New Darcula](https://raw.githubusercontent.com/eenaree/webstorm-new-ui-theme/main/images/preview_new-darcula.png) |

## Installation

1. Open **Extensions** in VSCode's sidebar. (or From Command Palette (**Ctrl+Shift+P**), `View: Show Extensions`)
2. Search for `WebStorm New UI Theme`.
3. Click **Install** to install it.
4. From Command Palette (**Ctrl+Shift+P**), select `Preferences: Color Theme` and select a theme you want.
   - `Webstorm Islands Light`
   - `Webstorm Islands Dark`
   - `Webstorm Islands New Darcula`
   - `Webstorm New Light`
   - `Webstorm New Light with Dark Header`
   - `Webstorm New Dark`
   - `Webstorm New Darcula`

## Supported Languages

- JavaScript
- TypeScript
- HTML
- CSS, SCSS
- Markdown
- JSON

## Recommended Editor Settings

```json
"editor.fontFamily": "'Jetbrains Mono'",
"editor.inlayHints.fontSize": 12,
"editor.inlayHints.padding": true,
"editor.bracketPairColorization.enabled": false,
"editor.guides.bracketPairs": "active",
"color-highlight.markRuler": false,
"editor.scrollbar.verticalScrollbarSize": 8,
"editor.scrollbar.horizontalScrollbarSize": 8,
```

- Changing the color of the indented space uses [Indent Spectra](https://marketplace.visualstudio.com/items?itemName=dcog989.indent-spectra) extension.

```json
"indentSpectra.colorPreset": "custom",
"indentSpectra.colors": [
   "rgba(186, 193, 230, 0.09)",
   "rgba(161, 230, 205, 0.09)",
   "rgba(218, 236, 193, 0.09)",
   "rgba(255, 211, 180, 0.09)",
   "rgba(255, 168, 161, 0.09)",
   "rgba(255, 130, 136, 0.09)",
],
```

## Resources

- [WebStorm Darcula Theme](https://marketplace.visualstudio.com/items?itemName=imekachi.webstorm-darcula)
- [Int UI Theme](https://marketplace.visualstudio.com/items?itemName=baran-wang.vscode-theme-jetbrains-new-ui)

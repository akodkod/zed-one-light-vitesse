# One Light Vitesse

A light theme for [Zed](https://zed.dev) combining One Light’s interface with Vitesse’s syntax palette.

Based on One Light from Zed 1.30.2, with colors from Vitesse Creamy and Vitesse Refined Light.

- Vitesse syntax and rainbow bracket colors
- Soft gray selection backgrounds
- Green matching-occurrence highlights with increased opacity for readability
- No outline around the focused explorer item

## Install

Clone this repository and copy the theme into Zed’s themes directory:

```sh
git clone https://github.com/akodkod/zed-one-light-vitesse.git
mkdir -p ~/.config/zed/themes
cp zed-one-light-vitesse/themes/one-light-vitesse.json ~/.config/zed/themes/
```

Open Zed’s command palette, run `theme selector: toggle`, and select **One Light Vitesse**.

To use the bracket palette, enable `"colorize_brackets": true` in Zed’s settings.

## Credits

- [One Light](https://github.com/zed-industries/zed/tree/v1.30.2/assets/themes/one), distributed by Zed; original theme copyright GitHub Inc.
- [Vitesse](https://github.com/antfu/vscode-theme-vitesse), by Anthony Fu.
- Vitesse Creamy and Vitesse Refined Light for the adapted Zed palette.

Released under the MIT License. See [LICENSE](LICENSE).

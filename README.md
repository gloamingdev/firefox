# gloaming for Firefox

The gloaming color theme for [Firefox](https://www.firefox.com), as a static theme add-on for each variant, dark and light.

[About the palette and the other ports](https://github.com/gloamingdev/palette)

The tab strip follows VS Code's tab bar: inactive tabs on the sidebar color, the selected tab in the editor color under an accent line.

If you use [Zen Browser](https://zen-browser.app), use [gloaming for Zen](https://github.com/gloamingdev/zen) instead.

## Themes

| Theme | Folder |
|---|---|
| Gloaming Dawn | [`themes/gloaming-dawn`](themes/gloaming-dawn) |
| Gloaming Dawn Light | [`themes/gloaming-dawn-light`](themes/gloaming-dawn-light) |
| Gloaming Rainbow | [`themes/gloaming-rainbow`](themes/gloaming-rainbow) |
| Gloaming Rainbow Light | [`themes/gloaming-rainbow-light`](themes/gloaming-rainbow-light) |
| Gloaming Entropy | [`themes/gloaming-entropy`](themes/gloaming-entropy) |
| Gloaming Entropy Light | [`themes/gloaming-entropy-light`](themes/gloaming-entropy-light) |

Firefox themes can't switch with the system appearance, so pick one, or install two and switch between them in **Settings → Extensions & Themes**.

## Installation

Release Firefox only installs signed add-ons for good. The themes aren't on addons.mozilla.org yet, so load one from this repository:

1. Clone the repository:

   ```sh
   git clone https://github.com/gloamingdev/firefox gloaming-firefox
   ```

2. Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and pick `themes/gloaming-dawn/manifest.json`.

A temporary add-on lasts until Firefox restarts. To keep it, sign it on addons.mozilla.org as an unlisted add-on, or use Firefox Developer Edition or Nightly with `xpinstall.signatures.required` set to false and install a zip of the folder:

```sh
cd themes/gloaming-dawn && zip ../../gloaming-dawn.xpi manifest.json
```

Every file in `themes/` is generated from [gloamingdev/palette](https://github.com/gloamingdev/palette). Don't edit them by hand.

## Credits

The colors come from [vscode-rust-themes](https://github.com/dekirisu/vscode-rust-themes) by Dekirisu, released under the MIT license.

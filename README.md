# LYTE Theme Template

A starting point for a [LYTE](https://lytecore.app) theme for Steam. It has a stylesheet for each of the 15 Steam windows, four options and its own start images.

Select **Use this template** on GitHub or copy this folder.

## Files

- `lyte.catalog.json`: name, description, version, license, tags and preview image for the catalog.
- `lyte.theme.json`: which stylesheet goes into which Steam window, the options and the start images.
- `styles/`: one stylesheet per window, plus `compact.css` and `elevated.css` for two of the options.
- `assets/`: placeholders for the preview and the start images.

## Try it in Steam

1. Open **Steam Settings -> LYTE -> Help** and turn on **Developer mode**.
2. Open **LYTE -> Themes**, select **Import folder** and choose this folder.
3. Edit a file, then select **Reload** on the theme.

To look up class names, start Steam with `-cef-enable-debugging` and open `http://localhost:8080` in a browser. Write them as `.steam-ClassName` in your selectors. Restart Steam normally afterwards.

## Before you publish

1. Replace `assets/preview.png` with a screenshot of your theme. The catalog does not accept the placeholder.
2. Set your name, description, version, license and tags in `lyte.catalog.json`.
3. Replace `LICENSE` with the text of your own license. The template itself is under the MIT license.
4. Replace the start images, or delete both files and the `startup` block in `lyte.theme.json`. The sizes are in [`assets/README.md`](assets/README.md).

The [theme quickstart](https://docs.lytecore.app/themes/quickstart/) explains each step.

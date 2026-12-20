# Liquid Glass theme for SOGo

A "liquid glass" theme for the SOGo web interface: frosted glass panels on a soft
colour field, rounded tiles and calm blue accents. It covers the login page, mail
(list, message view, attachments, compose), contacts, calendar (views, appointment
editor and dialogs), preferences and all menus, drop-downs and dialogs, with small
adjustments for phones.

It is a single file, `custom_theme.js`, loaded through the existing
`SOGoUIAdditionalJSFiles` setting. No SOGo file is modified.

## Choosing a theme

After installing, each user can pick a theme in **Preferences > General > Theme**:

| Option | Result |
| --- | --- |
| Liquid Glass Light | light glass theme (default) |
| Liquid Glass Dark | dark glass theme |
| Original Theme | the unmodified SOGo theme |
| Automatic | follows the light/dark setting of the device |

The choice is stored per browser in `localStorage` (key `pdb-theme`). The default for
users who have not chosen is set by `var PDB_DEFAULT_THEME='light';` near the top of
the file (`dark`, `light`, `original` or `auto`).

## Install

1. Copy `custom_theme.js` to the SOGo web resources, for example
   `/usr/lib/GNUstep/SOGo/WebServerResources/js/custom_theme.js`
   (the path differs per distribution and packaging).
2. Add to `sogo.conf`:

   ```
   SOGoUIAdditionalJSFiles = (js/custom_theme.js);
   ```

3. Restart SOGo and reload the browser with Ctrl+F5.

A package update may replace the web resources; copy the file again afterwards.
For a NethServer 8 SOGo module an installer that survives module updates is available at
https://github.com/MadPatrick/ns8-sogo-liquid-glass.

## Notes

- The theme switches off the precompiled `css/theme-default.css` and generates the
  Angular Material theme at runtime, then adds its own CSS in `<style id="pdb-...">`
  blocks (Light is derived from the same blocks at runtime).
- The script does not use `eval()`, `new Function()` or inline event handlers, so it
  also works with `SOGoContentSecurityPolicy = enforce`. The PDF and image
  attachment preview uses `blob:` URLs for its frame.
- Tested with SOGo 5.12 in Chrome, desktop and phone width.

## License

MIT, see `LICENSE`. Note that SOGo itself is licensed under GPL/LGPL.

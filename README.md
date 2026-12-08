# Spoon & Compass

A cozy merge-and-serve game about a café in a hot-air balloon touring the world's kitchens. Tap pantries, merge matching foods into better dishes, serve orders, and collect a postcard from every city. No ads, nothing to buy.

## Play on an iPad

1. Open the GitHub Pages link in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Launch it from the home-screen icon (that copy keeps its own save and works offline).

Progress lives on the device. Settings has a backup code: copy it now and then, and paste it into **Restore from a code** to move a trip to another device.

## Making changes

Everything is in `index.html`. The `PERSONAL` block at the top of the script holds the player name, the postcard signature and one note per city; the `T` block holds the tuning (energy refill, rare snack odds, upgrade costs). This repository is public, so anything written there is public too.

If you change `sw.js`, `manifest.webmanifest` or the icons, bump `CACHE` in `sw.js` so installed copies refresh them. Changes to `index.html` reach installed copies on their next online launch.

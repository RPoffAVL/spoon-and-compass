# Spoon & Compass

A cozy merge-and-serve game about a café in a hot-air balloon touring the world's kitchens. Tap pantries, merge matching foods into better dishes, serve orders, and collect a postcard from every city. No ads, nothing to buy.

## Play on an iPad

1. Open the GitHub Pages link in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Launch it from the home-screen icon (that copy keeps its own save and works offline).

A soft lullaby plays after the first touch (Settings has Music on/off and a volume slider). It fades away by itself after a minute without a touch, before a two-minute auto-lock, and any touch brings it back. iPadOS stops web-app sound once the screen locks.

Progress lives on the device. Settings has a backup code: copy it now and then, and paste it into **Restore from a code** to move a trip to another device.

## Making changes

Everything is in `index.html`. The `PERSONAL` block at the top of the script holds the player name, the postcard signature and one note per city; the `T` block holds the tuning (energy refill, rare snack odds, upgrade costs), and `LULLABY` holds the music as MIDI note numbers (tempo, chords, melody). This repository is public, so anything written there is public too.

If you change `sw.js`, `manifest.webmanifest` or the icons, bump `CACHE` in `sw.js` so installed copies refresh them. Changes to `index.html` reach installed copies on their next online launch.

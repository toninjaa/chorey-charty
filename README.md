# Chorey Charty

A weekly chore chart (Monday to Friday) for the iPad Home Screen, kept by Dusty the dust bunny.

- One chart per person: tap **+ Add person** and type a name.
- Each chart has its own background color, sticker shape (stars, hearts, flowers, paws and more) and sticker color under **Colors & stickers**.
- Chores can have a checklist: "Tidy bedroom" can hold 5 steps, and the day earns a sticker once every step is ticked.
- Add chore rows with **+ Add chore** or the row at the bottom of the chart.
- Fireworks when the last chore of a day is done.
- Works offline. Saved on the device in local storage.
- **Copy all** copies every chart as text (paste it into Notes); **Back up file** saves the same thing as a file; **Restore** brings either one back, on this iPad or another.

## Install on an iPad

1. Open the site in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Open it from the Home Screen icon from then on. The Home Screen app keeps its own storage, separate from Safari's.

## Files

Plain HTML, CSS and JavaScript with no build step: `index.html`, `manifest.webmanifest`, `sw.js` (offline cache) and `icons/`. When you change any file, bump `CACHE` in `sw.js` so installed copies pick up the update.

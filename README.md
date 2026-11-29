# Sharp Marks

A tiny "one emoji per day" tracker for the Sharp family. It runs as a home-screen
web app (PWA) on both iPhone and Android: no app store, no login, works offline.
Each phone keeps its own data on the device; nothing you log is stored in this repository.

**Live at: https://willwsharp.github.io/sharp-marks/**

It's served by GitHub Pages from the `main` branch of this repository.

## Install it on each phone

**iPhone (Safari):** open the link → tap the Share button → **Add to Home Screen** → Add.

**Android (Chrome):** open the link → tap ⋮ → **Add to Home screen** (or **Install app**).

Open it from the home-screen icon from then on. It works offline.

## Using it

- **＋ New** creates a tracker. Pick an idea (Ate out 🏠/🍔, Morning walk 🚶‍♀️/🛋️, …) or make your own with any emojis.
- Tap a day to set its emoji. Tap ＋ (or ✏️ Edit emojis) in the picker to add or remove emojis. Pick from the built-in list, or search with plain words like "taco", "walk" or "friends"; you never need to know an emoji's name. You can still paste any emoji from your keyboard too. Removing an emoji never erases days you already logged with it.
- Turn on **Allow more than one emoji per day** (in ⚙️) to stack emojis, e.g. 🍔 + 🧑‍🤝‍🧑 for eating out with friends. The "Ate out" idea has this on already.
- Each day has a **Note** box. Days with a note get a small dot, and every note for the month is listed under the calendar. Tap one to open that day.
- Swipe left and right, or use ‹ ›, to change months. **Year** shows the whole year at a glance; tap a month to jump to it.
- The totals under the calendar show how each emoji did, as a share of the days you logged.
- ⚙️ lets you rename a tracker, change its emojis, reorder it, delete it, and **Export/Import backup**. Export a backup now and then, especially before switching phones.

## Updating the app later

Commit and push changes to `main`; GitHub Pages republishes in about a minute. Phones pick up the new version
the next time the app is opened online (sometimes it takes a second launch).
If you change `sw.js`, bump the version in `CACHE = 'sharp-marks-v1'` so the cache refreshes.

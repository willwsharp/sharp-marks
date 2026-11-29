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

## How it works

Sharp Marks is a plain web page with no server, build step, framework or accounts.
GitHub Pages hosts the files, and everything else happens on the phone.

### The files

| File | What it does |
| --- | --- |
| `index.html` | The whole app: page layout, styles and JavaScript in one file. |
| `manifest.webmanifest` | Tells phones the app's name, icon and colors, and to open it full-screen without browser bars when it's launched from the home screen. |
| `sw.js` | The service worker, which makes the app work offline (see below). |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen icons for Android and iPhone. |

### Where your data lives

Everything you log is saved in the browser's **localStorage** on that phone, under the key
`sharpMarks.v1`. Nothing is sent anywhere, so each phone has its own separate trackers.
(Early versions used the key `dayTracker.v1`. On launch the app moves any data from that key
to the new one, without ever overwriting data that's already under the new key.)
The app also asks the browser to treat the storage as persistent, so it isn't cleared to free up space.
Home-screen apps on iPhone aren't subject to Safari's usual 7-day data clean-up.

The saved data is one small JSON object:

```json
{
  "trackers": [
    { "id": "tmx1dp7pg", "name": "Ate out", "emojis": ["🏠", "🍔", "🧑‍🤝‍🧑"], "multi": true }
  ],
  "entries": {
    "tmx1dp7pg": { "2026-11-28": ["🍔", "🧑‍🤝‍🧑"], "2026-11-29": "🏠" }
  },
  "notes": {
    "tmx1dp7pg": { "2026-11-28": "Tacos with friends" }
  },
  "activeId": "tmx1dp7pg"
}
```

- **trackers**: each tracker's name and its emoji choices. `multi` means a day can hold more than one emoji.
- **entries**: for each tracker, a date mapped to the emoji for that day, or to a list of emojis on multi trackers.
- **notes**: for each tracker, a date mapped to that day's note.

Dates are local calendar dates (`YYYY-MM-DD`), so a day is always the day on your phone's clock.

**Export backup** saves this same JSON as a file, using the share sheet on phones.
**Import backup** merges a file back in: trackers with the same id are updated,
and days in the file overwrite matching days.

### Offline support

When the app first loads over HTTPS, `sw.js` saves every app file in the browser's cache.
After that, the app opens from the cache straight away, even with no signal.
In the background it checks GitHub for newer files and stores them for the next launch.
That's why an update can take a second launch to appear.
Changing the `CACHE` name in `sw.js` clears the old cache completely.

### The screens

- **Month view** draws the calendar from the dates in `entries`.
  The totals count each emoji over days up to today, as a share of the days you logged.
- **Year view** shows all 12 months, with the first emoji of each day.
- **Day picker**: on one-emoji trackers, tapping an emoji sets it and closes the picker.
  On multi trackers, tapping turns an emoji on or off, and they're always kept in the tracker's order.
  Notes save when the picker closes.
- **Emoji picker**: a built-in list of about 230 emojis in categories. Each one has a few plain-word
  keywords, so searching "taco" or "friends" finds it. Typing or pasting a real emoji also works.

## Updating the app later

Commit and push changes to `main`; GitHub Pages republishes in about a minute. Phones pick up the new version
the next time the app is opened online (sometimes it takes a second launch).
If you change `sw.js`, bump the version in `CACHE = 'sharp-marks-v2'` so the cache refreshes.

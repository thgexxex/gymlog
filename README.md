# Gym Log: install on an Android phone

Gym Log is a web app. Once it is on GitHub Pages and installed from Chrome, it gets its own home-screen icon, opens full-screen like a normal app and also works offline.

Your app address: `https://thgexxex.github.io/gymlog/gym-log.html` (the short address `https://thgexxex.github.io/gymlog/` forwards to it)

## Files in this repository

| File | What it is |
|---|---|
| `gym-log.html` | The app itself |
| `manifest.json` | Tells Android the app name, icon and colors |
| `sw.js` | Lets the app open offline |
| `index.html` | Forwards `https://thgexxex.github.io/gymlog/` to the app |
| `icon-192.png`, `icon-512.png` | The app icon (dumbbell) |
| `README.md` | This guide (optional) |

File names are case-sensitive. Keep them exactly as written, all in the same folder (the repository root).

## Part 1: Upload the files (phone only)

1. Download all files from the chat to your phone (Downloads folder).
2. Open Chrome and go to `github.com/thgexxex/gymlog`. Sign in if asked.
   If buttons are missing, tap the three dots in Chrome and turn on "Desktop-Version".
3. Tap **Add file** → **Upload files**, select all the files at once, then tap **Commit changes**.
   A file with the same name (`gym-log.html`) is replaced.
4. Open **Settings** → **Pages**. Source must be "Deploy from a branch", branch `main`, folder `/ (root)`. This was already set up before.
5. Wait 1 to 2 minutes until GitHub has published the update.

## Part 2: Install the app

1. In **Chrome** (not inside another app), open `https://thgexxex.github.io/gymlog/gym-log.html`.
2. Wait a few seconds, then reload the page once.
3. In the app, open **Data**. If Chrome offers installation, a button **Install app on this phone** appears at the top. Tap it.
   Otherwise tap the three dots at the top right and choose **App installieren**.
   If you see **Zum Startbildschirm hinzufügen** instead, tap it and then choose **Installieren**.
4. Confirm. The Gym Log icon appears on your home screen. Open it from there.

## Part 3: Move your data from an older copy

The app keeps your logs in Chrome's storage for the address above. A copy opened from a file or another address has separate data.

1. In the old copy: **Data** → **Create export**, then **Copy**.
2. In the installed app: **Data** → paste into **Import** → **Import and replace**.

## Updating the app

Upload the new `gym-log.html` to the repository (same name). The installed app loads the newest version when you open it with an internet connection. If you still see the old one, close the app completely and open it again. Under **Data** the app shows its version, so you can check that the update arrived.

## Backups

- The app saves a restore point on the phone after each entry (last 14 days, without photos). You find them under **Data** → **Automatic backup**.
- Once a week it downloads a backup file `gymlog-backup-DATE.json` to your Downloads folder. You can delete old ones.
- Machine photos are only in a manual export if you tick the photo option.
- Clearing Chrome's site data or uninstalling Chrome can delete your logs. Export first.

## Troubleshooting

- **404 page:** wait another 1 to 2 minutes and check that the file names match exactly.
- **No install option in the menu:** use the Chrome app (not an in-app browser), not an Inkognito tab. Open the page, wait, reload once and check the menu again.
- **Old or missing icon:** remove the old shortcut or app from your home screen, then install again.
- **Does not open offline:** open the app once with internet first so it can store itself.

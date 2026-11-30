# Unstoppable: offline version (free, on your phone)

Everything stays on your phone. Nothing is sent anywhere.

## Files (upload all 7 to GitHub, plus this README if you like)
index.html, manifest.json, service-worker.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

## Put it online with GitHub Pages (free)
1. Sign in at github.com (create a free account if needed).
2. Tap + then New repository. Name it `unstoppable`. Choose **Public** (free Pages needs public). Create it.
3. Tap **uploading an existing file**. Select all the files above (they must sit at the top level, not in a folder). Tap **Commit changes**.
4. Open **Settings > Pages**. Under Branch choose `main` and folder `/ (root)`. Save.
5. Wait about 1 to 2 minutes. Your app address is: `https://YOUR-USERNAME.github.io/unstoppable/`

The page contains your first name in the greeting but no records. Your data never goes to GitHub.

## Install on your phone
Open your address while online, then:
- **Android (Chrome):** menu (three dots) > Install app (or Add to Home screen).
- **iPhone (Safari):** Share > Add to Home Screen.
Open it once online so it can save itself. After that it works offline.

## Your data
- Saved automatically on this phone (browser storage). Close and reopen: it stays.
- Clearing browser data, uninstalling the browser or losing the phone deletes it.
- **Back up at least once a month:** Progress > Backup > Export all (JSON). Keep the file in Drive, email or phone files.
- **Restore:** Progress > Backup > Choose backup file.
- **Bring your data from the Claude version:** export a backup there, then restore it here.
- Use the same address each time. A different address or browser has its own separate data.

## Updating the app later
Replace the files on GitHub (and change VERSION in service-worker.js). Open the app twice to get the update.

## What is different from the Claude version
- No AI: unknown foods are not looked up automatically (a built-in list of about 60 common foods covers many). For others, type the numbers yourself.
- No voice coach and no microphone features.
- Needs one online visit to install.

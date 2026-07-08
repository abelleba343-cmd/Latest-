# Patchbay — getting this onto your Android phone

This folder is a **standalone web app** (no Claude-specific APIs). It stores your API key
and saved chains in the phone's own local storage, not Claude's. There are two ways to
turn it into something installable on Android, from easiest to most "real app."

## Option A — Just install it as an app (no APK needed, 2 minutes)

Android's browser can install any well-formed web app straight to the home screen,
full-screen, with an icon, no Play Store, no APK:

1. Host these files somewhere reachable over HTTPS. Easiest free options:
   - Drag the whole `patchbay-app` folder into https://app.netlify.com/drop
   - Or push it to a GitHub repo and enable GitHub Pages
2. Open the resulting URL in Chrome on your Android phone.
3. Tap the **⋮** menu → **Add to Home screen** / **Install app**.

You now have a Patchbay icon that opens full-screen, works offline for the UI, and
stores everything locally. This is the fastest path and is genuinely indistinguishable
from an app for day-to-day use.

## Option B — An actual signed `.apk` file, no coding

Use **PWABuilder** (Microsoft, free, browser-based):

1. Host the folder over HTTPS as in Option A (PWABuilder needs a public URL).
2. Go to https://www.pwabuilder.com, paste your URL, click **Start**.
3. It will read `manifest.json` and `sw.js` automatically and score the app.
4. Click **Package for stores** → **Android** → download the generated `.apk`
   (or `.aab` if you want to publish to the Play Store).
5. Transfer the `.apk` to your phone and install it (you'll need to allow
   "install unknown apps" for whichever app you use to open the file).

This produces a real installable APK with its own icon and app identity, backed by a
Trusted Web Activity — it's just your web app wrapped natively.

## Option C — A true native shell (Capacitor)

If you want it to feel fully native (system share sheet, notifications, no browser
chrome at all, later access to native Android storage APIs directly) on a machine with
Node.js and Android Studio installed:

```bash
npm install -g @capacitor/cli
mkdir patchbay-native && cd patchbay-native
npm init -y
npm install @capacitor/core @capacitor/android
npx cap init Patchbay com.yourname.patchbay
# copy this folder's contents into ./www
npx cap add android
npx cap open android
```

Then build/run from Android Studio as normal — it gives you a real Gradle Android
project you fully control, and `Preferences`/`Filesystem` Capacitor plugins if you
want storage beyond `localStorage` later.

## Referencing outputs from past runs

Every field that accepts `{{...}}` variables can also pull in an output from a
**previous run** — not just the current one — via `{{history:...}}`:

- `{{history:chain:stage}}` — a specific stage's output from that chain's most recent
  past run (e.g. `{{history:research pipeline:summarize}}`).
- `{{history:chain}}` — that chain's most recent past run, its last stage's output.
- `{{history:latest}}` — the last output logged from *any* chain's most recent run.
- `{{history:latest:stage}}` — the most recent output from a stage with that name,
  in any chain.

These are **live references** — they re-resolve to whatever is currently in your run
history each time you execute the chain, so if you re-run the source chain, anything
downstream that references it picks up the fresh output automatically.

You don't have to memorize the syntax: tap **📜 insert from history** next to the seed
box or under any stage's prompt to browse past runs and insert the reference for you.

## Storage

Everything lives in an on-device **IndexedDB** database called `patchbay-db` — not
`localStorage`, so there's no ~5MB cap and it holds up under lots of chains and history:

- **Saved chains** — every chain you explicitly save, reloadable any time.
- **Run history** — every time you hit "run chain," the full record (every stage's
  prompt, model, and output, or the error if one failed) is logged permanently. Open
  it from **library → run history**.
- **Settings** — your OpenRouter key.

From the **library** modal you can:
- **Export all data** — downloads a single `patchbay-backup-YYYY-MM-DD.json` with
  every chain, every logged run, and your key. Good for backing up before switching
  phones, or for moving data between the installed app and a browser tab.
- **Import data** — merges a previously exported JSON file back in.
- **Clear all local data** — wipes chains, history, and your key from this device.

If you had used the very first version of this app, it migrates whatever was in
`localStorage` into the new database automatically, once, on first load.

## Notes

- Your OpenRouter key lives in this device's local database only — it's sent straight
  from your phone to OpenRouter, never through any other server. **OpenRouter is the
  only network request this app ever makes** — chains, history, and settings never
  leave the device unless you export them yourself.
- `sw.js` deliberately never caches OpenRouter requests, only the app shell, so you
  always get live model responses even though the UI loads offline.
- The icons (`icon-192.png`, `icon-512.png`) are simple placeholders — swap them for
  your own art before publishing anywhere public.

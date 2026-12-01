# Tom's Golf — personal caddy app

A copy of Will's Golf Backpocket app (github.com/willaheron/Golf-Backpocket),
rebranded "Tom's Golf". One self-contained web page: practice program, round book,
hole-by-hole scorecard, auto handicap, bag and distances, hole maps.

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The whole app, including all the course data |
| `manifest.webmanifest` | Lets you install it on your home screen |
| `sw.js` | Offline mode, so it opens on the course with no signal |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Home-screen icons |
| `README.md` | This guide |

## Where the course data comes from

It's baked into `index.html`, so nothing needs connecting:

- **Full hole maps + yardages + hole notes:** Mona Vale, Long Reef, Wakehurst
  (Gold/Silver), Bayview, Warringah, Northbridge (White/Black)
- **Scorecard only:** Newgreens Chatswood, plus par/rating/slope for Manly, Cromer,
  Monash, Elanora, Palm Beach, Avalon, Balgowlah

The only live connection is wind (api.open-meteo.com, free, no key).

## Adding a new course with hole maps

The full guide is in the app under **More → Courses → Adding a course with hole maps**.
These are the sites it uses:

| Site | What it's for |
|---|---|
| **openyardage.com** | Check the course is mapped; download the yardage book PDF (elevation) |
| **fairwaymapper.com** | Check every hole has green, tee, fairway, trees; trace anything missing |
| **overpass-turbo.eu** | Paste the app's query (Copy query button) → Run → Export → GeoJSON |
| **Hole19 / club scorecard** | Screenshot of lengths, par, stroke index, rating, slope |
| **Club website** | Hole-by-hole yardages, pro tips, diagrams |

The app can't import maps itself. Send those files to Claude ("Add [course] from
these files, white tees"), get back a new `index.html`, and upload it to your repo.
For a quick add without maps: **More → Courses → Add course** (name, par, holes).

---

## Put it on GitHub (about 5 minutes, easiest on a laptop)

**1. Create the repo**
- Sign in at github.com → **+** (top right) → **New repository**
- Name: `golf` · Visibility: **Public** · leave everything else unticked → **Create repository**

**2. Upload the files**
- On the empty repo page click **uploading an existing file**
  (or **Add file → Upload files**)
- Drag in all 7 files from this folder (unzip first, upload the files, not the folder)
- Click **Commit changes**

**3. Turn on GitHub Pages**
- Repo → **Settings** → **Pages** (left menu)
- Source: **Deploy from a branch** · Branch: **main** · Folder: **/ (root)** → **Save**

**4. Get the link**
- Wait 1–2 minutes and refresh the Pages screen
- Your app is live at `https://YOUR-USERNAME.github.io/golf/`

> Free GitHub Pages needs the repo to be **Public**. Your rounds aren't in the repo,
> they live on your phone, so nothing personal gets published.

## Install it on your iPhone

1. Open your `github.io/golf/` link in **Safari** (not Chrome or the GitHub app)
2. Tap **Share** (square with ↑) → scroll down → **Add to Home Screen**
3. The golf-ball icon fills in automatically. Name it *Golf* → **Add**
4. Open it once with signal so it saves itself for offline use
5. Always launch from that icon so your data stays in one place

No icon needed from you: it's built into `index.html` and `apple-touch-icon.png`.

## Make it yours (first launch)

- **More → Settings:** name, home line ("Manly · chasing scratch" is Will's),
  **starting index** (defaults to 16.0), goals
- **Bag:** replace Will's carry distances with yours, since the caddy's club picks run off them
- **Practice:** the weekly program is Will's routine; edit to suit

## Back up your rounds

Data lives only in your phone's browser. **More → Settings → Export** saves a backup
file; **Import** restores it on a new phone.

## Updating later

Repo → **Add file → Upload files** → drop in the new `index.html` (same name)
→ **Commit changes**. Give it a minute, close and reopen the app. Rounds are untouched.

---

### Shortcut: fork instead of uploading (works fine on a phone)

1. Go to github.com/willaheron/Golf-Backpocket → **Fork** → **Create fork**
2. In your fork: **Settings → Pages** → Branch **main**, **/ (root)** → **Save**
3. Live at `https://YOUR-USERNAME.github.io/Golf-Backpocket/`

That's Will's version as-is (it'll say "Will's Golf" until you change the name in
More → Settings). The upside is you can pull his future updates with **Sync fork**.

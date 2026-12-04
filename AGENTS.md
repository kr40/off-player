# Off Player: guide for coding agents

Read this before changing anything. It explains what the app is, how it is put together, how to build and test it, the mistakes already made once, and the rules for working on the owner's PC.

## 1. What it is

A free Windows desktop app (GPL-3.0-or-later) for watching the shows and movies the user owns, and for finding what to watch next. Netflix-style browsing over a local library, an embedded mpv player with resume and watch history, Skip intro detected from each season's audio, Discover (TMDB-powered suggestions, filters, 111 Top Lists, franchise collections), optional IMDb ratings. No account, no server: everything runs and is stored on the user's PC.

- Repository: https://github.com/kr40/off-player (branch `main`). Current release: **1.0.0** (tag `v1.0.0`).
- The version numbers inside `PLAN.md` (1.x, 2.0, 2.1) are the internal history before the public 1.0.0.

**Read next, in this order:** `README.md` (overview, build steps), `PLAN.md` (design decisions and the full build history, including what was measured and what was *not* verified for every feature), the specs in `docs/PRD-*.md`, `THIRD_PARTY.md`, `docs/INSTALL.md` (the note sent to people who install it).

## 2. Stack

| Layer | Choice |
|---|---|
| Shell | Tauri 2 (Rust), WebView2 |
| UI | React 19 + TypeScript + Vite, plain CSS with design tokens (no Tailwind), Geist font |
| Playback | libmpv through `tauri-plugin-libmpv` / `tauri-plugin-libmpv-api` (mpv draws under a transparent web view) |
| Data | SQLite through `tauri-plugin-sql`; migrations in `src-tauri/migrations/` |
| Media tools | Bundled FFmpeg/ffprobe (LGPL shared build) in `src-tauri/lib/ffmpeg/` |
| Metadata | TMDB API (user's own free key), IMDb public data files (opt-in) |
| Audio fingerprints | `rusty-chromaprint` (Skip intro) |
| Tests | Vitest (pure TS logic), `cargo test` (Rust) |
| Installer | NSIS via `tauri build`, per-user install, identifier `com.offplayer.app` (**never change it**: it locates the user's data) |

## 3. Commands (Windows, PowerShell)

```powershell
npm install
npx tauri-plugin-libmpv-api setup-lib      # libmpv-2.dll + libmpv-wrapper.dll into src-tauri/lib/ (not in git)
# FFmpeg: see README "Build from source" (into src-tauri/lib/ffmpeg/, not in git)

npm run tauri dev       # dev build with hot reload
npm test                # Vitest, ~120 tests, < 1 s
npx tsc --noEmit        # type-check
cd src-tauri; cargo test --lib   # Rust tests (detector on synthetic audio, IMDb parsing)
npm run tauri build     # release exe + installer in src-tauri/target/release/bundle/nsis/
```

- If `cargo` is not on PATH in the shell, prepend it: `$env:Path = "$env:USERPROFILE\.cargo\bin;$env:Path"`.
- `npm run build` regenerates `src/generated/licenses.json` (all npm packages and Rust crates in the build, shown in Settings → About). Commit it when it changes.
- `src-tauri/target/debug` grows by ~250 MB per Rust rebuild (the build step copies the bundled binaries each time); it reached 34 GB once. Delete it when it gets big; it is only a build cache.
- Measuring the intro detector on a real season: `OFFPLAYER_SEG_LIST=<file of "path<TAB>duration" lines> cargo test --lib real_season -- --ignored --nocapture` (ffmpeg must be on PATH). Use a separate `CARGO_TARGET_DIR` so it doesn't disturb the dev build.

## 4. Where the user's data lives

| What | Where |
|---|---|
| Library, watch history, lists, settings, markers | `%APPDATA%\com.offplayer.app\offplayer.db` (**shared by dev and release builds**) |
| Automatic DB backups (before every version change, newest 3 kept; marker file `last-version.txt`) | `%APPDATA%\com.offplayer.app\backups\` |
| Window size/position | `%APPDATA%\com.offplayer.app\.window-state.json` |
| Artwork cache, thumbnails, scrub storyboards, audio fingerprints for Skip intro | `%LOCALAPPDATA%\com.offplayer.app\` |

## 5. Architecture map

**Rust (`src-tauri/src/`)**: thin, host-side primitives; logic lives in TypeScript where possible.
- `lib.rs`: plugins, migrations 1–7 (append new ones; never edit an applied migration), command list.
- `media.rs`: walk folders, fingerprint files (xxh3 of samples; the watch-state key, so renames keep history), ffprobe.
- `artwork.rs`: TMDB GET pinned to TMDB hosts (`tmdb_get`), image cache, frame grabs, scrub storyboards.
- `segments.rs`: Skip intro detection: decode regions with ffmpeg, Chromaprint fingerprints (cached on disk), compare every episode of a season with the others, agree on start/end, find the fade that ends an intro, read chapters.
- `imdb.rs`: stream and filter IMDb's `title.ratings`/`title.basics` files, send batches over a Channel.
- `tools.rs` (bundled ffmpeg first, then PATH), `backup.rs`, `files.rs`, `power.rs` (keep-awake).

**TypeScript (`src/`)**
- `app/`: `Shell.tsx` (routes as a page stack; pages stay mounted and are hidden, start-up jobs, global keys), `nav.tsx` (routes, `PageScroll`), `TopNav.tsx`, `preload.ts` (settings read before first render so pages don't jump), `cardKeys.ts` (arrow keys, W/L on cards).
- `library/`: `parse.ts` (pure: folders and file names → titles, seasons, episodes, extras; heavily tested), `scanner.ts`, `metadata.ts` (TMDB matching; every request goes through one queue in `tmdb()`), `match.ts`, `db.ts`, `progress.ts` (resume/watched), `jobs.ts` (one job at a time + a quiet background slot), `segmentRules.ts` (pure Skip intro rules, tested), `segments.ts` (markers DB), `segmentScan.ts` (background analysis queue), `seen.ts`, `watchlist.ts`, `mylist.ts`, `transfer.ts` (export/import).
- `discover/`: TMDB discover/list/collection/person APIs, filters, Top List definitions, franchises (`franchises/source/*.json` → `data.json` via `scripts/build-franchises.mjs`), recommendations, IMDb store.
- `components/`: `Player.tsx` (+ `Player.css`, everything under `.player`), cards, rows, Hero, Onboarding, Toast, ratings.
- `pages/`: one file per page (Home, Library, Discover tabs, MyList, Search, Settings, title pages, collections, people).
- `player/mpv.ts`: the single mpv instance, observed properties, persisted player prefs.
- `styles/`: `base.css` (tokens), `browse.css`, `v2.css`.

**Key flows**
- Scan: Rust lists files → `parse.ts` plans titles → new/changed files probed → DB → TMDB matching → artwork/thumbnails. A rescan runs at every launch (incremental, ~2 s when nothing changed) and re-plans every file, so parser fixes apply without renaming files.
- Skip intro: each episode is analysed **once** (`segment_scans`). New episodes are compared against the season's cached fingerprints; old markers are not touched. Only *Clear all markers* (or *Find intro again* on a show) re-analyses everything. Priority: manual marker > named chapter > audio. Details and measurements in `PLAN.md` and `docs/PRD-skip-intro.md`.

## 6. Pitfalls already hit (don't repeat them)

1. **Browse styles are global and stay loaded under the player.** A bare `.row { pointer-events: none }` once disabled every player button. New rules in `browse.css`/`v2.css` must use specific class names (`.lib-card`, not `.card`); player styles go in `Player.css` under `.player`.
2. **No literal `z-index`.** Use the layer tokens in `base.css` (`--z-row-hover`, `--z-raised`, `--z-sticky`, `--z-menu`, `--z-topbar`, `--z-modal`, `--z-toast`, `--z-l1…l8`). Motion uses `--t-fast/base/slow/page` and `--ease-out-soft`; respect `prefers-reduced-motion`.
3. **`content-visibility: auto` clips hover outlines and shadows.** Don't use it on cards.
4. **Hidden-scrollbar horizontal scrollers are unreachable with a mouse.** Wrap instead, or provide arrows.
5. **Grid children need `min-width: 0`**, or cards overlap.
6. **`tauri-plugin-sql` pools connections**: `BEGIN … COMMIT` across several `execute` calls may run on different connections. Use single statements or one batch.
7. **`invoke()` can resolve before the last Channel messages arrive.** Use Channels for progress; return results from the command, or wait for an explicit Done message and verify counts.
8. **Never `getProperty(…, "node")` on the mpv plugin** (crashes natively). Track ids go to mpv as strings.
9. **No React StrictMode** (it would initialise mpv twice). Fast Refresh re-runs start-up effects: guard one-time work with module-level flags.
10. **`scrollIntoView()` returns a Promise in this WebView**: wrap it in braces inside effects.
11. **Pages stay mounted**: a newly shown page takes keyboard focus *unless* the user is typing in a field (the search box lives in the top bar).
12. **Positions measured beat positions estimated**: the progress bar's real top was 136 px, not the ~98 px the CSS suggested. Measure in the running app.

## 7. Working rules on the owner's PC

The owner uses this PC while you work and often has an episode playing.

- **Never use the real mouse or keyboard.** Test the dev build through WebView2's debug port: start it with `OFFPLAYER_START_MUTED=1` and `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9229`, then drive it with `node scripts/cdp.mjs eval|click|hover|wheel|key|shot` and `node scripts/at.mjs`. `scripts/peek.ps1` captures the window (including video) without taking focus. Don't use `scripts/snap.ps1` (real mouse) while anyone may be at the PC.
- **Ask before closing the app if something may be playing.** Check the newest `playback.last_played` in the DB and the window title (`<episode> · Off Player` while the player is open).
- **Back up before every dev-build session, restore after**: close the app, copy `offplayer.db*` and `.window-state.json` aside; afterwards close the dev build, put the copies back, start the release build normally (no mute, no debug port) and say that the data was restored. If the version number changed during the session, delete the test-made backups and reset `backups\last-version.txt`.
- **Private data stays private.** The library's folder and file names, watch history and the TMDB key never go into commits, issues, docs or any outside service. Before publishing anything, scan it for paths, release-group names, names and keys.
- **Terms of the data sources**: TMDB and IMDb allow personal, non-commercial use only, so the app stays free. IMDb data is downloaded on the user's PC only when they opt in, never bundled. Don't add AI-generated suggestions built from TMDB data.

## 8. Git and releases

- Commit and push only when the owner asks. Never commit `src-tauri/lib/` (≈340 MB of binaries), build output, `.claude/` or `.remember/`.
- Release: bump the version in `package.json`, `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`; run the tests; `npm run tauri build`; copy the installer to a name without spaces (`Off-Player_X.Y.Z_x64-setup.exe`, GitHub turns spaces into dots); `gh release create vX.Y.Z <installer> --title "Off Player X.Y" --notes-file …`; download it back and compare the SHA-256.
- The installer redistributes mpv (GPL) and FFmpeg (LGPL): keep `THIRD_PARTY.md` accurate when either changes.

## 9. Documentation habits

Every change of substance gets an entry in `PLAN.md` in the existing style: what changed and why, what was **measured** (with numbers), and a plain **Not verified** list. Update `README.md` and `docs/INSTALL.md` when features or shortcuts change. Specs for larger features go in `docs/PRD-*.md` first.

## 10. Known limits and open ideas

- Skip intro: credits starts for shows whose closing music only partly repeats are often late; shows without a 15 s+ recurring title sequence get no button (by design).
- Not yet verified: a real clean-PC install of the current installer, a spinning hard disk or network drive, files with chapters actually named "Intro".
- Later ideas: HDR output; macOS/Linux builds (Tauri supports them, mpv bundling differs).

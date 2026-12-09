# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `f9dd16c` (Momentum-App, branch
  `claude/momentum-wp4`): **WP4 block 3a — the workout's screen and the
  entry** (D231–D234). The workout lies over the screen it was started
  from: one exercise on a small stage, with its distribution over the
  muscle groups and a window of the body on its main group; rows that
  start from last time and are confirmed with one tap; kg | lb at the
  exercise, and a set that remembers the unit it was typed in; a weight,
  an added weight or an assistance, or seconds — the plank is held for
  time; the other exercises under «Als Nächstes» and «Davor»; Back closes
  the workout like a layer and Home says «Training fortsetzen» until
  «Beenden». The record as it falls, the question at an implausible load
  and the closing screen are block 3b's and are not in this build. Built
  with `--base=/Momentum-preview/`,
  `VITE_MOMENTUM_DB=momentum-gym-preview-3a` and
  `VITE_MOMENTUM_PREVIEW=1`; the script is `assets/index-CJFs1OMH.js`, the stylesheet
  `assets/index-BtaujWFw.css` and the body's chunk `assets/BodyViewer-DSVKtMNL.js`.
- **This preview keeps its data in a new database of its own**,
  `momentum-gym-preview-3a`: a set with a load now carries the unit it was
  typed in and a set held for time its seconds, and the data of the block
  2b preview knows neither. So it **starts empty, with the introduction**
  — on every device, also one that used the preview of block 2b; that
  database stays where it is and is no longer opened.
- **The check data are loaded by hand:** walk the introduction, then
  Einstellungen → «Prüfdaten laden» → «Ersetzen». That replaces what the
  preview holds on the device with a profile that has trained for weeks —
  so a row of the workout starts from a last time on the first day: start
  a workout, add «Bankdrücken», and the card says «Zuletzt: …». The row
  exists in a preview build only.
- **What to check** is section 7 of
  `docs/wp4/stop-berichte/stop-3a.md` in `Momentum-App`: three sets of
  each kind — a weight, the body's own weight, a time — the keyboard over
  a set's row, pounds as they were typed, Back out of the workout with
  Home's body still standing, «Training fortsetzen».
- The live app is served from the same origin
  (`hnd7k02.github.io/Momentum-App/`), and pages of one origin share their
  databases in a browser; this preview cannot touch the live app's
  `momentum`, nor the WP3 preview's `momentum-preview`, nor the databases of
  the earlier previews of WP4. A backup of the app before WP4 is refused
  whole, and nothing of it is taken over (D214). The row «Daten der
  früheren Version sichern» stands in Einstellungen only on a device that
  still holds the data of the WP3 preview. The introduction can be walked
  again as a rehearsal that stores nothing: Einstellungen → «Einführung
  ansehen», a row only a preview has.
- `sw.js` is deliberately **not** published: without it every load is
  fresh, which is what a visual review wants. It also means the offline path
  and the update cannot be tried on this preview; that stays for the
  production site.
- `models/momentum-body.glb`, the lazy `assets/BodyViewer-*.js` chunk and
  the body's two stills (`assets/body-still-front-*.webp` and
  `assets/body-still-back-*.webp`) are published: a stage shows the still
  at once — in a group's detail through the window the camera will use —
  and fetches the other two beside the history.
- The sourcemaps are omitted for the same reason — they are not needed to
  look at the app.

`index.html` is **the preview repository's own**, not the one the build
emits; on each publish only the asset URLs and, where the app's own changed,
its meta values are brought along. Since block 1a only the asset URLs have
changed; the icons, the manifest and the model are byte for byte those of
block 1a.

**Its status-bar style is `black-translucent`**, as in `Momentum-App` since
WP4 block 1a (D211): the web view reaches the physical top edge and iOS
draws its white clock over the app, so every screen begins with the violet
stage. `theme-color` is the stage's first colour, `#6858e5`. In WP3 this
file carried `default` (D149, D163).

**Pages publishes from `main` only** (`.github/workflows/pages.yml`, on push
to `main` or a manual run). This build was pushed to `main` itself, as a
fast-forward of the block 2b build (`e33b4ce`, from `a591d31`).

Delete this repository once the review is done.

# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `a591d31` (Momentum-App, branch
  `claude/momentum-wp4`): **WP4 blocks 2a and 2b — the new core and the
  interface to it** (D219–D229). The body carries the contract's colours:
  green where a group rises, stronger the more it does and with a shimmer
  behind it; one light green where it holds or is new; one amber where it
  falls; the body's own colour where nothing is said; and a colour that
  fades from the tenth to the twenty-first day without training. Home has
  its four figures — «Leistungstrend», «Diese Woche», «Streak»,
  «Stärkster» — and the card «Muskelgruppen»; a tap on a muscle or a row
  opens the group's detail, the body in close-up with a sheet above it;
  «Alle 10» leads to the list of the ten groups. Built with
  `--base=/Momentum-preview/`, `VITE_MOMENTUM_DB=momentum-gym-preview-2b`
  and `VITE_MOMENTUM_PREVIEW=1`; the script is `assets/index-wb4SFzVY.js`, the stylesheet
  `assets/index-BNzJPqSr.css` and the body's chunk `assets/BodyViewer-D-TJXkdk.js`.
- **This preview keeps its data in a new database of its own**,
  `momentum-gym-preview-2b`: a set now carries the distribution over its
  muscle groups and a day is worth the mean of its best three sets, and
  the data of the block 1b preview knows neither. So it **starts empty,
  with the introduction** — on every device, also one that used the
  preview of block 1b; that database stays where it is and is no longer
  opened.
- **The check data are loaded by hand:** walk the introduction, then
  Einstellungen → «Prüfdaten laden» → «Ersetzen». That replaces what the
  preview holds on the device with a profile that shows all five states —
  rising, holding, falling, new, not trained — two groups fading, one of
  them kept by a pause, an exercise that rests, and a streak of seven
  weeks. The row exists in a preview build only. The table of what it
  shows is in `docs/wp4/stop-berichte/stop-2b.md`, section 2, in
  `Momentum-App`.
- **What to check** is section 7 of the same report: the colours on the
  body, the shimmer and the frame rate first — none of the three can be
  judged in the session's browser, which draws in software — then Home's
  figures, the detail and the list.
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
fast-forward of the second block 1b build (`4b4e4d9`, from `d0c51b0`).

Delete this repository once the review is done.

# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `7bae0c1` (Momentum-App, branch
  `claude/momentum-wp4`): **the night run of 9 to 10 December 2026 — WP4
  blocks 3b, 4 and 5 and the own review after them** (D235–D241).
  **Since the morning of 10 December it carries D242 too:** a place
  pulled beyond its start shows the stage's violet under the status bar,
  not the light ground — the owner's finding on his iPhone, his to check.
  **3b:** a set that beats the record says so in its row, with what it is
  more; a set far above the rest is asked about before it is stored; the
  workout ends on a screen that says what was done; the exercise detail in
  its new form. A set confirms itself when something was typed and the row
  is left (D237), and the body stands whole again after a detail (D236).
  **4:** «Pläne» as cards, a plan as a place that stores every change at
  once, «Training starten» asks which workout, the search as one tall sheet
  with two filters and several choices, an exercise of one's own, rows
  sorted by their handle and swiped away. **5:** 46 milestones derived from
  the sets, «Erfolge», the pause as a switch, «Letzte 7 Tage» in the
  settings, the settings in their new form, the bodyweight with its
  history, «Daten dieser App löschen». Built with
  `--base=/Momentum-preview/`,
  `VITE_MOMENTUM_DB=momentum-gym-preview-nacht` and
  `VITE_MOMENTUM_PREVIEW=1`; the script is `assets/index-YpX99_tH.js`, the stylesheet
  `assets/index-hyMspGIC.css` and the body's chunk `assets/BodyViewer-ZJ0SmXE3.js`.
- **This preview keeps its data in a new database of its own**,
  `momentum-gym-preview-nacht`: a day's write window is seven days from the
  first snapshot of a database (K11), and the data of the block 3a preview
  were set up under one day. So it **starts empty, with the introduction**
  — on every device, also one that used the preview of block 3a; that
  database stays where it is and is no longer opened.
- **The check data are loaded by hand:** walk the introduction, then
  Einstellungen → «Prüfdaten laden» → «Ersetzen». That replaces what the
  preview holds on the device with a profile that has trained for weeks —
  with three plans, a bodyweight history, six milestones reached and forty
  open, a streak with a held week and a pause in it. The row exists in a
  preview build only. The profile is a backup like any other and brings
  its language, German, with it: switch to English after loading it.
- **What to check** is section 10 of
  `docs/wp4/stop-berichte/review-nacht-2026-12-10.md` in `Momentum-App`:
  the ten most important first — the body after a detail, a set that
  confirms itself, a record, the question, the closing, dragging and
  swiping, the search, the pause, «Letzte 7 Tage» — then screen by screen.
- **«Daten dieser App löschen»** empties this preview's database and
  nothing else; the introduction follows, and the check data can be loaded
  again.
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
  and fetches the other two beside the history. New with block 3b are the
  pictures of a lit group, what the workout's window and the closing's
  body lay over the still: the seventeen of a rise as files
  (`assets/<group>-<front|back>-up-*.webp`), the smaller ones of «hält»
  and «fällt» inside the script.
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
fast-forward of the block 3a build (`a88a83c`, from `f9dd16c`).

Delete this repository once the review is done.

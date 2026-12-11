# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `8c3c70f` (Momentum-App, branch
  `claude/momentum-wp4`): **the release candidate of WP4
  with the owner's two findings from his iPhone** (D205–D252). After
  «Beenden», «Training starten» asks again and the choice begins a workout
  of its own — a day can hold more than one and still counts once, and
  today's ended ones stand under «Heute» (D250); a set's row starts empty,
  last time stands grey in it, only what is typed is stored, and no field
  is marked when it is tapped (D251). Since the publish of `224cfa7`: the
  corrections of two reviews of that build — every start of a day
  continues the workout that runs and says so, a half-typed row holds one
  tap and not every one, a grey number in pounds typed as it stands is
  last time's load to the gram, what Back kept follows the workout — and
  the dock, whose start keeps its word inside it at every width. **And
  D252**: pulled down hard, a place's top stays the stage's violet and
  never turns light — the light ground is an element of its own in every
  scroll port. Before that, since the morning: the
  arrows above the keyboard reach no field under a sheet (D244); a free
  workout keeps its order (D245); «Zuletzt gesichert am …» (D246); words
  and small rules (D247); the check data in a preview build and in no
  other (D248). Built with `--base=/Momentum-preview/`,
  `VITE_MOMENTUM_DB=momentum-gym-preview-rc2` and
  `VITE_MOMENTUM_PREVIEW=1`; the script is `assets/index-BD9f8lSE.js`, the stylesheet
  `assets/index-DB1CsRUV.css` and the body's chunk `assets/BodyViewer-DS3jRSqZ.js`.
- **This preview keeps its data in a new database of its own**,
  `momentum-gym-preview-rc2` (D250: a new database, not a migration) — the
  same as the publishes of `224cfa7` and `d448488`, so what was entered
  there stays. A
  device that used only an earlier preview of WP4 **starts empty, with the
  introduction**; those databases stay where they are and are no longer
  opened. A backup of an earlier preview of WP4 can be
  imported. What is entered here stays in this database for every later
  publish of this candidate; at the go-live it reaches the live app as a
  backup.
- **The check data are loaded by hand:** walk the introduction, then
  Einstellungen → «Prüfdaten laden» → «Ersetzen». That replaces what the
  preview holds on the device with a profile that has trained for weeks —
  with three plans, a bodyweight history, six milestones reached and forty
  open, a streak with a held week and a pause in it. The row exists in a
  preview build only, and since D248 a live build does not even contain
  it; it stands a moment after the settings, once its file has arrived.
  The profile is a backup like any other and brings its language, German,
  with it: switch to English after loading it.
- **What to check** is `docs/device-tests.md` in `Momentum-App`: the ten
  most important first, then what the contract leaves to the device, then
  screen by screen. The report is `docs/wp4/stop-berichte/stop-6.md`.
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
fast-forward of the one before it.

Delete this repository once the review is done.

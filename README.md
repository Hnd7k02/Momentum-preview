# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `791daa9` (Momentum-App, branch
  `claude/momentum-wp4`): **WP4 block 1b, the Gym app on its own data**
  (D213–D217). Momentum is a Gym app and nothing else: Mind, Laufen, the
  rank and the rating are gone. It opens with the new introduction — four
  pages on the gradient of the app icon: Willkommen, the weekly target, the
  unit, «Alles bereit» — with nothing chosen for the user, and ends on Home.
  The settings carry the weekly target and the unit. Home, Pläne, Erfolge,
  Muskelgruppen and the workout do what they did in block 1a and read from
  the new database. Built with `--base=/Momentum-preview/`,
  `VITE_MOMENTUM_DB=momentum-gym-preview-1b` and `VITE_MOMENTUM_PREVIEW=1`;
  the script is `assets/index-cnYs4_-0.js` and the stylesheet
  `assets/index-BRVIQQeL.css`, the two names the report of STOP 1b gives for
  this build.
- **What to check** is the list in
  `docs/wp4/stop-berichte/stop-1b.md`, section 7, in `Momentum-App`: first
  the points still open from block 1a (the violet behind the island, the
  status bar's white clock, the dock over the home bar — before and after
  adding the preview to the Home Screen again), then the new ones of block
  1b (the introduction, its glass and its star, the clock over the light
  corner, nothing chosen in advance, «Einführung ansehen», less
  transparency, an old backup refused).
- **This preview keeps its data in a database of its own**,
  `momentum-gym-preview-1b` — new with this build, schema 6, eight stores.
  The live app is served from the same origin
  (`hnd7k02.github.io/Momentum-App/`), and pages of one origin share their
  databases in a browser; this preview cannot touch the live app's
  `momentum`, nor the WP3 preview's `momentum-preview`, and it does not open
  the database of the block 1a preview. It therefore **starts empty, with
  the introduction**. A backup of the app before WP4 is refused whole, and
  nothing of it is taken over (D214). The row «Daten der früheren Version
  sichern» stands in Einstellungen only on a device that still holds the
  data of the WP3 preview. The introduction can be walked again as a
  rehearsal that stores nothing: Einstellungen → «Einführung ansehen», a row
  only a preview has.
- `sw.js` is deliberately **not** published: without it every load is
  fresh, which is what a visual review wants. It also means the offline path
  and the update cannot be tried on this preview; that stays for the
  production site.
- `models/momentum-body.glb`, the lazy `assets/BodyViewer-*.js` chunk and
  the body's two stills (`assets/body-home-*.webp` for Home's stage,
  `assets/body-stage-*.webp` for Muskelgruppen) are published: the stage
  shows the still at once and fetches the other two beside the history.
- The sourcemaps are omitted for the same reason — they are not needed to
  look at the app.

`index.html` is **the preview repository's own**, not the one the build
emits; on each publish only the asset URLs and, where the app's own changed,
its meta values are brought along. For block 1b only the two asset URLs
changed; the icons, the manifest and the model are byte for byte those of
block 1a.

**Its status-bar style is `black-translucent`**, as in `Momentum-App` since
WP4 block 1a (D211): the web view reaches the physical top edge and iOS
draws its white clock over the app, so every screen begins with the violet
stage. `theme-color` is the stage's first colour, `#6858e5`. In WP3 this
file carried `default` (D149, D163).

**Pages publishes from `main` only** (`.github/workflows/pages.yml`, on push
to `main` or a manual run). This build was pushed to `main` itself, as a
fast-forward of the block 1a build (`e18cbe8`).

Delete this repository once the review is done.

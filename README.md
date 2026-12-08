# Momentum — temporary preview

Built output only, for real-device visual QA of `Momentum-App` before it is
merged. No source, no history.

- Built from application source `4733bd0` (Momentum-App, branch
  `claude/charming-goodall-d8qf92`): **WP4 block 1a, the shell** (D205–D212).
  The app opens on Home: the violet stage of the app icon with the body, the
  performance trend, this week and the strongest group; the card
  «Muskelgruppen» with «Alle 10»; a floating dock with «Pläne», «Training
  starten» and «Erfolge»; the settings at the top right. There is no tab bar.
  Every other place begins with a violet header, and the status bar is
  `black-translucent`. The commits of the block after `4733bd0` touch only
  checks and documents. Built with `--base=/Momentum-preview/` and
  `VITE_MOMENTUM_DB=momentum-gym-preview-1a`.
- **What to check** is the list at the end of
  `docs/wp4/stop-berichte/stop-1a.md` in `Momentum-App`. In short:
  1. **First, without adding it again:** open the preview already on the
     Home Screen. Does the violet reach behind the island, or does a light
     or black bar stand above it? That answers whether an installed app takes
     the new status-bar style without being added again.
  2. The stage behind the island, the status bar's white clock on the
     violet, and the dock over the home bar — on Home and on every place,
     also while a page scrolls.
  3. Then remove the preview from the Home Screen and add it again, and look
     at the same three things once more. An app on the Home Screen also keeps
     the icon it was added with; this build carries the icon as it is today
     (D203).
- **This preview keeps its data in a database of its own**,
  `momentum-gym-preview-1a` — new with this build. The live app is served
  from the same origin (`hnd7k02.github.io/Momentum-App/`), and pages of one
  origin share their databases in a browser; this preview cannot touch the
  live app's `momentum`, nor the WP3 preview's `momentum-preview`. It
  therefore **starts empty**, with the introduction as it was in WP3 (block
  1b replaces it). To see your own data, import a backup in Einstellungen.
  The introduction can be walked again as a rehearsal: Einstellungen →
  «Einführung ansehen», a row only a preview has.
- `sw.js` is deliberately **not** published: without it every load is
  fresh, which is what a visual review wants. It also means the offline path
  cannot be tried on this preview; that stays for the production site.
- `models/momentum-body.glb`, the lazy `assets/BodyViewer-*.js` chunk and
  the body's two stills (`assets/body-home-*.webp` for Home's stage,
  `assets/body-stage-*.webp` for Muskelgruppen) are published: the stage
  shows the still at once and fetches the other two beside the history.
- The sourcemaps are omitted for the same reason — they are not needed to
  look at the app.

`index.html` is **the preview repository's own**, not the one the build
emits; on each publish only the asset URLs and, where the app's own changed,
its meta values are brought along.

**Its status-bar style is `black-translucent`**, as in `Momentum-App` since
WP4 block 1a (D211): the web view reaches the physical top edge and iOS
draws its white clock over the app, so every screen begins with the violet
stage. `theme-color` is the stage's first colour, `#6858e5`. In WP3 this
file carried `default` (D149, D163).

**Pages publishes from `main` only** (`.github/workflows/pages.yml`, on push
to `main` or a manual run). This build was pushed to the branch
`claude/charming-goodall-d8qf92`: it goes live once that branch is merged
into `main` — a manual run from the branch itself is usually refused by the
`github-pages` environment, which admits the default branch only.

Delete this repository once the review is done.

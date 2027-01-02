# Hacker

eXeLearning style plus an example unit about *el ciclo del agua*.

- `theme/` is the source of the style and the only thing in the release ZIP. The repo root is the
  example: an unzipped ELPX that `github-proxy.exelearning.dev` zips on demand. There is no committed
  `.elpx`.
- Style changes go in `theme/style.css` and `theme/style.js`. Reload the page served from the repo
  root (`python3 -m http.server`); there is no build step.
- Never edit `libs/`, `idevices/`, `html/`, `index.html` or `content.xml` by hand: each export
  replaces them.
- Do not change eXeLearning or the other style repositories to fix this one.
- To try the style in the app, symlink it and run `make up-local` there. Never commit the symlink:
  `ln -s "$PWD/theme" /path/to/exelearning/public/files/perm/themes/base/hacker`
- The theme contract (`config.xml`, `style.css`, `screenshot.png`, icon names) is enforced by
  `src/shared/parsers/theme-parser.ts` in eXeLearning. An icon's file name without extension is what
  projects store in `<iconName>`, so renaming one breaks existing content.

## What a refactor must keep

- Black terminal with a neon accent (`--hk-accent`): green by default, amber or cyan, set by
  `body.hk-accent-<value>`.
- Matrix rain (`#hkMatrixRain`) stays at `z-index: 0`, behind `.exe-content`. Stop
  `requestAnimationFrame` when `body[data-rain="off"]`: a hidden loop still burns CPU.
- Border draw-in on every `.box`, CRT scanlines, optional flicker and curved frame.
- PipBoy rail around `#siteNav`, which can be hidden.
- Boot intro (`#hkBoot`) once per session, skippable with any key or click. It stays above the
  tweaks panel (`#hkTweaks`), so pressing `T` during the boot shows nothing behind it.
- Typewriter on text iDevices. With `prefers-reduced-motion`, or with the tweak off, the text
  appears at once.
- Stored tweaks are applied before the first paint; otherwise the default green flashes.
- Keys: `←` / `→` change page, `T` opens the tweaks, `Esc` closes any overlay.

## Storage keys

Clear them before checking the visual state:

- `localStorage.exeHackerTweaks`: JSON with `accent`, `rain`, `scanlines`, `flicker`, `curve`,
  `pixelFont` and `typewriter`.
- `localStorage.exeHackerRail`: `on` or `off`.
- `localStorage.exeDarkMode`: `on`, kept for compatibility.
- `sessionStorage["exe-hacker-booted"]`: set once the intro has played.

## Regenerate the example

```bash
python3 scripts/build_water_cycle.py          # writes /tmp/water-cycle.elp
make -C /path/to/exelearning export-elpx FORMAT=elpx \
  INPUT=/tmp/water-cycle.elp OUTPUT=/tmp/water-cycle.elpx THEME=hacker

cd /absolute/path/to/exelearning-style-hacker   # check it before the rm
rm -rf content content.dtd content.xml html idevices index.html libs search_index.js
unzip -q -o /tmp/water-cycle.elpx -x "theme/*"   # never overwrite theme/

# Load the example-only "Edit with eXeLearning" link again (idempotent)
perl -0777 -pi -e 's#</head>#<script src="edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' index.html
perl -0777 -pi -e 's#</head>#<script src="../edit-in-exelearning.js" defer></script>\n</head># unless /edit-in-exelearning\.js/' html/*.html
```

- `build_water_cycle.py` reads the 11 source illustrations from a hard-coded `imagenes-generadas/`
  folder that is not in the repo. Without it the script only prints `WARN: missing` and the unit
  comes out with no images: fix `images_src` first.
- An agent's shell may reset its directory between calls. Run the `cd` and the `rm` in the same
  call: a previous session wiped another checkout this way.
- The edit link belongs to the published example only. It lives in `edit-in-exelearning.js`; never
  put it in `theme/`, or every resource exported with the style would show it. The release workflow
  fails if `style.js` or `style.css` mention `exe-open-exelearning`.

## Release

Push a `vX.Y.Z` tag. `release.yml` zips `theme/` as `exelearning-style-hacker-<version>.zip` and as
`hacker.zip`, the stable name that the README links to.

## Open work

From the first session; check each one before starting, since some may be done: small-screen layout of
the rail and the tweaks panel, and an accessibility pass (focus order, boot dialog role, typewriter
with screen readers).

## Licences

Original content is CC0. JetBrains Mono and VT323 keep the OFL, and the bundled eXeLearning files keep
their own licences.

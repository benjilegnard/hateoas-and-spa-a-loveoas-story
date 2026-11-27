# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A conference talk (in **French**) about HATEOAS and Angular SPAs. It's a reveal.js slide deck built with Vite. Published slides: <https://benjilegnard.github.io/hateoas-and-spa-a-loveoas-story/>. Write all slide content and speaker notes in French.

## Commands

The package manager is pnpm, pinned via `packageManager` in `package.json`.

- `pnpm dev`: Vite dev server. Editing any `.md` file triggers a full page reload, through the custom HMR plugin in `vite.config.ts`.
- `pnpm build`: runs `tsc`, which only type-checks (`noEmit`), then `vite build` into `dist/`.
- `pnpm preview`: serves the built `dist/`.

There are no tests and no linter. `tsc` with strict settings (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`) is the only check. CI (`.github/workflows/publish.yml`) builds with `--base=/hateoas-and-spa-a-loveoas-story/` and deploys to GitHub Pages on every push to `main`. Asset paths must therefore stay relative to work under that base path.

## Where the content lives

- `public/hateoas-a-love-story.md` holds **all the slides**. `index.html` loads it through reveal.js's Markdown plugin, which uses these separators:
  - tree blank lines (`^\n\n\n` at the start of a line: new horizontal slide (chapter)
  - a blank line followed by another blank line (`^\n\n`): new vertical slide
  - `Notes:` on its own line: speaker notes for the slide
  - fragments and classes use reveal comments: `<!-- .element class="fragment"-->`
- `README.md` has the abstract, the outline of the talk, sources and feedback from the dry-run. The "Feedbacks" section lists changes still to make to the deck.
- `PLAN.md` is the narrative script. Alice (back end, Spring Boot) and Bernard (front end, Angular) build "ClubHub", a multisport complex app, across a prologue, 5 chapters (one argument each) and an epilogue.
- `demos/ffats/README.md` is the functional spec of the ClubHub demo domain: roles, modules, state machines, and which talk section each part illustrates.
- `public/images/`, `public/qrcodes/`, `public/fonts/`: static assets that slides reference by relative path.

## Code architecture (`src/`)

- `main.ts` registers the plugins in this order: `Markdown, Mermaid, Xkcd, InlineSvg, Notes, Highlight`. The order matters, because the custom plugins work on the DOM that Markdown produces. This file also sets the Mermaid theme variables from the Catppuccin **Latte** palette.
- `plugins/xkcd.ts` is a custom reveal plugin that turns fenced ` ```xkcd ` code blocks into SVG comic dialogues between two stick figures:
  - each line has the form `A: text` or `B(pose): text`, where A is Alice (left) and B is Bernard (right)
  - the poses are `idle, talk, shrug, armsup, point, facepalm`; the default is `talk`
  - an indented line or any other non-matching line continues the previous utterance
  - each utterance becomes a reveal fragment, and the speaker's pose updates as fragments are shown
  - the figure sprites come from `plugins/xkcd.svg`, and the font is `xkcd-script.woff` (CC BY-NC 3.0)
- `plugins/inline-svg.ts` replaces `<img class="inline-svg" src="….svg">` with the SVG markup itself, so that reveal fragments inside the SVG work. Its `init` is async, and reveal waits for it to finish.
- `style.scss`: the deck theme, Catppuccin-based.
- `index.html` contains a hidden shared `<linearGradient id="mermaid-border-gradient">` for Mermaid diagram types that don't support gradients natively, such as sequence diagrams. It uses a size of 0 instead of `display:none` on purpose, because hidden SVG gradients don't render.

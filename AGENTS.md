# AI Agent Instructions — Intelligent Book Advisory Board

Welcome, Agent. You have been asked to generate, edit, or validate content for
the **Intelligent Book Advisory Board** intelligent textbook.

This file is the entry point for *every* coding agent working in this repo.
`CLAUDE.md` contains only `@AGENTS.md`, so Claude Code, Codex, Cursor, and any
other agent that looks for `AGENTS.md` all read the same instructions. Keep the
rules here — never fork them into `CLAUDE.md`.

These rules ride **on top of** the author's global agent rules
(`~/.claude/CLAUDE.md` for Claude Code). Where the two disagree, the global
rules win.

## Read this before generating content

Before you write or edit any student-facing markdown — chapters, quizzes, FAQ
entries, glossary prose, lesson plans — you **MUST** read and follow:

```
CONTENT-GENERATION-GUIDE.md
```

It defines the concept-depth and word-count targets, the anti-padding and
writing-style rules, the MicroSim expectations, and the Markdown formatting
rules for this book. Content that ignores it produces broken layouts and an
inconsistent student experience.

## Project facts

| | |
|---|---|
| Book title | Intelligent Book Advisory Board |
| Published site | https://dmccreary.github.io/intelligent-book-advisory-board/ |
| Repository | https://github.com/dmccreary/intelligent-book-advisory-board |
| Site generator | MkDocs Material |

Where things live:

```
mkdocs.yml                  site config and nav (the single source of nav truth)
CONTENT-GENERATION-GUIDE.md content rules — read before generating
overrides/main.html         og:/twitter: meta-tag theme override (works on
                             both MkDocs and Zensical; replaced the old
                             plugins/social_override.py hook, which only
                             worked on MkDocs)
hooks/mkdocs_serve_warning.py  MkDocs-only guard: warns on `mkdocs serve`
                             (Zensical never loads it)
docs/*.md                   standalone guide pages (e.g. responsible-use.md)
docs/learning-graph/        concept list, taxonomy, dependency graph, metrics
docs/sims/                  MicroSims, one directory per sim
docs/css/extra.css          custom CSS (status indicators, iframe styles)
docs/img/                   logo.svg (header logo + favicon), license badge
```

## Build and serve rules

- **Never start or kill `mkdocs serve`.** The author runs it in their own
  terminal so they can watch the console for rebuild errors. Starting a second
  server silently binds a different port and produces confusing results.
- To check your work, use `mkdocs build --strict`. Strict mode turns broken
  nav links and missing files into errors instead of warnings.
- Every new page must be added to the `nav:` block in `mkdocs.yml`. A page that
  exists on disk but not in `nav:` is invisible to readers and trips
  `--strict`.
- **Never add `navigation.tabs`** (or `navigation.tabs.sticky`) to
  `mkdocs.yml`. This book uses side navigation optimized for wide landscape
  screens; top tabs waste vertical space. If you find that line, remove it and
  tell the author.
- This project also builds with **Zensical** (`zensical build`, `zensical
  serve`), the Rust-based successor to MkDocs from the Material team. It
  reads the same `mkdocs.yml`. **Use the `zensical` conda env for Zensical
  commands, not the shared `mkdocs` env** — run `zensical build`/`serve` and
  `mkdocs build --strict` both from
  `/usr/local/Caskroom/miniforge/base/envs/zensical`. `mkdocs build --strict`
  remains the authoritative check (catches nav/link breaks Zensical doesn't
  flag yet); `zensical build` is the faster one to iterate with.
  **Never start or kill `zensical serve`** either, for the same reason as
  `mkdocs serve` above.
- This project deploys via GitHub Actions (`.github/workflows/docs.yml`), not
  `mkdocs gh-deploy`.

## MicroSim rules

MicroSims are the interactive core of an intelligent textbook. If a concept is
complex, it needs a MicroSim — do not settle for a wall of text.

- Each MicroSim lives in its own directory under `docs/sims/<sim-id>/` with a
  kebab-case id, a `main.html` that can be embedded via `iframe`, and an
  `index.md` lesson page.
- The published lesson URL is
  `https://dmccreary.github.io/intelligent-book-advisory-board/sims/<sim-id>/`. Always
  include the repo name in the path when you reference a sim.
- Every `docs/sims/<sim-id>/index.md` needs a `status:` value in its
  frontmatter, which paints a colored dot in the left nav:

  | Status | Color | Meaning |
  |---|---|---|
  | `scaffold` | red | Spec exists; no implementation yet. |
  | `built` | orange | Implemented; awaiting author review. |
  | `approved` | green | Author tested it and approved it for learners. |

  New sims are born `scaffold`. Bump to `built` when you write a real
  implementation. **Never auto-advance a sim to `approved`** — only the human
  author does that, after exercising the controls.

### p5.js specifics

- Call `updateCanvasSize()` as the **first** statement in `setup()` so the
  sketch picks up the container width before the canvas is created.
- Parent the canvas with `canvas.parent(document.querySelector('main'));`.
  The deployed HTML uses the p5.js-editor-standard bare `<main></main>` so
  teachers can paste the JavaScript straight into the p5.js editor. **Never add
  `id="main"`** to the `<main>` tag.
- Use p5.js **built-in** controls — `createButton`, `createSlider`,
  `createCheckbox`, `createSelect`, `createInput`. Never hand-draw a control.
- Create all controls in `setup()` *before* calling any function that positions
  them; positioning an undefined control throws and leaves a blank canvas.

## Quality assurance

Do not assume your first draft is correctly formatted. After generating a
page or a sim, verify it rather than declaring success:

1. Run `mkdocs build --strict` and confirm it exits clean.
2. Check that every file you created is reachable from `nav:`.
3. Run any validation scripts the book provides under `scripts/`.
4. Report honestly. If a check fails or you skipped a step, say so plainly.

## Content model

This site is **not a course**. It is a set of standalone advisory guides for
educational organizations (for example, `docs/responsible-use.md`), so it has
no course description and no chapter sequence. The author removed
`docs/course-description.md` and `docs/chapters/` on purpose.

- **Do not recreate** `docs/course-description.md` or `docs/chapters/`, and do
  not run `course-description-analyzer`, `book-chapter-generator`, or
  `chapter-content-generator` unless the author asks for it.
- Add new content as a standalone page under `docs/`, and add it to `nav:`.
- Skills that still fit, when the author asks: `microsim-generator` for
  interactive sims, `glossary-generator`, `faq-generator`, and `book-installer`
  for site features (analytics, graph viewer). Skills that assume a
  course or chapters, such as `learning-graph-generator`, `quiz-generator`
  and `reference-generator`, need the author's direction on scope first.

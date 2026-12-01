# TODO

Excluded from the build via `exclude_docs` in `mkdocs.yml` — not a published
page, just a tracking note for the author.

## No cover image / social preview image anywhere in the repo

`docs/img/` contains only `logo.svg` (header logo/favicon) and
`license.png` (license badge). There is no `cover.png`/`cover.jpg` and no
page in the repo declares `image:` frontmatter, so social-preview
(`og:image`/`twitter:image`) tags are not emitted for any page yet — the
override added in `overrides/main.html` is a no-op until a real image
exists. This is a pre-existing content gap, not something introduced by the
Zensical migration; not fabricated here.

To fix: add a `cover.png` (the `bk-check-social-cover` house script expects
that exact basename) to `docs/img/`, then add
`image: img/cover.png` to `docs/index.md`'s frontmatter.

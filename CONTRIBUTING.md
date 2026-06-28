# Contributing to rl-authors

Thank you for helping improve people and author data for
[Reliability Lounge](https://reliabilitylounge.com).

## License and contributor agreement

Before submitting a contribution, read and agree to
[CLA.md](./CLA.md).

- Repository content is licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](./LICENSE)).
- By opening a pull request, you certify that you accept the
  [Contributor License Agreement](./CLA.md).

## Workflow

1. Branch from `main`.
2. Edit markdown under `people/` or `blog-authors/`.
3. Use `_template.md` in each folder as the starting point for new records.
4. Open a pull request in this repository.
5. After merge, bump the submodule pointer in
   [rl-site](https://github.com/Reliability-Lounge/rl-site).

## Merge behavior on the site

When the site loads people data, records in `people/` override matching
entries in `blog-authors/` when slug or normalized name matches. See the
[README](./README.md) for layout details.

## Profile images

Place new images under `assets/`. The site copies them to
`public/assets/people/` at build time via `npm run sync:content-assets` in
rl-site.

## Review expectations

- Keep frontmatter consistent with existing records.
- Do not commit `_template.md` files as real people.
- Respect `draft: true` for records that should not render publicly.

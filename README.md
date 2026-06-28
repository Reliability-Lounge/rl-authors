# rl-authors

People and author data for [Reliability Lounge](https://reliabilitylounge.com).

This repository is consumed as a git submodule by [rl-site](https://github.com/Reliability-Lounge/rl-site) at `content/authors/`.

## Layout

- `people/` — internal team and contributor profiles (canonical source)
- `blog-authors/` — blog-only author fallbacks
- `assets/` — profile images synced to the site at build time

## Merge behavior

When the site loads people data, records in `people/` override matching entries in `blog-authors/` when slug or normalized name matches.

## Contributing

1. Branch from `main`.
2. Edit markdown under `people/` or `blog-authors/`.
3. Open a PR in this repo.
4. After merge, bump the submodule pointer in `rl-site`.

Use `_template.md` in each folder as the starting point for new records.

## License

Content in this repository is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](./LICENSE),
[CLA.md](./CLA.md), and [CONTRIBUTING.md](./CONTRIBUTING.md).

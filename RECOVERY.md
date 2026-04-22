# Recovery notice

This repository is a recovered mirror of the original **Readify/madskillz**, which was deleted from GitHub (the URL `https://github.com/Readify/madskillz` no longer resolves).

## Source

- **Original repository:** `https://github.com/Readify/madskillz` (deleted)
- **Archive:** [Software Heritage](https://archive.softwareheritage.org/)
- **Snapshot ID:** `swh:1:snp:bd7fa5a266c7f93bf257ed3c07e3259ecf6875a2`
- **Last archived visit:** 2022-05-07 (status: `full`)
- **Recovered on:** 2026-04-22

## How it was recovered

1. Resolved the snapshot via the Software Heritage API:
   `GET https://archive.softwareheritage.org/api/1/origin/https://github.com/Readify/madskillz/visit/latest/`
2. Requested a git-bare bundle:
   `POST https://archive.softwareheritage.org/api/1/vault/git-bare/swh:1:snp:bd7fa5a266c7f93bf257ed3c07e3259ecf6875a2/`
3. Downloaded the bundle once cooking completed, extracted, cloned, and pushed here.

All commit history, branches, and tags are preserved from the Software Heritage snapshot. PR refs (`refs/pull/*/head`) are not mirrored because GitHub owns that namespace.

## Licence

The original content is distributed under **Creative Commons Attribution-ShareAlike 4.0 International** (see [LICENSE.md](LICENSE.md)). This mirror preserves that licence.

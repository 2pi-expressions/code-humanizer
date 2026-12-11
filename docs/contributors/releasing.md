# Build and release

The check workflow runs on pull requests, the main branch, and version tags.

This repository publishes the formatting principles as documentation. Create a tag and a draft
GitHub release for reviewed source. GitHub provides archives of the tagged tree. Maven Central
artifacts belong to the [Java implementation](https://github.com/2pi-expressions/code-humanizer-java).

## Release notes

For each public release, describe user-visible changes, upgrade steps,
and additions to the formatting guidance. Include the source tag.

## Source notices

For this release, use the project authors and the year in [NOTICE](../../NOTICE)
in new SPDX headers for project source. Keep dates already attached to existing
work. Review the first-publication year when publishing new work, and preserve
a file's attribution when moving or renaming it. Keep upstream notices and
licenses with the code they apply to.

[REUSE.toml](../../REUSE.toml) applies repository-level metadata to files whose bytes need to stay
exact, such as formatter fixtures, and files without a suitable comment syntax.
Use the REUSE tool to annotate new source and check a clean source checkout.

```sh
reuse annotate --single-line --year 2026 --copyright "The Code Humanizer Authors" \
    --license Apache-2.0 path/to/new-file.yml
reuse lint
```

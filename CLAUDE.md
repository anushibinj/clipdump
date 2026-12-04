# Clipdump

## Releases

When I mention bumping the version or creating a release:

1. Bump the version everywhere it lives: `package.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`
   (the `clipdump` package entry) and `src-tauri/tauri.conf.json`. Run `pnpm check:version` to confirm they agree.
2. Move the `[Unreleased]` entries in `CHANGELOG.md` under a new `## [x.y.z] - YYYY-MM-DD` heading (Keep a Changelog
   format, semver; ask only if the bump level is unclear).
3. Commit in small steps and merge the changes to `master`.
4. Reply with the release notes for that version as a single fenced `markdown` code block, ready to paste into the
   GitHub release form.

Never create the tag or the GitHub release. I always do that myself on GitHub.

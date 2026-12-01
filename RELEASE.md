# Commits and releases

Updated by Codex (GPT-6 AI agent), December 1, 2026.

Notable changes go in [CHANGELOG.md](CHANGELOG.md); use
[Keep a Changelog](https://keepachangelog.com/en/2.0.0/) categories: Added,
Changed, Deprecated, Removed, Fixed and Security. Keep an Unreleased section,
omit empty categories, and write changes for users rather than copying git logs.
Preserve historical entries and dates.

## Commitizen

Use Python 3.10+ and [uv](https://docs.astral.sh/uv/getting-started/installation/),
or install the same pinned Commitizen with pip in a virtual environment.
Run these commands from the repository root:

```sh
uvx --from commitizen==4.19.2 cz commit
uvx --from commitizen==4.19.2 cz check --message "feat: describe the change"
uvx --from commitizen==4.19.2 cz version --project
```

Stage the intended files before `cz commit`. Regular git commits remain available.
Use `feat:` for compatible features, `fix:` for compatible fixes, and `!` or a
`BREAKING CHANGE:` footer for incompatible changes. Other maintenance types include
`docs:`, `chore:`, `test:`, `ci:`, `build:`, `refactor:` and `perf:`.
CI also verifies that pushed `v*` tags match the configured version and have
a dated release entry. CI checks PR titles as future squash commit subjects, including title edits;
it does not reject historical commits or routine automated direct pushes.
When merging, preserve the validated title as the squash commit subject.

## Semantic Versioning

The version source is `.cz.toml`. Read the current version with
`uvx --from commitizen==4.19.2 cz version --project`; avoid copying it into
release instructions where it can become stale. Published release tags and
dated changelog entries establish release history.

Extension behavior and supported integration/configuration form the contract.
Commitizen keeps the `@version` header in `hide-ui-elements.js` synchronized with
its configuration. The release workflow publishes only on an explicitly pushed
tag or manual dispatch.

For numbered releases, choose MAJOR for incompatible contract changes, MINOR for
compatible features, and PATCH for compatible fixes. While below 1.0.0, the
interface is experimental; document breaking changes and deliberately choose the
next version. A release never changes the meaning of an already published version.

Documentation-only corrections and compatibility checks that require no extension
changes do not require a version bump. Record notable changes under Unreleased;
routine wording corrections can stay in `docs:` commits.

## Prepare an approved release

Start from a clean branch with current tests passing and full release tags fetched
(`git fetch --tags`). Preview an explicit increment, then update version files:

```sh
uvx --from commitizen==4.19.2 cz bump --increment PATCH --dry-run --check-consistency
uvx --from commitizen==4.19.2 cz bump --increment PATCH --version-files-only --check-consistency
```

Use MINOR or MAJOR when appropriate. The version-files-only command changes files
without creating a commit or tag. Review the diff.

Move only shipped Unreleased notes into `## [X.Y.Z] - YYYY-MM-DD` with the actual
release date, newest first; retain pending work in Unreleased. Add/update comparison
links between release tags and point Unreleased to `compare/vX.Y.Z...HEAD`.
Keep the notes curated: automatic changelog generation is disabled, so do not run
`cz changelog` or `cz bump --changelog` against this file.

Run the repository checks, stage the changed version files and changelog explicitly,
then create a `chore(release): X.Y.Z` commit. Review/merge through the usual process.
Only after release approval, tag that reviewed release commit with `vX.Y.Z` and
push that specific tag. Tag creation, package publication and deployment remain
explicit actions; this policy workflow only validates and has read-only permissions.

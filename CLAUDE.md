# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**wpsr** is a command-line word puzzle solver: it filters word lists, finds
anagrams, generates words from a string of letters and solves Letters Boxed
puzzles. It ships one crate, `wpsr` (library `lib_wpsr` and the `wpsr` binary),
to crates.io. The word lists are bundled with the crate.

## Architecture

```
crates/wpsr/
├── src/
│   ├── main.rs, lib.rs
│   ├── cli.rs, cli/         # Cli + Commands: alpha, list, anagram, boxed, words
│   ├── boxed.rs, boxed/     # Letters Boxed: shape and solution
│   ├── anagram.rs, words.rs, word_filters.rs, error.rs
├── tests/
│   ├── cli_tests.rs         # trycmd snapshots of the CLI
│   └── cmd/*.trycmd
├── words/                   # bundled word lists (.slb and .txt)
└── release.toml, release-hook.sh
word-originals/                  # original word lists
```

- `deny.toml` (workspace root) is the single source of truth for advisory
  ignores and license policy. `.cargo/audit.toml` is derived from it by
  `jci-audit sync`: never edit it by hand.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and `crates/wpsr/CHANGELOG.md` are generated from the Conventional
  Commit titles: do not edit them.

## Development commands

```bash
cargo fmt --all -- --check                              # rustfmt.toml: max_width 100
cargo clippy --all --tests --all-features -- -D warnings
cargo nextest run --workspace --all-features            # `cargo test` runs the same tests
cargo test --doc
cargo audit -D warnings                                 # reads .cargo/audit.toml
cargo msrv verify                                       # workstation tool
```

Regenerate the CLI snapshots after an intentional CLI change:
`TRYCMD=overwrite cargo test -p wpsr --test cli_tests`, then read each diff.

## Repository-specific rules

- Edition 2024. `rust-version` is 1.85, set once in the workspace
  `Cargo.toml`: keep it in step with the `min_rust_version` pipeline parameter
  in `.circleci/config.yml` and the `rust-1.85+` badge URL in both READMEs.
- Tag prefix: crate `wpsr-v<VERSION>`. The root `release.toml` consolidates the
  release commits and signs the commit and tag.
- A release rewrites the `wpsr x.y.z` text in
  `crates/wpsr/tests/cmd/version.trycmd`: do not edit those version strings by
  hand.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate). Release calculates versions before an approval gate, then
`toolkit/release_crate` and `toolkit/release_prlog`. A pull request runs
`verify_commit_signatures`, which reads `pcu.toml` from `main`, the required and
optional builds, the common tests, the doc build, idiomatic Rust (fmt and
clippy) and the security audit; `main` adds SonarCloud.

# .github

Shared settings for the [enigmabyte-hq](https://github.com/enigmabyte-hq) repositories.

## Security policy

[`SECURITY.md`](SECURITY.md) is the security policy for every public enigmabyte-hq repository that has
none of its own. GitHub shows it on each repository's Security tab.

## Workflows

- [`rust-crate-ci.yml`](.github/workflows/rust-crate-ci.yml) — CI for the Laravel for Rust crates:
  `cargo fmt`, clippy and a warning-free docs build; the test suite on SQLite, PostgreSQL 19,
  MySQL 9.7 and MariaDB 12.3; and `cargo check` on the oldest supported Rust. A crate calls it from
  its own `ci.yml`, pinned to a full commit SHA of this repository (usage is at the top of the file).
- [`rust-crate-mutants.yml`](.github/workflows/rust-crate-mutants.yml) — mutation testing with
  `cargo-mutants`. A crate calls it from its own `mutants.yml`, which stays manual
  (`workflow_dispatch`), so it only runs when started by hand.

Release and publishing workflows stay in each crate, because they use that crate's own
environment and secrets.

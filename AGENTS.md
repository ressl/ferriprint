# Working on Ferriprint

Work from `public-development`. Read [the public workflow](docs/repository-workflow.md)
and [contribution guide](CONTRIBUTING.md). Preserve the separation between
the public repository and historical private development.

## Where to start

- For installation and upgrade changes, use [the release guide](docs/release-and-installation.md) and `install/`.
- For printer behaviour, review the [compatibility matrix](docs/compatibility.md), `src/` and `tests/`. Preserve the native CUPS queue as the renderer.
- `build.rs` selects files for the embedded source archive. A new tracked file may need an explicit entry. Keep driver packages, real PPDs and job data out of the tree.

## Check the result

Run `cargo fmt --all -- --check`, `cargo clippy --locked --all-targets -- -D warnings`
and `cargo test --locked --all-targets` as appropriate. For changes to packaged
files, build from a clean commit and follow the extract-and-verify steps in
`.github/workflows/ci.yml`. See [non-printing acceptance](docs/nonprinting-acceptance.md)
before testing. Report simulated and physical printer results separately.

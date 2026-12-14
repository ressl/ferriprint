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

## Documentation and releases

Keep the example in [README.md](README.md) and the unreleased section in [CHANGELOG.md](CHANGELOG.md) current. Stage the changed guides, then follow the [index refresh instructions](https://github.com/ressl/.github/blob/9b3abcb83ca5d36ce42f20208f8bea1dc4857e49/project-checks/README.md) to update `llms.txt`. Preserve its curated introduction.

Use a [Semantic Versioning](https://semver.org/) tag such as `v1.2.3` or `v1.2.3-rc.1` for new releases. The Linux release workflow checks the version against Cargo.toml and signs SHA256SUMS after the package tests. Run **Release verification** manually to preview the inventory and checksums without publishing. Leave releases to the maintainer.

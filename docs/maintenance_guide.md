# Software Maintenance Guide

How to set up a development environment for this project.

## Requirements

- [Rust](https://rustup.rs/), the latest stable version
- [uv](https://docs.astral.sh/uv/), for the Python package and the integration tests
- [cargo-deny](https://embarkstudios.github.io/cargo-deny/), to check dependencies: `cargo install --locked cargo-deny`
- [dist](https://axodotdev.github.io/cargo-dist), only needed to change how releases are built

## Running

```sh
cargo run -- --check
```

Arguments after `--` go to `uv-align`. It works on `pyproject.toml` and `uv.lock` in the current folder, or in the folder given with `--path`, so it can check its own `pyproject.toml`. To run it the way it's installed from PyPI:

```sh
uv sync --extra dev
uv run maturin develop --release
uv run uv-align --check
```

## Testing, Linting and Formatting

CI runs these on every pull request:

```sh
# Check dependencies' licences and known vulnerabilities
cargo deny check

# Format code (add --check to only report problems)
cargo fmt

# Lint code
cargo clippy --all-targets -- -D warnings

# Run tests
cargo test
```

The integration tests run the tool on each folder in `tests/fixtures/` and compare the result with its `pyproject.toml.expected`. To run one yourself:

```sh
uv run uv-align --path tests/fixtures/sample-one -y
diff tests/fixtures/sample-one/pyproject.toml tests/fixtures/sample-one/pyproject.toml.expected
git checkout tests/fixtures
```

## Building Documentation

```sh
cargo doc --no-deps --open
```

This guide is part of the documentation. Its source is `docs/maintenance_guide.md`.

## Releasing

Change the version in `Cargo.toml`, run `cargo build` to update `Cargo.lock`, add the changes to `CHANGELOG.md`, and merge it. Pushing a version tag then builds the installers and publishes the wheels to PyPI:

```sh
git tag v0.2.2
git push origin v0.2.2
```

## Changing the Release Workflow

`.github/workflows/release.yml` is generated, so don't edit it by hand. Change `dist-workspace.toml`, then run:

```sh
dist generate
```

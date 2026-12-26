# uv-align

A command-line tool that updates the version constraints in `pyproject.toml` to the versions that `uv` resolved in `uv.lock`. It's written in Rust and also published to PyPI, built with maturin.
Repository files such as the CI workflows come from [template-rust](https://github.com/javidahmed64592/template-rust). This project has its own copies, so copy changes across by hand.
The workflows use the shared actions in [actions-template-rust](https://github.com/javidahmed64592/actions-template-rust) at `@main`, so change what a job does there.

## Layout

- `src/main.rs` - The steps: check the paths, optionally run `uv lock --upgrade`, compare, show the changes, ask, and write
- `src/cli.rs` - Command-line arguments (`clap`)
- `src/pyproject.rs` - Reads dependencies from `pyproject.toml` and writes new versions into it
- `src/lockfile.rs` - Reads the resolved versions from `uv.lock`
- `src/lib.rs` - The dependency types, name normalisation, matching, working out the changes, and running `uv`
- `tests/fixtures/` - Projects that the integration tests run the tool on, each with the `pyproject.toml.expected` it should produce
- `.github/actions/run-fixture-test/` - Runs the tool on one fixture and compares the result
- `pyproject.toml` - The Python package, which maturin builds from the Rust binary
- `docs/maintenance_guide.md` - Development guide, included in the published documentation

## Rules That Are Easy to Break

- **It never changes `uv.lock`.** Only `uv` does, when `--upgrade` runs `uv lock --upgrade`.
- **`pyproject.toml` is edited with `toml_edit`,** so comments, formatting, operators, upper bounds and markers stay as the user wrote them. Only version numbers change.
- **Names are matched after PEP 503 normalisation,** and as whole names: `pytest` must not match `pytest-cov`. A dependency in several groups is updated everywhere it appears.
- **The exit codes are part of the interface:** 0 for success (and in sync with `--check`), 1 for errors (and out of sync with `--check`), 2 for invalid paths or arguments, 126 when `uv lock --upgrade` fails, and 127 when `uv` isn't installed.
- **The Python package's version comes from `Cargo.toml`.** `pyproject.toml` doesn't have one.
- **Pushing a version tag publishes a release and the PyPI package.** Merging doesn't.
- **The job names in `.github/workflows/` are required checks on GitHub,** and the same in every Rust repository, apart from those in `integration.yml`. Renaming one blocks every pull request. The rulesets are in [actions-template-rust](https://github.com/javidahmed64592/actions-template-rust).
- **`.github/workflows/release.yml` is generated.** Change `dist-workspace.toml` and run `dist generate` instead of editing it. CI fails if they don't match.
- **The IDs in `Cargo.toml` and `wix/main.wxs` must match,** and every project needs its own. Windows treats applications with the same IDs as one application.

## Commands

```sh
cargo run -- --check                         # Compare this project's own files
cargo test                                   # Run tests
cargo clippy --all-targets -- -D warnings    # Linting
cargo fmt                                    # Formatting
cargo deny check                             # Check dependencies
cargo doc --no-deps --open                   # Build and open the documentation
dist generate --check                        # Check that the release workflow is up to date
uv run maturin develop --release             # Install the Python package into .venv
```

## Conventions

- Doc comments on everything, including modules and tests. `missing_docs` is a warning, and CI treats warnings as errors.
- Errors are `anyhow::Result`, with context that names the file.
- Changes for users go in `CHANGELOG.md`, in the Keep a Changelog format.
- The version must match in `Cargo.toml` and `Cargo.lock`.

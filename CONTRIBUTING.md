# Contributing to HACL*

Thanks for helping improve HACL*. This repository is the research home for the
verified HACL*, ValeCrypt, and EverCrypt codebases, so contributions should keep
proof artifacts, generated C snapshots, and documentation changes easy to review.

## Before You Start

- Read `CODE_OF_CONDUCT.md` before opening an issue or pull request.
- Check `README.md` for the project overview and `SECURITY.md` for security
  reporting expectations.
- For code or proof changes, read `PULL_REQUEST.md` before editing generated
  files under `dist/` or hint files under `hints/`.
- Use a branch with a focused name, such as `feature/new-proof-helper` or
  `docs/api-note`.

## Development Setup

HACL* builds rely on the Project Everest toolchain, including F*, KaRaMeL, Vale,
OCaml tooling, Make, and standard C toolchains. The repository also includes Nix
and Docker-based workflows for contributors who prefer those environments.

Useful setup references:

- `README.md` describes the HACL*, ValeCrypt, and EverCrypt components.
- `.github/workflows/nix.yml` shows the Nix build used by CI.
- `.docker/` and `build_local.sh` contain the local container build path.
- `doc/README.md` describes the Sphinx dependency for documentation builds.

After installing the toolchain, run the narrowest command that covers your
change:

```bash
make all
make test
make ci
make min-test
```

Documentation-only changes usually do not require a full cryptographic build.
For docs under `doc/`, install the Sphinx theme noted in `doc/README.md` and run
the documentation build from that directory:

```bash
cd doc
make html
```

## Project Layout

- `code/` contains HACL* Low* implementations and algorithm-specific code.
- `specs/` contains specifications and ML-oriented tests.
- `vale/` contains Vale source used for verified assembly implementations.
- `providers/` contains provider integrations such as EverCrypt.
- `dist/` contains generated C, WebAssembly, and packaging snapshots.
- `hints/` contains F* hint files used to keep verification stable.
- `tests/` and `code/tests/` contain handwritten and generated test inputs.
- `doc/` contains the Sphinx documentation source.

## Making Changes

- Keep pull requests small and focused on one algorithm, proof, test, build, or
  documentation topic.
- Do not commit unrelated `dist/` or `hints/` churn. Follow `PULL_REQUEST.md`
  when those files need to change.
- Prefer source changes in `code/`, `specs/`, `vale/`, or `providers/` first,
  then regenerate only the generated output required for the pull request.
- Add or update tests when behavior, generated output, or public APIs change.
- Add a `CHANGES.md` entry when the change adds a feature, changes a public API,
  or affects performance. Proof maintenance and small documentation fixes usually
  do not need a changelog entry.

## Code Style

- Keep F*, Low*, Vale, C, OCaml, shell, and documentation edits consistent with
  nearby files.
- Use descriptive names for algorithms, modules, proof helpers, and generated
  artifacts.
- Avoid broad formatting-only changes unless the pull request is explicitly
  about formatting.
- Keep comments useful for maintainers who need to understand proof structure,
  generated-code decisions, or platform-specific behavior.
- For shell scripts, prefer portable commands and keep scripts executable when
  they are meant to be run directly.

## Verification and Tests

Run the smallest validation that proves your change:

- Documentation: `git diff --check` and, for `doc/`, `make html`.
- Proof or source updates: the relevant `*-verify` target where possible.
- Generated C updates: regenerate and review the relevant `dist/` diff.
- Broad changes: `make ci`, which runs the staged Vale, build, and test paths
  used by this repository.

Before opening a pull request, run:

```bash
git status
git diff --check
```

Review the staged diff carefully, especially changes under `dist/` and `hints/`.

## Pull Requests

- Fill out `pull_request_template.md` and mark "Documentation Update" for
  documentation-only changes.
- Mention the exact validation commands you ran and any commands you could not
  run locally.
- Explain why any `dist/` or `hints/` files are included.
- Keep the branch up to date with `main` and resolve generated-file conflicts
  using the workflow in `PULL_REQUEST.md`.

HACL* maintainers review pull requests once CI is green and the change has the
required approvals.

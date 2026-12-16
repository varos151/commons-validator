# CI/CD Pipeline Report (Lab 1)

This report describes the CI/CD pipeline defined in [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) for our fork of Apache Commons Validator, and how it supports build reproducibility and code quality.

## Triggers

The workflow `CI/CD Pipeline` runs on:

- every `push` to `master`/`main`;
- every `pull_request` targeting `master`/`main`, so a change is verified **before** it is merged;
- `workflow_dispatch`, to re-run it manually from the Actions tab.

A `concurrency` group cancels older runs of the same branch or PR, so feedback always refers to the latest commit.

## Stages

| Job | What it does | Fails when |
|---|---|---|
| `build-and-test` | Compiles the library and runs the whole JUnit suite (`mvn clean verify`, ~2,650 tests). Surefire reports are uploaded as an artifact even when tests fail. | a test fails or the code does not compile |
| `static-analysis` | Runs the Apache quality gates: **RAT** (license headers), **japicmp** (binary/source API compatibility with the last release), **Checkstyle**, **SpotBugs**, **PMD** and **Javadoc** with `doclint=all`. | any rule is violated |
| `package` | Runs only if both previous jobs pass (`needs:`). Builds the JAR once and stores it as the artifact `commons-validator-<commit SHA>` for 30 days. | packaging fails |

`build-and-test` and `static-analysis` run **in parallel**, so the total time is close to the slowest of the two instead of their sum.

## Build reproducibility

- **Ephemeral, standardized runners:** every job starts on a fresh `ubuntu-latest` VM, so the result does not depend on any developer's machine ("works on my machine" is avoided).
- **Pinned toolchain:** the JDK is fixed to Temurin 21 through `actions/setup-java`; actions are referenced by explicit major versions.
- **Declarative build:** all dependency and plugin versions are pinned in `pom.xml` (inherited from `commons-parent`), and the compiled bytecode targets Java 8, so the same sources always produce the same output.
- **Dependency cache:** `setup-java` with `cache: maven` caches `~/.m2` keyed on the hash of `pom.xml`. The cache is invalidated automatically when dependencies change, so it speeds up builds without hiding dependency changes.
- **Build once, keep the artifact:** the JAR produced by `package` is tagged with the commit SHA, so every artifact can be traced back to the exact source it came from. Later stages (Docker, Lab 2a) reuse this pipeline instead of rebuilding differently.
- **Local equivalence:** the same commands run locally:
  ```bash
  mvn clean verify                       # build + tests
  mvn                                    # full default goal: tests + all quality gates
  ```

## Code quality

- **Regression prevention:** the full test suite runs on every push and PR, so a change that breaks existing behaviour is detected immediately.
- **Static analysis:** SpotBugs and PMD detect likely bugs (null dereferences, bad equals/hashCode, unused code); Checkstyle enforces a consistent style.
- **API stability:** japicmp fails the build if a change breaks compatibility with the previous public release, which protects library users.
- **Documentation quality:** Javadoc with `doclint=all` rejects broken or incomplete documentation.
- **Traceability:** test reports are archived for every run, which makes failures easy to diagnose.

## Security considerations

- **Least privilege:** the workflow declares `permissions: contents: read`; the `GITHUB_TOKEN` cannot write to the repository.
- **No persisted credentials:** `actions/checkout` uses `persist-credentials: false`, so the token is not left in the local git config for later steps.
- **No secrets:** this pipeline needs no secrets. The Docker publishing workflow (Lab 2a) will read its credentials only from encrypted GitHub repository secrets.
- **Timeouts:** each job has a `timeout-minutes` limit, so a hanging build cannot consume runner time indefinitely.

## Changes to the upstream workflows

The upstream `maven.yml` builds on a matrix of seven JDKs on every push. We kept it, but it now runs **only on demand** (`workflow_dispatch`) as a compatibility check, so that `ci.yml` is the single main pipeline. The upstream CodeQL, dependency-review and Scorecards workflows are unchanged; they will be analysed in the security labs (Labs 7-8).

## Self-audit

| Practice | Status |
|---|---|
| Runs on push and pull request | ✅ |
| Automated test suite | ✅ |
| Static analysis gates | ✅ |
| Least-privilege token | ✅ |
| Artifact traceable to commit | ✅ |
| Actions pinned to commit SHA | ⏳ planned for Lab 7 (currently major version tags) |
| Coverage and mutation testing | ⏳ planned for Lab 4 (JaCoCo, PiTest) |

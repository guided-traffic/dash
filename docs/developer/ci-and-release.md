# CI and release

## Test and Release (`.github/workflows/release.yml`)

On every pull request and push to `main`, on the organisation's self-hosted runners. Every job runs
a make target; `semantic-release` needs every verification job ([ADR 0003](../adr/0003-test-and-ci-policy.md) D4).

| Job | Runs |
|---|---|
| Code Linting | `make lint generate-check` |
| GoSec Security Scan | `make gosec` |
| Vulnerability Check | `make vuln` |
| Cyclomatic Complexity | `make cyclo` (report in the summary) |
| Malware Scan (Source Code) | ClamAV over the checkout |
| Unit Tests | `make test-unit-coverage` |
| Integration Tests (envtest) | `make test-integration-coverage` |
| Frontend | `make frontend-install frontend-generate-check frontend-lint frontend-test-coverage frontend-build` |
| Helm Chart | `make helm-lint helm-template helm-unittest helm-kubeconform` |
| Combined Coverage Report | `make coverage-report`; the sticky PR comment; the badge on `main` |
| Container Malware Scan (backend, frontend) | build, Trivy (CRITICAL/HIGH fails), `hack/no-shell.sh`, the image saved for e2e |
| End-to-End Tests | `make e2e E2E_BUILD=false` with the scanned images |
| Release Tooling | `npm ci`, `npm audit signatures`, `make test-release-tooling` (every plugin loads, the notes render) |
| Semantic Release | on `main` after all of the above, with the GitHub App's token |

Every job with Node.js, the two release jobs included, runs the major of `NODE_VERSION`, which
Renovate moves in a pull request of its own ([ADR 0006](../adr/0006-one-version-of-every-tool.md) D1);
never an alias like `lts/*`, which moves without one. Node 26 loads `libatomic1`, which the runner image
lacks, so each of these jobs installs it before `setup-node`.

## Release Docker & Helm (`.github/workflows/build.yml`)

On a published release: both images to Docker Hub as `guidedtraffic/dash-backend` and
`guidedtraffic/dash-frontend` (semver tags, `latest`, SBOM, provenance, Docker Scout), then the chart
packaged at the release's version and merged into the index on `gh-pages`, served at
`https://guided-traffic.github.io/dash/`.

## Renovate (`.github/workflows/renovate.yml`, `renovate-generate.yml`, `renovate.json`)

Daily at 02:00 Europe/Berlin with the GitHub App's token, and again after every green Test and Release
run on one of its own `renovate/` branches, so a green pull request is merged within minutes; one run at
a time. Minor and patch updates come in one pull request per lock file: `renovate/go-modules`,
`renovate/frontend-npm`, `renovate/release-tooling`, `renovate/icon-packs`. A major comes alone, once it
is seven days old, and merges itself too; the release tooling takes its majors into its one pull request.
Renovate writes the lock files with npm 11, the npm of Node 26 (ADR 0014 D5); that constraint moves by
hand with a Node.js major.

After a check that failed, its failed jobs run once more, once. When an update of the Makefile or
`backend/go.mod` changes what `make generate` writes, `renovate-generate.yml` pushes the generated code to
the branch. A pull request that is still red then needs a person: read the failing step, and bring the
update to `main` with the change it needs; Renovate closes its own pull request on the next run. The icon
catalogues always need one ([icons.md](icons.md)).

The rules are [ADR 0006](../adr/0006-one-version-of-every-tool.md) D4 as amended by
[ADR 0014](../adr/0014-renovate-one-pull-request-per-lock-file-a-run-after-every-green-check.md).

The release tooling at the root pins `semantic-release`, `@semantic-release/git`,
`@semantic-release/github` and the `conventionalcommits` preset. The commit analyzer and the
release-notes generator are the versions semantic-release brings: a root pin of either shadows them,
as `@semantic-release/release-notes-generator` 14 did with `conventional-changelog-writer` 8 against
the preset's need for writer 9. `npm ls conventional-changelog-writer --all` shows one version.

## Secrets and settings

The organisation secrets `APP_CLIENT_ID`, `APP_PRIVATE_KEY` and `DOCKERHUB_PAT` are visible to the
repository, and `gh-pages` with Pages exists (verified 2026-10-26). **Open:** no ruleset protects
`main` yet — the required checks can be named after the first run; the Docker Hub repositories
`guidedtraffic/dash-backend` and `-frontend` did not exist on 2026-10-26, and whether the first
release's push creates them is not verified.

## Commits

Conventional commits, no apostrophe in a message (semantic-release reads them). `feat` releases a
minor, `fix` a patch; dependency updates are `fix` so a release ships them, GitHub Actions `chore`.

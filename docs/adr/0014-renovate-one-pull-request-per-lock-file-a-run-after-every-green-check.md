# ADR 0014: Renovate: One Pull Request per Lock File, a Run After Every Green Check

## Status

Accepted 2026-11-08 (the owner: the Renovate pull requests should land on `main` and run through
better from now on). Amends [ADR 0006](0006-one-version-of-every-tool.md) D4. **Built** 2026-11-08
in [renovate.json](../../renovate.json), [.github/workflows/renovate.yml](../../.github/workflows/renovate.yml)
and [.github/workflows/release.yml](../../.github/workflows/release.yml). Verified:
`renovate-config-validator --strict` (Renovate 44.222.4) accepts the file; a local dry run
(`--platform=local --dry-run=lookup`) of `main` before this change, with this configuration, put the
open minor and patch updates into `renovate/go-modules` (four modules) and `renovate/frontend-npm`
(Angular, vitest, Playwright) and listed no update of `k8s.io/kube-openapi`. **Not verified:** the run
after a check (D2) has not run on GitHub yet.
**Amended** 2026-12-07: D5, Renovate writes lock files with npm 11. Verified: `renovate-config-validator
--strict` (Renovate 45) accepts the file; npm 11.21.3 writes the root lock file for semantic-release
26.0.1, and npm with `--allow-remote=none` (npm 12's default) fails on it with the error of #57.
**Not verified:** the next Renovate run on GitHub.
**Amended** 2026-12-21 (the owner: Renovate merges by itself whatever passed the pipeline, a major after
seven days): D1 and D5 amended, D2 corrected, D6 to D9 new; ADR 0006 D4 is marked. Built in
[renovate.json](../../renovate.json), [renovate.yml](../../.github/workflows/renovate.yml),
[renovate-generate.yml](../../.github/workflows/renovate-generate.yml) and
[verify-release-tooling.mjs](../../hack/verify-release-tooling.mjs). Verified: the validator (Renovate
45.44.5, `--strict`) accepts the file; a local dry run puts the four release tooling updates, two of them
majors, into `renovate/release-tooling`, a Node.js major of the Containerfile and the workflows into
`renovate/major-node`, and proposes no npm constraint. Verified on GitHub the same day: the
generated code of #67 was pushed to its branch, its checks ran again and Renovate merged it two minutes
after they passed (D8); the failed job of #122 ran once more and not a third time, and its end started
the next workflow run (D7); the tags of `trivy-action` come from `git ls-remote` (D9). **Not verified:** a
green run waiting while a later check fails (D2), and a major merged by itself after its seven days (D6).

## Context

On 2026-11-08 thirteen Renovate pull requests were open, #1 and #32 to #44; on 2026-10-28 the owner
had already brought sixteen of them to `main` by hand (`1548a72`). Verified in the repository and its
runs:

- Release Tooling failed on twelve of them, and on nine of those it was the only failure. The job set
  up Node from `lts/*`; the alias had moved to Node 26, which exits 127 on the runner without
  `libatomic1`. Nothing in the repository had changed.
- Ten of them rewrote `backend/go.sum` or `frontend/package-lock.json`. A merge puts the others in
  conflict; Renovate rebases them on its next run, and it runs once a night (three minutes). So at most
  one update per lock file reached `main` a day.
- The repository does not allow auto-merge and no rule protects `main`, so `platformAutomerge` has no
  effect: Renovate merges a green pull request itself, on its next run. A pull request green at eight
  in the morning waits until the next night.
- On 2026-11-05 GoSec and the end-to-end tests of #39 and #40 ended after 12 to 18 minutes without a
  conclusion on their steps and without a log. **Not verified:** the cause. The checks of four pull
  requests (#1, #38, #39, #40) started within two minutes of each other, each with fifteen jobs on the
  self-hosted runners, and that day's Renovate run took 293 minutes; contention is the likely reason.

On 2026-12-21 most minor and patch updates came through by themselves within hours, but six pull
requests stood open, the oldest since 2026-11-16, each for a reason of its own:

- #57, the majors of the semantic-release plugins: green, and waiting for a person as D1 said.
- #119, semantic-release 26.0.3: it requires `@semantic-release/github` 13, the major that #57 held
  back. npm 11.21.3, updating the lock file without that major, drops `@semantic-release/commit-analyzer`
  from it and `npm ci` refuses the branch (reproduced; with both majors in the same change it does not).
- #92, npm 12 for the constraint of D5: Renovate updates its own configuration too, against D5.
- #75, haproxy-ingress 0.16.4: the Ubuntu mirror answered 404 for one package on 2026-11-26. Nothing
  runs a failed check again, and D2 starts no run after one.
- #67, oapi-codegen 2.9.0: the generated code carries the generator's version, so `make generate-check`
  fails on every new version of it.
- #116, Kubernetes 0.38: four calls deprecated, which the linter refuses. This one needed a person.

Three failures showed nowhere: `trivy-action` was never looked up, because the IP allow list of the
`aquasecurity` organisation refuses the App's token on the GitHub API; the icon catalogues were never
proposed, because their window ended at six on Monday morning and GitHub started the nightly run between
07:30 and 16:00 on every Monday since 2026-11-02; and three times a run after a green check was thrown
out of the queue by the skipped run of a later check that was not green.

## Decision

**D1 — One pull request per lock file for minor, patch and digest updates.** `Go modules` for the
Go modules (`golang.org/x` stays with the Go version group of ADR 0006 D4); `Frontend npm` for
`frontend/package.json`, Angular's minors and patches included; `Release tooling` for the root
`package.json`; `Icon packs` as before. A major stays a pull request of its own; an Angular major keeps
the `Angular` group. *(Amended 2026-12-21: a major no longer waits for a person, D6. `Release tooling`
takes the majors into its one pull request, and every update of it waits seven days: semantic-release
and its plugins require each other's majors.)*

**D2 — Renovate runs again after every green Test and Release run on one of its own branches**, beside
the nightly run: a `workflow_run` trigger for branches `renovate/**` of this repository, a run only on
`success`, one run at a time. A green pull request is merged minutes after its last check, and the run
rebases what that merge put in conflict, whose checks start the next run. *(Corrected 2026-12-21: a run
after a check that was not green has a concurrency group of its own. In the shared one it replaced the
green run that waited there, since a group holds one.)*

**D3 — `k8s.io/kube-openapi` is never updated by itself.** It moves with the Kubernetes modules, at the
commit their release requires (`go mod tidy`). Its own commits run ahead: #1 (`5bee61f`) needs
structured-merge-diff v7 while `k8s.io/apimachinery` v0.37.2 builds against v6, and the backend does not
compile.

**D4 — Every job with Node.js runs the major of `NODE_VERSION`**, the release jobs included, never an
alias like `lts/*`: the one Node of ADR 0006 D1, moved by Renovate in a pull request that CI tests.

**D5 — Renovate writes lock files with npm 11** (`"constraints": {"npm": "^11"}`), the npm that Node 26
ships and that CI and a local install run. Without the constraint Renovate installed the newest npm,
12.2.2, whose default `allow-remote=none` refuses the registry tarball of a package that declares
`bundleDependencies` under `--package-lock-only` (npm/cli#9800; no npm release carries a fix on
2026-12-07). semantic-release 26 brings npm 12 through `@semantic-release/npm`, so its pull request
#57 failed with `EALLOWREMOTE` on `npm-12.2.2.tgz`, kept the old lock file, and `npm ci` refused the
branch. The constraint moves to the next major with the Node that ships it, by hand. *(Amended
2026-12-21: Renovate no longer proposes it, the `renovate-config` manager is off.)*

**D6 — A major merges itself like every other update, once it is seven days old** (amends ADR 0006 D4):
direct Go modules, the frontend's npm packages, base images, the Makefile pins and Node.js, whose major
moves in one pull request for the Containerfile and the workflows. The seven days are D4's of ADR 0006
for a Go minor: a broken or hijacked `x.0.0` is usually found in them. GitHub Actions stay as they were,
without the wait. The icon catalogues stay by hand
([supply-chain.md](../security/supply-chain.md)); the rule of the Makefile pins had turned their automerge
on, unseen while they were never proposed, and now leaves them out. By hand too stay majors of indirect Go modules, which move
with their parent.

**D7 — The failed jobs of a Renovate pull request run once more, once.** A `retry` job in
[renovate.yml](../../.github/workflows/renovate.yml) starts them after the first attempt failed, with
`GITHUB_TOKEN` and `actions: write`; the App has no permission for Actions.

**D8 — The generated Go code follows its generator.** On a pull request of Renovate that touches the
Makefile or `backend/go.mod`,
[renovate-generate.yml](../../.github/workflows/renovate-generate.yml) runs `make generate` and pushes
the difference to the branch. Two jobs: the one that runs the generator holds neither
the App's token nor git credentials, the one with the App's token runs nothing of the pull request and
applies the difference to the generated files only.

**D9 — The tags of `trivy-action` are read with git**, not through the GitHub API.

## Consequences

- One failing update holds its whole group. The group's checks name the failing step; the update is
  taken out with a `packageRule` or brought by hand, as #40 was.
- Every green check on a Renovate branch costs one Renovate run of about three minutes on the
  runners; a check that fails starts none, but runs its failed jobs a second time.
- With D6 nobody reads the notes of a major before it is released. What no check exercises reaches a
  release unseen; the release tooling check therefore loads every plugin of `.releaserc.json`.
  A failure on `main` still stops the release, which needs every job.
- Angular's migrations (`ng update`) do not run in a pull request of Renovate. An Angular major whose
  code needs them stays red and waits for a person, as does every update that needs a change by hand.
- A major of a Makefile tool whose Go module path carries the major (Helm, golangci-lint) cannot build
  under the old path, stays red and waits for a person.
- After a Node.js major the npm constraint of D5 is moved by hand.
- The run after a check holds the GitHub App's token, as the nightly run does. It runs the workflow
  of `main` and checks out `main`, never the pull request's code, and the condition on the head
  repository ignores a fork's branch that is named `renovate/` too; a pull request cannot start code
  of its own with the token.
- A pull request opened in the nightly run is usually on `main` the same morning, not one per night.
- The open pull requests that the change of 2026-11-08 brought to `main` are closed by Renovate itself
  on its next run (`- autoclosed`), #1 too, as D3 disables its update.

## Alternatives considered

- **`postUpgradeTasks` running `make generate` inside Renovate** (D8). Rejected: a few lines instead of a
  workflow, but Renovate hands the command the App's token (`GIT_CONFIG_*`, read in Renovate 45.44.5),
  which may write contents and workflows, so a hijacked generator could write to the repository.
- **Majors without a wait** (D6). Rejected by the owner: a fresh `x.0.0` would be in a release within
  the hour.
- **`allow-remote=all` in an `.npmrc` or in Renovate's npmrc** (D5). Rejected: it turns off npm 12's
  guard against remote tarballs to work around its bug, and Renovate would still write lock files
  with a different npm than CI.

- **A ruleset on `main` with required checks and auto-merge allowed**, so GitHub merges the moment the
  checks pass (`platformAutomerge`). Rejected for now: the owner pushes to `main` directly, which a
  ruleset would block without a bypass; it is a repository setting outside the code; and a pull request
  in conflict still waits for Renovate to rebase it.
- **An hourly schedule.** Twenty-four runs a day, nearly all with nothing to do, and still up to an hour
  per step.
- **Separate pull requests rebased whenever behind `main`.** Every merge rebases all the others and
  starts their checks at once: the load of 2026-11-05, and conflicts on the same lock files again.

## References

- [renovate.json](../../renovate.json), [.github/workflows/renovate.yml](../../.github/workflows/renovate.yml),
  [.github/workflows/release.yml](../../.github/workflows/release.yml)
- [docs/developer/ci-and-release.md](../developer/ci-and-release.md)

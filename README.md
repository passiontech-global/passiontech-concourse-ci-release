# passiontech-concourse-ci-release

Public release channel for [`passiontech-concourse-ci`](https://github.com/passiontech-global/passiontech-concourse-ci) (private source repo).

GitHub Actions builds the static `x86_64-linux-musl` and `aarch64-linux-musl` `ci-tool` and `ci-review` binaries from a source ref and publishes them as a public GitHub Release here.

## Releases

Each release contains:

| Asset | Contents |
|-------|----------|
| `ci-tool-linux-x86_64` / `ci-tool-linux-aarch64` | Raw static `ci-tool` binary (`chmod +x` and run) |
| `ci-tool-linux-x86_64.tar.gz` / `ci-tool-linux-aarch64.tar.gz` | Same `ci-tool` binary, tarred |
| `ci-review-linux-x86_64` / `ci-review-linux-aarch64` | Raw static `ci-review` binary (`run-code-review`, `triage`) |
| `ci-review-linux-x86_64.tar.gz` / `ci-review-linux-aarch64.tar.gz` | Same `ci-review` binary, tarred |
| `SHA256SUMS.txt` | Checksums for all 8 assets |

Container image (GHCR, multi-arch `linux/amd64` + `linux/arm64`, built when `docker/github-pr-resource/Dockerfile` exists on the source ref):

- `ghcr.io/passiontech-global/passiontech-concourse-ci-release/github-pr-resource:<version>` (without leading `v`, plus `latest` for non-prerelease builds)

After the first push, set the GHCR package visibility to **Public** once in GitHub Package Settings so Concourse `registry-image` can pull unauthenticated.

Install:

```sh
gh release download v0.1.0 \
  --repo passiontech-global/passiontech-concourse-ci-release \
  --pattern ci-tool-linux-x86_64 --clobber
chmod +x ci-tool-linux-x86_64
```

## Triggering a build

### Automation (repository_dispatch)

POST `event_type=build-release` — the same fields via `client_payload`:

```sh
gh api repos/passiontech-global/passiontech-concourse-ci-release/dispatches \
  -X POST -f event_type=build-release \
  -f 'client_payload[ref]=main' \
  -f 'client_payload[version]='     # empty = auto semver bump
```

Payload fields: `ref` (default `main`), `version` (empty → auto semver),
`prerelease` (default `false`), `runtime_only` (default `true`). The caller needs a token with `repo` scope on
this repository — e.g. a `push` workflow in the source repo can fire it on
every commit.

### Version (auto semver)

Empty `version` → computed by [git-cliff](https://git-cliff.org) over the
conventional commits since the last **stable** release:

| Commits since last release | Bump |
|----------------------------|------|
| `feat:` | minor |
| `fix:` | patch |
| `BREAKING CHANGE` / `!:` | major |
| anything else (`chore:`, `docs:`, `refactor:`, `perf:`…) | patch |

Each release body embeds a changelog grouped by type (generated from the
source repo git history via `cliff.toml`) plus the exact source sha it was
built from.

### Manual (workflow_dispatch)

```sh
gh workflow run release.yml \
  --repo passiontech-global/passiontech-concourse-ci-release \
  -f ref=main                     # auto semver bump
gh workflow run release.yml \
  --repo passiontech-global/passiontech-concourse-ci-release \
  -f ref=main -f version=v1.0.0   # explicit version
```

| Input | Default | Meaning |
|-------|---------|---------|
| `ref` | `main` | Source branch/tag/SHA to build |
| `version` | *(empty)* | Release tag. Empty → auto semver bump |
| `prerelease` | `false` | Mark release as prerelease |
| `runtime_only` | `true` | Build `ci-tool` without maintainer subcommands |

## Secrets

| Secret | Purpose |
|--------|---------|
| `SOURCE_REPO_TOKEN` | PAT with read access to the private source repo (contents only is enough — prefer a fine-grained PAT scoped to `passiontech-concourse-ci`) |

## How it works

`.github/workflows/release.yml`: checkout this repo (`meta/`) + source repo
(`source/`, full history) → install Zig (pinned by `source/mise.toml`) and
git-cliff (pinned by `meta/mise.toml`) → compute version + changelog via
`cliff.toml` → `zig build` (`x86_64-linux-musl` + `aarch64-linux-musl`, emitting `ci-tool` + `ci-review`) → smoke test → package →
`gh release create`.

Action references are pinned to commit SHAs. Runs are serialized via a
`concurrency` group.

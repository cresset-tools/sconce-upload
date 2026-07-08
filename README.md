# sconce-upload

A GitHub Action that uploads a database snapshot to a
[sconce](https://github.com/cresset-tools/sconce) repository — **zero stored
secrets**, authenticated by GitHub OIDC. The snapshot counterpart to
[`sconce-publish`](https://github.com/cresset-tools/sconce-publish) (which
publishes Composer packages).

It installs the prebuilt `sconce` binary (no Docker — a small, fast download)
and runs `sconce snapshot push`: it fetches a GitHub OIDC token, exchanges it at
`POST /oauth/ci-publish` for a short-lived publish token, and uploads the file as
the environment's new `latest` snapshot (single request for small files,
resumable chunks for large ones). The file is stored verbatim.

Pair it with [jibs](https://github.com/cresset-tools/jibs) to produce an
anonymized production dump on a schedule, then upload it here so developers and
CI can pull a production-shaped database from a single URL.

## Usage

The caller must grant `id-token: write`, and the target sconce repo needs a
**publish** CI policy whose claim matchers accept this workflow (see below).

```yaml
permissions:
  id-token: write
jobs:
  snapshot:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./produce-dump.sh          # writes ./nightly.jibsdump
      - uses: cresset-tools/sconce-upload@v1
        with:
          repo: acme/backend
          url: https://repo.example.com
          file: nightly.jibsdump
          environment: production
          # audience defaults to "sconce"
```

## Inputs

| Input         | Required | Default | Description |
| ------------- | -------- | ------- | ----------- |
| `repo`        | yes      | —       | Target sconce repository, as `<org>/<repo>`. |
| `url`         | yes      | —       | Base URL of the sconce wire server. |
| `file`        | yes      | —       | Snapshot file to upload (relative to the workspace). |
| `environment` | yes      | —       | Environment label the snapshot becomes the `latest` of. |
| `audience`    | no       | `sconce` | OIDC audience the repo's publish policy expects. |
| `version`     | no       | `latest` | sconce version to install (e.g. `0.4.0`); defaults to the latest release. |

## Setting up the publish policy (on the sconce side)

Create a **publish** CI policy for the repo, scoped by a claim so only this
workflow can mint a publish token:

```bash
sconce ci-policy add --repo acme/backend --provider github \
  --capability publish \
  --issuer https://token.actions.githubusercontent.com \
  --audience sconce \
  --claim repository=acme/backend --claim ref=refs/heads/main
```

`--audience` must equal the action's `audience` input. Tighten `--claim`
further (e.g. `workflow_ref=…`) to pin the exact workflow.

## Consuming the snapshot

- **Latest:** `GET /<org>/<repo>/snapshots/<env>/latest` → a short-lived
  presigned download. Requires a repo **read** token.
- **Pinned:** `GET /<org>/<repo>/snapshots/<env>/<digest>` — pull the exact
  bytes a given run produced (the `digest` the upload prints), for lockfile
  pinning or CI parity.

## Retention

Nightly uploads accumulate; dedup means an unchanged dataset re-stores for ~free,
but prune old ones to bound storage (the `latest` pointer is never pruned):

```bash
sconce snapshot prune --repo acme/backend --env production --keep 7
sconce gc   # reclaim freed blobs
```

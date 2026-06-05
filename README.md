# wharf-action

Reusable Gitea / GitHub Actions for repositories driven by
[apt-wharf](https://github.com/ophymx/apt-wharf). Replaces the inlined
`for dir in configs/*/` shell loops with three small composite actions:

| Action | Role |
| --- | --- |
| [`wharf-action/setup`](./setup/action.yml) | Downloads the apt-wharf release tarball and puts `cooper`/`staves`/`chandler`/`drayman` on PATH. |
| [`wharf-action/matrix`](./matrix/action.yml) | Enumerates `configs/*/`, detects each recipe (`cooper`/`staves`/`chandler`), emits a JSON matrix. |
| [`wharf-action/publish`](./publish/action.yml) | Runs one config: `validate` (always), then `discover` + `drayman reconcile` (when `mode=publish`). |

The split lets the CI fan out one job per package: failures are scoped,
parallelism comes for free, and logs read like a per-package report
instead of one shell loop spanning every config.

## At a glance

```yaml
jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.plan.outputs.matrix }}
      empty:  ${{ steps.plan.outputs.empty }}
    steps:
      - uses: actions/checkout@v4
      - id: plan
        uses: ophymx/wharf-action/matrix@v1

  publish:
    needs: plan
    if: needs.plan.outputs.empty == 'false'
    strategy:
      fail-fast: false
      matrix:
        pkg: ${{ fromJson(needs.plan.outputs.matrix) }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 0 }
      - uses: ophymx/wharf-action/setup@v1
      - uses: ophymx/wharf-action/publish@v1
        with:
          config-dir:           ${{ matrix.pkg.dir }}
          tool:                 ${{ matrix.pkg.tool }}
          backend:              aptly
          aptly-url:            ${{ secrets.APTLY_API_URL }}
          aptly-token:          ${{ secrets.APTLY_TOKEN }}
          github-token:         ${{ secrets.GH_PAT_TOKEN }}
          repo:                 my-repo
          publish-prefix:       'filesystem:my-endpoint:.'
          publish-distribution: stable
```

A full workflow including a separate `validate` fan-out stage (so every
package validates offline before any of them touch the network) is at
[`examples/publish.yaml`](./examples/publish.yaml).

## `setup` action

Downloads `apt-wharf_<version>_linux_<arch>.tar.gz` from a release host,
extracts the four CLIs, and prepends the install dir to `GITHUB_PATH`.
Caches under `RUNNER_TOOL_CACHE` so repeat invocations in the same
runner re-use the unpacked tree.

```yaml
- uses: ophymx/wharf-action/setup@v1
  with:
    version: 0.2.0   # or `latest` (default)
```

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | Version to install (`0.2.0` or `v0.2.0`); `latest` queries the release host's API. |
| `repo` | `ophymx/apt-wharf` | `<owner>/<repo>` to download from. Path shape is identical on GitHub, Gitea, and Forgejo. |
| `api-url` | `https://api.github.com` | Base URL of the release-host REST API. See "Non-GitHub release hosts" below. |
| `download-url` | `https://github.com` | Base URL the release tarball is downloaded from. |
| `github-token` | _empty_ | Optional token for the release-host API — recommended on shared runners to avoid unauthenticated rate limits, required for private release assets. Works against Gitea/Forgejo too. |

### Outputs

| Output | Description |
| --- | --- |
| `version`     | Resolved version (never `latest`). |
| `install-dir` | Directory added to PATH. |

### Non-GitHub release hosts

The releases REST endpoint shape (`/repos/<owner>/<repo>/releases/...`)
is shared by GitHub, Gitea, and Forgejo; only the base URLs differ.
Point `api-url` + `download-url` at your instance:

```yaml
# apt-wharf released on a Gitea or Forgejo instance
- uses: ophymx/wharf-action/setup@v1
  with:
    repo:         myorg/apt-wharf
    api-url:      https://gitea.example.com/api/v1
    download-url: https://gitea.example.com
    github-token: ${{ secrets.GITEA_TOKEN }}

# apt-wharf released on GitHub Enterprise Server
- uses: ophymx/wharf-action/setup@v1
  with:
    api-url:      https://ghe.example.com/api/v3
    download-url: https://ghe.example.com
```

## `matrix` action

Scans `configs-dir/*/` (default `configs`). For each subdirectory it
picks the first of `cooper.yaml`, `staves.yaml`, `chandler.yaml` and
emits a matrix entry:

```json
{ "name": "mypkg", "dir": "configs/mypkg", "tool": "cooper", "config": "configs/mypkg/cooper.yaml" }
```

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `configs-dir` | `configs` | Directory containing per-package subdirectories. |
| `paths` | _empty_ | Newline-separated explicit list of config dirs. When set, overrides the directory scan. Use this to drive a "changed configs only" build off a path-filter step. |

### Outputs

| Output | Description |
| --- | --- |
| `matrix` | JSON array of `{name, dir, tool, config}` objects. |
| `count`  | Number of entries. |
| `empty`  | `"true"` when the matrix is empty (gate downstream jobs on this — Gitea/GHA can't materialize a job with an empty matrix). |

## `publish` action

Operates on a single config directory. Assumes the apt-wharf CLIs are
on PATH — precede with `wharf-action/setup` unless your runner already
provides them. Steps:

1. Detect the recipe (or trust the `tool` input).
2. Run `<tool> validate <config>`. Always runs — it's cheap and offline.
3. If `mode=publish`: `<tool> discover -o <plan>.json <config>`.
4. If `mode=publish`: `drayman reconcile <plan>.json --backend <backend> [...]`.

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `config-dir` | _required_ | Single config directory, e.g. `configs/mypkg`. |
| `mode` | `publish` | `validate` (step 2 only) or `publish` (all steps). |
| `tool` | _auto_ | `cooper` / `staves` / `chandler`. Skip auto-detection; usually fed from the matrix output. |
| `github-token` | _empty_ | Read-only GitHub PAT for `cooper discover`. Exported as `GITHUB_TOKEN`. |
| `backend` | _empty_ | `aptly`, `reprepro-local`, or `reprepro-ssh`. Required when `mode=publish`. |
| `aptly-url` | _empty_ | Aptly API URL. |
| `aptly-token` | _empty_ | Aptly bearer token, exported as `APTLY_TOKEN`. |
| `repo` | _empty_ | Aptly repo name. |
| `publish-prefix` | _empty_ | Aptly publish prefix (e.g. `filesystem:my-endpoint:.`). |
| `publish-distribution` | _empty_ | Aptly publish distribution. |
| `drayman-extra-args` | _empty_ | Extra args appended to `drayman reconcile`, **one per line** (no shell quoting). Escape hatch for reprepro backends or any flag this action doesn't model. |
| `cooper-bin` / `staves-bin` / `chandler-bin` / `drayman-bin` | binary name | Override binary paths. |

### Outputs

| Output | Description |
| --- | --- |
| `tool`   | Detected / supplied tool. |
| `config` | Resolved recipe path. |
| `plan`   | Path to the generated `plan.json` (publish mode only). |

## Gitea Actions notes

These are vanilla composite actions and the workflow shape in
[`examples/publish.yaml`](./examples/publish.yaml) is the same one
GitHub Actions runs natively. Two Gitea-server caveats to be aware of:

- **Dynamic matrix from `fromJson(needs.X.outputs.Y)`** is a known
  Gitea server bug, not a wharf-action bug. Tracked at
  [go-gitea/gitea#25179](https://github.com/go-gitea/gitea/issues/25179);
  fix candidate in [go-gitea/gitea#36564](https://github.com/go-gitea/gitea/pull/36564).
  Until that lands on your Gitea instance, fan-out from `matrix` will
  not materialize.
- **Empty matrices** error in Gitea's expander even when the fix above
  is in place, so gate downstream jobs with
  `if: needs.plan.outputs.empty == 'false'`.

## Source-date-epoch and shallow clones

`staves` and `chandler` derive `source_date_epoch` from
`git log -n 1 -- <path>`. A shallow clone returns the workflow-trigger
commit's timestamp instead of the actual last-touch commit, perturbing
`build_inputs_hash` on every push and triggering drayman's auto-bump
treadmill. Use a full-history fetch in the checkout step.

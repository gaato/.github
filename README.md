# gaato/.github

Reusable GitHub Actions workflows and Renovate presets shared by [gaato](https://github.com/gaato)'s repositories.

## MoonBit canary

[`moonbit-canary.yml`](.github/workflows/moonbit-canary.yml) runs a repository's gates on the
`latest` (final), `1.0-rc` and `nightly` [ghcr.io/gaato/moonbit](https://github.com/gaato/moonbit-docker) images,
so a toolchain change shows up before the pinned CI moves to it.

```yaml
name: Canary

on:
  schedule:
    - cron: "17 21 * * *"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  canary:
    uses: gaato/.github/.github/workflows/moonbit-canary.yml@main
    with:
      gates: scripts/gates.sh
```

| Input | Default | |
|---|---|---|
| `gates` | (required) | Command run from the repository root. Use the same entrypoint as CI, so the two cannot drift apart. |
| `legacy-ref` | `""` | Full commit SHA for sources compatible with 0.10.22. Only used while `latest` reports that compiler. Leave empty where the current sources still work. |
| `setup` | `""` | Command run before the gates, e.g. `apt-get update && apt-get install -y --no-install-recommends jq`. |
| `uv` | `false` | Install [uv](https://docs.astral.sh/uv/). |
| `runs-on` | `ubuntu-26.04` | Runner label. |
| `timeout-minutes` | `40` | Per channel. |

Node.js is already in the images. `moon update` runs before `setup`.

## MoonBit dependencies in Renovate

Upstream adoption and release preparation follow
[MoonBit maintenance](docs/moonbit-maintenance.md).
[`moonbit-upstream-watch.yml`](.github/workflows/moonbit-upstream-watch.yml) opens the issue that
starts a round once a new release has its image. Final and RC reviews have separate
titles so that a new candidate cannot retitle a pending final review. The preset below is an
available dependency matcher; it does not replace reviewing upstream changes
and improving the repositories that use them.

[`moonbit.json`](moonbit.json) teaches Renovate to update the `"owner/name@version"` imports in
`moon.mod` from [mooncakes.io](https://mooncakes.io). Modules released from the same repository
are updated in one PR.

```json
{
  "extends": ["config:recommended", "github>gaato/.github:moonbit"]
}
```

## License

[Blue Oak Model License 1.0.0](LICENSE.md)

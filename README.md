<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>
<h1 align="center">Crossly CLI for GitHub Actions</h1>
<p align="center">Run the Crossly CLI in a workflow: publish listings, export inventory, check status.</p>
<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/official-integration.svg" alt="Official Crossly integration" height="28"></a><br>
  <a href="https://github.com/marketplace/actions/crossly-cli"><img src="https://img.shields.io/badge/GitHub%20Marketplace-Crossly%20CLI-2088ff?logo=github-actions&logoColor=white" alt="GitHub Marketplace"></a>
  <a href="https://github.com/crossly-dev/crossly-action/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-action" alt="License"></a>
</p>
<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/api-cli">Guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

## Quick start

Run Crossly from a workflow. The interesting use is treating your inventory as something a repository owns. The action is listed on the [GitHub Marketplace as "Crossly CLI"](https://github.com/marketplace/actions/crossly-cli).

Create a Personal Access Token in Crossly, store it as the repository secret `CROSSLY_PAT`, then:

```yaml
- uses: crossly-dev/crossly-action@v1
  with:
    token: ${{ secrets.CROSSLY_PAT }}
    args: listings publish --id ${{ github.event.inputs.listing }} --to ebay,poshmark
```

## Nightly export you can diff

```yaml
on:
  schedule: [{ cron: '0 3 * * *' }]

jobs:
  snapshot:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: crossly-dev/crossly-action@v1
        id: export
        with:
          token: ${{ secrets.CROSSLY_PAT }}
          args: inventory export
          json: true
      - run: echo '${{ steps.export.outputs.result }}' > inventory.json
      - run: git diff --stat inventory.json
```

A diff of yesterday's inventory against today's is the cheapest anomaly detector you will ever build.

## Inputs

| input | | |
|---|---|---|
| `args` | **required** | arguments to `crossly` |
| `token` | **required** | a PAT, **from a secret** |
| `version` | `latest` | which `@crossly/cli` to install |
| `json` | `false` | append `--json` so a later step can parse it |

## Exit codes are surfaced, not collapsed

| code | meaning | what to do |
|---|---|---|
| `0` | ok | |
| `2` | usage error | fix the `args` input |
| `4` | token rejected | rotate `CROSSLY_PAT` |
| `5` | missing scope | re-mint the token with the scope the command needs |

A workflow that reports all four as "failed" makes you guess which one it was.

## The token

Pass it from a secret. The action reads it from the **environment**, never from the command line - a token in `argv` is readable by every other process on the runner via `/proc`, and shows up in the log if anything runs `set -x`.

## Help

Questions or bugs: [support@crossly.net](mailto:support@crossly.net), [crossly.net/contact](https://crossly.net/contact), or open an issue here.

## Links

- [Crossly](https://crossly.net): list once, sell on eBay, Poshmark, Mercari, Depop, Etsy and more
- [Create a free Crossly account](https://crossly.net/register)
- [CLI guide](https://crossly.net/docs/api-cli)
- [All Crossly developer tools](https://github.com/crossly-dev)

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>

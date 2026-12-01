# BotsRated Guard

A composite GitHub Action that fails a CI job when a pinned MCP server or x402
endpoint changes its tool list, quoted price, or payTo versus BotsRated's latest
measurement.

It calls the public pin APIs only:

- `GET https://botsrated.com/v1/pin/lock?url=` to build a pin
- `POST https://botsrated.com/v1/pin/check` with up to 25 pins

The Action does not pay and does not hold funds. You set the rules (which
statuses fail the job). A change is a fact, not a finding about the seller.
Dispute a measurement at https://botsrated.com/disputes.

Free calls use the daily free-check quota. An optional API or toolkit key can
be passed from a secret in the caller repository. A toolkit key for one private
org is $9/month or 9 USDC per 30 days (up to 5000 calls per 30 days), as listed
at https://botsrated.com/llms.txt and `POST /v1/toolkit/buy/pin_ci`. Buying a
key is not part of this Action.

## Use it

```yaml
- uses: botsrated/guard-action@v1
  with:
    pins-file: .botsrated-pins.json
    # optional, from a secret in *your* repo
    api-key: ${{ secrets.BOTSRATED_KEY }}
```

Pin `@v1` for the current v1 line, or a release tag such as `@v1.0.0`, or a
commit SHA.

Create a pins file once and commit it:

```yaml
- uses: botsrated/guard-action@v1
  with:
    mode: lock
    url: https://mcp.example.com/mcp
    pins-file: .botsrated-pins.json
```

Or from your machine:

```bash
curl -sS "https://botsrated.com/v1/pin/lock?url=https://mcp.example.com/mcp" -o .botsrated-pins.json
```

The official lock document does not include `payTo`. If you want payTo checked,
add it yourself from the seller's own 402 answer.

### Inputs

| Input | Default | Meaning |
|---|---|---|
| `mode` | `check` | `check` compares pins; `lock` builds a pin for `url` and writes `pins-file` |
| `pins-file` | `.botsrated-pins.json` | Lock document, `{ "pins": [...] }`, or a pins array |
| `pins` | (empty) | Inline JSON, used instead of `pins-file` when set |
| `url` | (empty) | Required for `mode: lock` |
| `api-base` | `https://botsrated.com` | API origin |
| `api-key` | (empty) | Optional API or toolkit key. Pass from a caller secret. Do not commit it. |
| `fail-on-changed` | `true` | Fail when any pin status is `changed` |
| `fail-on-unreachable` | `false` | Fail when any pin status is `unreachable_at_last_check` |
| `fail-on-not-covered` | `false` | Fail when any pin status is `not_covered` |

Statuses come from `/v1/pin/check`: `match`, `changed`, `unreachable_at_last_check`, `not_covered`.

### Outputs

- `summary` — JSON counts from the check response
- `results` — JSON array of per-pin results

The runner needs `python3` (GitHub-hosted `ubuntu-latest` includes it).

## Marketplace listing copy

This repository is set up for a GitHub Marketplace listing. The listing is not
live until a published release is also submitted to the Marketplace.

**Name:** BotsRated Guard

**Short description:** Fail a CI job when a pinned MCP or x402 endpoint changes its tool list, quoted price, or payTo.

**Suggested categories:** Continuous integration, API management

**Icon / color (in `action.yml`):** git-compare / blue

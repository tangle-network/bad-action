# bad-action

GitHub Action for AI browser testing with [bad](https://github.com/tangle-network/browser-agent-driver).

## Quick start

```yaml
- uses: tangle-network/bad-action@v2
  with:
    api-url: ${{ vars.BAD_API_URL }}
    api-key: ${{ secrets.BAD_API_KEY }}
    suite: "your-suite-id"
```

## Run with a goal instead of a suite

```yaml
- uses: tangle-network/bad-action@v2
  with:
    api-url: ${{ vars.BAD_API_URL }}
    api-key: ${{ secrets.BAD_API_KEY }}
    url: "https://your-app.com"
    goal: "Sign up, verify email, check dashboard"
```

## Run on PR label

```yaml
on:
  pull_request:
    types: [labeled]

jobs:
  test:
    if: contains(github.event.pull_request.labels.*.name, 'browser-review')
    runs-on: ubuntu-latest
    steps:
      - uses: tangle-network/bad-action@v2
        with:
          api-url: ${{ vars.BAD_API_URL }}
          api-key: ${{ secrets.BAD_API_KEY }}
          suite: "checkout-flow"
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | Yes | | Browser Agent API key |
| `suite` | No | | Test suite ID |
| `goal` | No | | Plain English test goal |
| `url` | No | | Target URL (used with goal) |
| `browsers` | No | `chromium` | Browsers to test |
| `timeout` | No | `600` | Max wait seconds |
| `api-url` | Yes | | Browser Agent API endpoint |

## Outputs

| Output | Description |
|--------|-------------|
| `run-ids` | Comma-separated run IDs |
| `passed` | Whether all runs passed |
| `results-url` | URL to view results |

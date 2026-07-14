# README Review

A GitHub Action that scores your README quality on every pull request and posts a report card as a comment.

No AI keys needed. Pure heuristic scoring — fast, free, and transparent.

## Why

Your README is your project's front door. A weak README means fewer users, fewer contributors, and more support questions. This action keeps your documentation honest.

## Installation

Add to `.github/workflows/readme-review.yml`:

```yaml
name: README Review
on:
  pull_request:
    paths:
      - 'README.md'

permissions:
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: iteebz/readme-review@v1
```

## Usage

The action runs on every PR that touches your README and posts a comment with a quality score (0–100) and letter grade.

### Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `github-token` | Token for posting comments | `${{ github.token }}` |
| `min-score` | Minimum score to pass (0 = never fail) | `0` |
| `readme-path` | Path to README file | `README.md` |

### Outputs

| Output | Description |
|--------|-------------|
| `score` | Quality score (0–100) |
| `grade` | Letter grade (A–F) |

### Enforce a minimum score

```yaml
- uses: iteebz/readme-review@v1
  with:
    min-score: 60
```

The action will fail the check if the README scores below the threshold.

## What it checks

| Check | Points |
|-------|--------|
| README exists | 10 |
| Sufficient length (30+ lines) | 10 |
| Has a title | 5 |
| Has a description (20+ words) | 10 |
| Installation section | 10 |
| Usage section | 10 |
| Code examples | 10 |
| License mention | 5 |
| Contributing/resources section | 5 |
| Badges | 5 |
| Well-structured (4+ sections) | 10 |
| **Total** | **100** |

## License

MIT

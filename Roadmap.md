# Roadmap

> **Live tracker:** [GitHub Project Board](https://github.com/users/coaxk/projects/2)
> This page explains the strategy. The board tracks individual tasks.

---

## Current Focus — Infrastructure & Quality

| Task | Status |
|------|--------|
| SECURITY.md + GitHub infrastructure | In Progress |
| CI/CD: test matrix, CodeQL, Bandit, Trivy | In Progress |
| Documentation review | TODO |
| Integration tests for fix engine | TODO |

## Near Term — Stability & Distribution

| Task | Effort |
|------|--------|
| Docker image optimization — multi-stage build | Medium |
| Recursive scan stability — symlink edge cases | Low |
| Performance benchmarks in CI | Medium |
| Pre-commit hook documentation | Low |
| GitHub Action marketplace listing | Medium |

## Medium Term — Features

| Task | Effort |
|------|--------|
| Rule template system — user-defined custom rules | High |
| SARIF output for IDE integration | Medium |
| Stack Health Score v2 — severity weighting | Medium |
| Config file schema validation | Low |
| Batch fix mode — non-interactive | Medium |
| Cross-file analysis depth — network topology | Medium |
| TUI accessibility improvements | Low |

## Long Term — Ecosystem

| Task | Effort |
|------|--------|
| Shared code extraction — compose parser for MapArr/ComposeArr/SubBrainArr | High |

## Design Principles

- **Rules are the product** — easy to add, easy to understand, easy to extend
- **Safe defaults** — never modify files without explicit confirmation
- **Gamification optional** — scoring/grades configurable, never blocks core functionality
- **CLI-first** — TUI is a layer on top, all features accessible via CLI flags

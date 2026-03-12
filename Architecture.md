# Architecture

## Engine Overview

ComposeArr uses a two-pass analysis engine:

1. **Per-file pass** — each compose file analyzed individually against all enabled rules
2. **Cross-file pass** — rules that need visibility across multiple compose files (network topology, shared volumes)

## Rule System

Rules auto-register via `__init_subclass__` in `rules/base.py`. Adding a new rule requires:

1. Create rule class in `rules/` — inherits from base, implements `check()`
2. Import in `rules/__init__.py` — triggers registration
3. Add scoring weight in `scoring.py` `_CATEGORY_MAP`
4. Add to `config.py` `_RULE_NAME_TO_ID` + `DEFAULT_RULES`
5. Add docs in `commands/explain.py` `RULE_DOCS`
6. Add TUI display in `tui.py`
7. If fixable, add fix handler in `fixer.py`

### Rule Categories

| Prefix | Category | Examples |
|--------|----------|----------|
| CA001 | Version | Missing compose version |
| CA003 | Service naming | Non-standard names |
| CA1xx | Image | Missing tags, latest tag |
| CA2xx | Network | Missing networks, default bridge |
| CA3xx | Volume | Bind mount issues, topology |
| CA4xx | Security | Privileged, capabilities |
| CA5xx | Resource | Missing limits, healthchecks |
| CA6xx | Environment | Hardcoded secrets |
| CA7xx | Logging | Missing log config |
| CA8xx | Restart | Missing restart policy |
| CA9xx | Labels | Missing labels, maintainer |

## Stack Health Score

Weighted scoring system in `scoring.py`:
- Each rule category has a weight
- Violations subtract from 100
- Letter grades: A+ (95-100) through F (0-39)
- Gamification elements (configurable)

## Key Files

| File | Purpose |
|------|---------|
| `composearr/engine.py` | `run_audit()` — main entry point |
| `composearr/rules/base.py` | Base rule class with auto-registration |
| `composearr/scoring.py` | Stack Health Score calculation |
| `composearr/fixer.py` | Automated fix application |
| `composearr/tui.py` | Interactive terminal UI |
| `composearr/config.py` | Rule configuration and profiles |
| `composearr/commands/` | CLI command implementations |

## Security Model

- **ReDoS prevention** — regex complexity limits on all user-facing patterns
- **Safe YAML** — ruamel.yaml (safe by default, no arbitrary code execution)
- **Input validation** — env var names, file paths, rule IDs all validated
- **No shell execution** — no subprocess with shell=True

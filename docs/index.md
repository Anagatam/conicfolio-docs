# conicfolio Documentation

**Optimization engines built for scale.**

`conicfolio` is a unified mathematical optimization API serving **18 production industries** — from quantitative finance and power grids to last-mile logistics, aerospace networks, clinical operating rooms, manufacturing cells, and AI GPU clusters.

Send business JSON, CSV matrices, or compressed sparse column (CSC) arrays over HTTPS and receive **KKT-certified optimal decisions** with deterministic SHA-256 receipts in milliseconds.

---

## Core Architecture

Every call to `https://api.conicfolio.com` runs through four deterministic stages:

1. **Ingest & Validate:** Recursive finiteness (`NaN` / `Inf`) checks, dimension verification, automatic numerical equilibration, and low-rank factor reduction.
2. **Isolated Execution:** Auto-dispatched across linear, quadratic, conic (SOCP, Exponential, 3/2 Power, SDP), mixed-integer, constraint-programming, and routing engines inside OS-isolated workers with hard memory and wall-clock ceilings.
3. **Certify or Heal:** Continuous solves pass an independent un-presolved `Certify-KKT` verification sealed with a SHA-256 hash; infeasible models invoke `Heal-IIS` to pinpoint exact conflicting constraints and minimal relaxations.
4. **Zero-Retention Delivery:** Results and dual shadow prices return over TLS 1.3 (or HMAC-SHA256 webhooks for async workloads) while volatile solve memory is released immediately.

---

## Key Capabilities

| Capability | Endpoint / Interface | Guarantee |
|---|---|---|
| **18 Industry Verticals** | `POST /v1/<vertical>:<action>` | Zero-modeling-tax JSON payloads |
| **Raw Math & Binary CSC** | `POST /v1/models:solveBinary` | Up to 3.01x faster vs. modeling-layer overhead |
| **Certify-KKT Proofs** | Every continuous solve | Un-presolved primal/dual residuals $\le 10^{-9}$ + SHA-256 |
| **Heal-IIS Auto-Repair** | `POST /v1/models/{id}:diagnose` | Minimal conflict set + exact L1 relaxation delta |
| **DecisionOps** | `/v1/decisionops/compare` & `/replay` | Deterministic scenario diffing & signed webhooks |
| **AI Agent Tooling** | `/mcp` | Native Model Context Protocol tool server |

---

## Quick Links

- [30-Second Quickstart](quickstart.md) — Mint your free API key and execute your first solve.
- [Python SDK & CLI](sdk/python.md) — Install `pip install conicfolio` with typed sync/async clients.
- [1-Line CVXPY & PuLP Drop-In](sdk/cvxpy-pulp.md) — Route existing Python models to `conicfolio` in one line.
- [18 Industry Verticals](api/verticals.md) — Complete endpoint schemas and sample payloads.
- [Verified Benchmarks](benchmarks.md) — Reproducible CPU scaling from $N = 100$ to $N = 10{,}000$.

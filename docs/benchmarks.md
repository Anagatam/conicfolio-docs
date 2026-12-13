# Verified CPU Benchmarks & Methodology

All benchmarks below were measured on an isolated single-process ARM64 worker (`Darwin arm64`, Python `3.13.5`) over **original synthetic sparse instances** with independent un-presolved KKT residual verification ($\le 10^{-9}$).

---

## Scaling Matrix ($N = 100 \rightarrow 10{,}000$ Variables)

| Engine Class | Structure | $N = 100$ | $N = 1{,}000$ | $N = 5{,}000$ | $N = 10{,}000$ | Peak RSS ($N = 10\text{k}$) | Certification |
|---|---|---:|---:|---:|---:|---:|:---:|
| **AutoFormulate Factor QP** | Low-rank factor + diagonal Hessian | **0.27 ms** | **2.73 ms** | **15.19 ms** | **27.66 ms** | 13.2 MB | KKT $4.3 \times 10^{-11}$ |
| **Warm-Start Cache Engine** | Rolling-horizon symbolic reuse | **0.21 ms** | **2.66 ms** | **13.27 ms** | **28.14 ms** | 13.2 MB | KKT $4.3 \times 10^{-11}$ |
| **Sparse Simplex LP** | Direct sparse CSC dual simplex | 0.57 ms | 5.00 ms | 35.02 ms | 97.94 ms | 20.7 MB | 100% Exact Basis |
| **Unified Conic SOCP** | Primal-dual interior-point | 5.21 ms | 53.25 ms | 296.50 ms | 669.80 ms | 30.3 MB | KKT $6.7 \times 10^{-12}$ |
| **First-Order Splitting** | Operator splitting baseline | 1.15 ms | 69.31 ms | 1,330.0 ms | 2,744.0 ms | 12.5 MB | Approx ($3.7 \times 10^{-6}$) |

---

## Direct Sparse CSC vs. Modeling-Layer Overhead ($N = 100$)

| Execution Path | Median Latency | P95 Latency | Objective Match | Speedup |
|---|---:|---:|:---:|---:|
| Standard Modeling Layer | 13.20 ms | 27.41 ms | `-0.05384589` | 1.00x |
| Direct Sparse CSC Conic IPM | 4.38 ms | 4.76 ms | `-0.05384589` | **3.01x** |
| Direct Sparse CSC Factor QP | **1.89 ms** | **2.57 ms** | `-0.05384589` | **6.98x** |

---

## Methodology

- **Synthetic Problem Fixtures:** Low-rank factor covariance matrices $\Sigma = B F B^\top + D$ (rank $K = 15$), simplex constraints $\mathbf{1}^\top w = 1, w \ge 0$, and sparse constraint graphs — zero copyrighted third-party data.
- **Un-Presolved Verification:** Every timing includes full primal-dual residual verification on the original unscaled matrices.
- **Live Data Feed:** Machine-readable results are published at `https://conicfolio.com/benchmarks.json`.

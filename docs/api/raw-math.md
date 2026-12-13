# Raw Math & Binary CSC Wire Protocol

Submit arbitrary linear, quadratic, second-order cone, exponential cone, 3/2-power cone, semidefinite, or mixed-integer models directly to `conicfolio` using JSON or the zero-JSON binary compressed sparse column (CSC) wire format.

---

## Canonical Conic Program

$$
\min_{x \in \mathbb{R}^n} \; \frac{1}{2} x^\top P x + q^\top x \quad \text{subject to} \quad A x + s = b, \quad s \in \mathcal{K}
$$

Supported cone descriptors in `cones`:

| `kind` | Mathematical Cone | Dimension Requirement |
|---|---|---|
| `zero` | Equality cone ($s = 0$) | $d \ge 1$ |
| `nonneg` | Non-negative orthant ($s \ge 0$) | $d \ge 1$ |
| `soc` | Second-order Lorentz cone ($t \ge \|u\|_2$) | $d \ge 2$ |
| `exp` | Exponential cone ($y e^{x/y} \le z, \; y > 0$) | $d = 3$ |
| `power` | 3D Power cone ($x^\alpha y^{1-\alpha} \ge |z|$) | $d = 3$ + `alpha` |
| `psd` | Symmetric positive semidefinite cone ($\mathcal{S}_+^k$) | $d = k(k+1)/2$ |

---

## Zero-JSON Binary CSC Wire (`POST /v1/models:solveBinary`)

For large sparse problems ($N \ge 1000$), JSON float serialization dominates latency. `POST /v1/models:solveBinary` accepts a compact binary frame (`application/octet-stream`) packing IEEE-754 `float64` arrays and 32-bit CSC indices directly:

```python
import numpy as np
from scipy import sparse
from conicfolio import ConicfolioClient

client = ConicfolioClient()
res = client.solve_binary_csc(
    c=np.array([-0.10, -0.14, -0.09]),
    P=sparse.csc_matrix([[0.04, 0.01, 0.0], [0.01, 0.08, 0.01], [0.0, 0.01, 0.03]]),
    A=sparse.csc_matrix([[1.0, 1.0, 1.0]]),
    b=np.array([1.0]),
    cones=[{"kind": "zero", "dimension": 1}],
    lower_bounds=np.array([0.0, 0.0, 0.0]),
    upper_bounds=np.array([1.0, 1.0, 1.0]),
)
print(res.status, res.solution, res.kkt_certificate)
```

---

## Register & Warm-Start Repeated Solves

```bash
curl -s -X POST "https://api.conicfolio.com/v1/models" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $CONICFOLIO_API_KEY" \
  -d '{
    "name": "daily_simplex_qp",
    "sense": "minimize",
    "c": [-0.08, -0.05, -0.04],
    "P_dense": [[0.04, 0.005, 0.0], [0.005, 0.02, 0.002], [0.0, 0.002, 0.015]],
    "A_dense": [[1.0, 1.0, 1.0]],
    "b": [1.0],
    "cones": [{"kind": "zero", "dimension": 1}],
    "lower_bounds": [0.0, 0.0, 0.0],
    "upper_bounds": [1.0, 1.0, 1.0]
  }'
```

Then solve repeatedly with cached symbolic factorizations:

```bash
curl -s -X POST "https://api.conicfolio.com/v1/models/{model_id}:solve" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $CONICFOLIO_API_KEY" \
  -d '{"engine": "auto"}'
```

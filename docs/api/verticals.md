# All 18 Production Industry Verticals

Send domain JSON directly to any of `conicfolio`'s 18 turnkey production endpoints — no manual matrix canonicalization required.

---

## Complete Endpoint Directory

| # | Industry Vertical | Endpoint (`POST`) | Math Class |
|---:|---|---|---|
| 01 | Quantitative Finance | `/v1/portfolio:optimize` | QP · SOCP · 3/2 Power · MILP |
| 02 | Power & Energy Grids | `/v1/grid/acopf:dispatch` | SOCP (Jabr) · Sparse LP |
| 03 | Supply Chain Inventory | `/v1/supply-chain/inventory:optimize` | Two-Stage Stochastic LP |
| 04 | Last-Mile Fleet Routing | `/v1/routing/last-mile:dispatch` | EDF Batching · VRPTW |
| 05 | Workforce Rostering | `/v1/scheduling/workforce:solve` | Constraint Programming |
| 06 | Manufacturing Job Shop | `/v1/manufacturing/job-shop:schedule` | Flexible Job-Shop CP |
| 07 | Warehousing 3D Packing | `/v1/packing/container-3d:solve` | Extreme-Point 3D · 2D Cut |
| 08 | Dynamic Markdown Pricing | `/v1/pricing/markdown:optimize` | Exact Global Elasticity NLP |
| 09 | Airlines & Aviation IROPS | `/v1/networks/aviation:allocate` | Second-Order Cone |
| 10 | Aerospace & SatCom | `/v1/networks/space:allocate` | Second-Order Cone |
| 11 | Telecom & 5G Slicing | `/v1/networks/telecom:allocate` | Second-Order Cone |
| 12 | Clinical OR Scheduling | `/v1/scheduling/surgical-or:solve` | Constraint Programming |
| 13 | Cloud GPU Bin-Packing | `/v1/compute/gpu-packing:solve` | Sparse MILP |
| 14 | Oil, Gas & Blending | `/v1/process/blending:solve` | Sparse LP · Conic |
| 15 | EV Fleet Charging Routes | `/v1/routing/ev-fleet:optimize` | EV Routing · CC-CV SoC |
| 16 | Media Mix Modeling | `/v1/pricing/media-mix:optimize` | Exponential Cone |
| 17 | Perishable Cold Chain | `/v1/supply-chain/cold-chain:optimize` | Stochastic Decay LP |
| 18 | Municipal Public Transit | `/v1/scheduling/transit:solve` | Constraint Programming |

---

## Sample Payloads

=== "Clinical OR (`#12`)"

    ```json
    {
      "rooms": ["OR_ALPHA", "OR_BETA"],
      "turnover_minutes": 25,
      "cases": [
        { "id": "CASE_CARDIAC_01", "duration_min": 140 },
        { "id": "CASE_ORTHO_02", "duration_min": 95 },
        { "id": "CASE_TRAUMA_STAT", "duration_min": 110 }
      ]
    }
    ```

=== "Dynamic Pricing (`#08`)"

    ```json
    {
      "skus": [
        { "sku": "SYN-COAT-01", "base_price": 120, "unit_cost": 42, "base_demand": 250, "elasticity": -1.9, "inventory": 280 },
        { "sku": "SYN-SHOE-09", "base_price": 95, "unit_cost": 34, "base_demand": 400, "elasticity": -2.1, "inventory": 450 }
      ]
    }
    ```

=== "Cloud GPU Packing (`#13`)"

    ```json
    {
      "nodes": [
        { "id": "GPU_OD_1", "gpus": 8, "vram_gb": 640, "hourly_usd": 32.0, "is_spot": false },
        { "id": "GPU_SPOT_1", "gpus": 8, "vram_gb": 640, "hourly_usd": 12.5, "is_spot": true }
      ],
      "pods": [
        { "id": "PROD_SERVE", "gpus": 4, "vram_gb": 280, "spot_tolerant": false },
        { "id": "BATCH_EVAL", "gpus": 4, "vram_gb": 240, "spot_tolerant": true }
      ]
    }
    ```

=== "Media Mix (`#16`)"

    ```json
    {
      "total_budget": 250000.0,
      "channels": [
        { "id": "SEARCH", "alpha": 420.0, "beta": 35000.0, "min_spend": 20000.0, "max_spend": 140000.0 },
        { "id": "SOCIAL", "alpha": 310.0, "beta": 28000.0, "min_spend": 15000.0, "max_spend": 110000.0 }
      ]
    }
    ```

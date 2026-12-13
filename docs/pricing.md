# Pricing & Quotas

Start free with instant self-serve API keys — no credit card and no sales call required. Upgrade seamlessly as your variable counts, throughput, and governance needs grow.

---

## 6-Tier Plan Matrix

| Tier | USD / Month | INR / Month | Daily Solves | Max Variables | Max Constraints | Rate Limit | Highlights |
|---|---:|---:|---:|---:|---:|---:|---|
| **Free Sandbox** | `$0` | `₹0` | 25 / day | 250 | 1,000 | 10 RPM | All 18 verticals, `Certify-KKT`, `/mcp` |
| **Builder** | `$19` | `₹1,499` | 500 / day | 2,500 | 10,000 | 60 RPM | Async batch lane, signed HMAC webhooks |
| **Pro** | `$99` | `₹7,999` | 5,000 / day | 25,000 | 100,000 | 300 RPM | Warm updates, DecisionOps compare/replay |
| **Scale** | `$399` | `₹32,999` | 25,000 / day | 100,000 | 500,000 | 1,000 RPM | 365-day audit logs, high concurrency (25x) |
| **Academic (`.edu`)** | `$0` | `₹0` | 5,000 / day | 25,000 | 100,000 | 120 RPM | Full Pro-scale limits for verified `.edu` |
| **Enterprise** | Custom | Custom | 1,000,000 / day | 500,000 | 2,000,000 | 5,000 RPM | Air-gapped AWS Nitro Enclaves & SLA |

---

## Rate-Limit Headers

Every response includes live quota headers:

```http
X-RateLimit-Tier: builder
X-RateLimit-Limit-Minute: 60
X-RateLimit-Remaining-Minute: 58
X-RateLimit-Limit-Day: 500
X-RateLimit-Remaining-Day: 482
```

Provision your free API key now at [conicfolio.com/#signup](https://conicfolio.com/#signup).

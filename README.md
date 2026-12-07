[![M8ven Score](https://m8ven.ai/badge/mcp/apumiaaifund/grease-flow-demo)](https://m8ven.ai/mcp/apumiaaifund/grease-flow-demo?s=readme)

---
project: grease-flow
category: Vertical B2B SaaS & Commercial FOG Compliance Engine
verified: true
_synthetic: false
preservation: 100.0%
---

# GreaseFlow — Deterministic Commercial Grease Trap & FOG Compliance Engine

**GreaseFlow** is a turnkey vertical SaaS & Go-To-Market kit built for **US Commercial Grease Trap Pumpers & Restaurant FOG Compliance** ($249/month per truck flat-rate pricing model).

## Core Architecture (Zero-Float 25% Rule & Manifest Precision)
* **`app/fog_engine.py`**: 28-digit `Decimal` & basis-point (bps) 25% FOG accumulation rule evaluator + 30/60/90-day recurring restaurant route scheduler (eliminates IEEE 754 float drift).
* **`app/main.py`**: Cradle-to-Grave EPA Waste Manifest generator & fine-exposure risk auditor.
* **`db/schema.sql`**: PostgreSQL / Supabase schema for commercial kitchen grease interceptors.
* **`docs/FAQ_AND_TROUBLESHOOTING.md`**: Buyer self-help handbook & US EPA FOG compliance reference.
* **`tests/`**: Pytest deterministic verification suite.

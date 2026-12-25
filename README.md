# IncidentLab

**Break canonical distributed-systems failures in Docker Compose, watch them explode in Grafana, apply the fix, and prove recovery with automated invariant checks.**

[![IncidentLab E2E](https://github.com/SreeNaresh1/IncidentLab/actions/workflows/e2e.yml/badge.svg)](https://github.com/SreeNaresh1/IncidentLab/actions/workflows/e2e.yml)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose%20v2-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Grafana](https://img.shields.io/badge/Grafana-Pre--provisioned-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![k6](https://img.shields.io/badge/k6-Open--Loop%20Load-7D64FF?logo=k6&logoColor=white)](https://k6.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
  <img src="assets/incidentlab-results.svg" alt="IncidentLab verified BREAK vs FIX results across Thundering Herd, Cascading Retry Storm, and Split-Brain" width="920" />
</p>

---

## Quickstart (one command at a time)

Requires **Docker Compose v2**, **bash** (Linux / macOS / WSL2 / Git Bash), `curl`, and **Python 3.10+** (stdlib only — zero pip installs).

```bash
git clone https://github.com/SreeNaresh1/IncidentLab.git
cd IncidentLab/patterns/03-split-brain

./run.sh      # 1. Boot cluster + Prometheus + Grafana, capture healthy baseline
./break.sh    # 2. Sever Docker peer network (`docker network disconnect`) & load with k6
# Open http://localhost:3002 (anonymous Viewer) to watch split-brain live in Grafana
./fix.sh      # 3. Enable witness quorum lease + epoch fencing, reconcile & re-test
./verify.sh   # 4. Evaluate artifacts against experiment.json -> PASS / FAIL / INVALID

cat results/RESULT.md
```

Clean teardown: `docker compose down -v --remove-orphans`.

---

## Pattern Catalog & Verified Results

Every number below comes straight from each pattern's generated `results/RESULT.md`:

| # | Pattern | Topology | BREAK (fault injected) | FIX (mitigation) | Invariant Verdict |
|---|---|---|---|---|---|
| **01** | [**Thundering Herd**](patterns/01-thundering-herd/README.md) | FastAPI + Redis + PostgreSQL | **1,152** origin DB queries · **1,036 ms** P99 (vs 153 ms baseline) | Singleflight mutex → **7** DB queries (`-99.4%`) · **111 ms** P99 | [PASS 5/5](patterns/01-thundering-herd/results/RESULT.md) |
| **02** | [**Cascading Retry Storm**](patterns/02-cascading-retry-storm/README.md) | 3-tier microservices (A → B → C) | **13,476** retries · **14,067** peak outstanding at C · **99.80%** errors · **515 ms** P99 | Circuit breaker + jittered backoff → **34** retries (`-99.7%`) · **13** outstanding · **106 ms** P99 | [PASS 4/4](patterns/02-cascading-retry-storm/results/RESULT.md) |
| **03** | [**Split-Brain**](patterns/03-split-brain/README.md) | 2 KV nodes + quorum witness | **2 leaders** simultaneously · **20** divergent keys | Witness quorum lease + epoch fencing → **1 leader** · **0** new divergence · **20** unfenced keys discarded | [PASS 7/7](patterns/03-split-brain/results/RESULT.md) |

All three labs use real faults — no mock flags. Network partitions use `docker network disconnect`, queue collapse hits bounded worker semaphores, and stampedes hit a real PostgreSQL connection pool.

---

## Why `PASS / FAIL / INVALID`?

`tools/lib/verify.py` evaluates every run against each pattern's declarative [`experiment.json`](schema/pattern.schema.yaml) contract:

- **`PASS`** — both `failure_criteria` (proving the incident really happened) *and* `recovery_criteria` (proving the mitigation fixed it) succeeded.
- **`FAIL`** — the incident happened, but the mitigation missed recovery thresholds.
- **`INVALID`** — the incident never actually reproduced during `BREAK`, so any "recovery" is thrown out as meaningless.

---

## Architecture

```mermaid
flowchart TB
    subgraph Host ["Host Runner (Linux / macOS / WSL2)"]
        CLI["Stage Scripts\n(./run.sh, ./break.sh, ./fix.sh, ./verify.sh)"]
        VERIFY["Verification Engine\n(tools/lib/verify.py)"]
        SPEC["Criteria Contract\n(experiment.json)"]
    end

    subgraph Docker ["Docker Compose Sandboxed Network"]
        K6["k6 Load Generator\n(Open-Loop Arrival Rate)"]

        subgraph Application ["Target Systems Under Test"]
            direction TB
            P01["01: FastAPI + Redis + PostgreSQL"]
            P02["02: Service A → Service B → Service C"]
            P03["03: Node 1 ↔ Node 2 + Witness"]
        end

        PROM["Prometheus (1s scrape)"]
        GRAF["Grafana (anonymous Viewer)"]
    end

    CLI -->|orchestrates| K6
    CLI -->|injects fault| Application
    K6 -->|synthetic load| Application
    Application -->|/metrics| PROM
    PROM --> GRAF
    CLI -->|snapshots| VERIFY
    SPEC -->|invariants| VERIFY
    VERIFY --> RESULT["results/RESULT.md"]
```

---

## Port Map & Dashboards

Each lab binds strictly to `127.0.0.1` on separate ports so you can run all three side by side:

| Pattern | Services | Prometheus | Grafana (no login) | What to watch |
|---|---|---|---|---|
| **01 — Thundering Herd** | App `:8000`, PG `:5432`, Redis `:6379` | `:9090` | `http://localhost:3000` | Cache hit ratio, concurrent DB fetches, P50/P95/P99 |
| **02 — Retry Storm** | A `:8010`, B `:8011`, C `:8012` | `:9091` | `http://localhost:3001` | Queue depth at C, retry multiplier, breaker state |
| **03 — Split-Brain** | Node 1 `:8020`, Node 2 `:8021`, Witness `:8022` | `:9092` | `http://localhost:3002` | Dual-leader gauge, writes accepted/rejected, fencing epoch |

### Static Checks

Validate that pattern definitions, Prometheus metrics, and criteria schemas stay aligned:

```bash
python3 tools/lib/static_check.py
```

Need a 2-minute live walkthrough script? See [`DEMO.md`](DEMO.md).

---

## Proposing a New Pattern

Have a deterministic failure mode that belongs in IncidentLab (e.g., slow-consumer OOM collapse, lock inversion/deadlock, clock-skew lease expiry)? Open a pattern proposal in [Issues](https://github.com/SreeNaresh1/IncidentLab/issues) or [Discussions](https://github.com/SreeNaresh1/IncidentLab/discussions).

## License

MIT © [Sree Naresh A](https://github.com/SreeNaresh1)

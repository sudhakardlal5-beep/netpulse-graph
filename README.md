# NetPulse Graph — Telecom Blast-Radius & Incident Ops Copilot

**Instant blast-radius analysis, service path tracing, and on-call team routing powered by Relate by Neo4j.**

---

## Use Case
When a core or aggregation router degrades in a telecom network, operators lose critical minutes piecing together spreadsheets and static diagrams to figure out which customer services are affected and which team to page. 

**NetPulse Graph** models the physical and logical relationships across a network topology (`Device` → `Link` → `Service` → `Team`). Instead of manually tracing hops during an outage, an operator or AI incident agent can query a single node or link to immediately determine:
1. **Blast Radius:** Every downstream device and customer service (e.g., VoLTE, Enterprise VPN) impacted by a failure.
2. **Routing & Redundancy:** The shortest active paths between Provider Edge (PE) nodes and POPs.
3. **Automated Ownership:** Exact on-call team escalation paths tied to impacted infrastructure.

---

## How It Uses Relate
* **Storage Mode:** **Single File** (`.rl` persistent database file).
* **Why Single File:** Network topologies require deterministic, auditable state that survives application restarts and can be version-controlled or shared directly with judges without spinning up external cloud infrastructure.
* **Graph Model:**
  * **Nodes:** `Device` (PE, P, AGG routers), `POP` (Points of Presence), `Service` (VoLTE, 5G Core, Broadband), `Team` (NOC, Core Transport, Voice Ops).
  * **Relationships:** `[:CONNECTS_TO]` (physical/logical links with latency/capacity), `[:HOSTS]` (POP-to-Device), `[:DEPENDS_ON]` (Service-to-Device/Link), and `[:OWNED_BY]` (Device/Service-to-Team).
* **Query Execution:** `GraphService` executes multi-hop Cypher traversals over Bolt (`7687`) to compute 3-tier blast radius queries, shortest path routing, and team paging lists.

---

## Architecture & Flow
```mermaid
flowchart LR
    A[data/topology.json] -->|scripts/ingest| B[(Relate .rl Graph\nBolt :7687)]
    B <-->|Cypher Queries| C[GraphService]
    C <--> D[FastAPI /api/*\nUvicorn :8080]
    D <--> E[Operator UI\nstatic/index.html]
```

---

## Setup and Run

### Prerequisites
* Windows PowerShell (for `start-relate.ps1`)
* Python 3.10+
* Relate by Neo4j CLI / runtime

### Step 1: Clone & Configure Environment
```bash
git clone <YOUR_GITHUB_REPO_URL>
cd <YOUR_REPO_FOLDER>
pip install -r requirements.txt
cp .env.example .env
```
*(Ensure `.env` configures the Bolt URI `bolt://127.0.0.1:7687` and your auth credentials).*

### Step 2: Start Relate (Terminal 1)
Launch the Relate graph instance backed by the persistent `.rl` store:
```powershell
.\scripts\start-relate.ps1
```

### Step 3: Ingest Topology & Start FastAPI (Terminal 2)
Load `data/topology.json` into Relate and start the web server:
```bash
python -m scripts.ingest --reset
uvicorn app.main:app --host 127.0.0.1 --port 8080 --reload
```

### Step 4: Open the Operator UI & Verify
* **Operator UI:** Open [http://127.0.0.1:8080](http://127.0.0.1:8080) in your browser.
* **Run Tests:** Execute `pytest` to verify graph queries, API routes, and edge-case error handling.

---

## Where the Data Lives
* **Source Topology:** `data/topology.json` (editable network map defining devices, links, services, and teams).
* **Persistent Relate Store:** `data/network.rl` *(update this path if your `.rl` file uses a different filename or subdirectory).*

---

## Repository Structure
```text
├── data/
│   ├── topology.json          # Fictional telecom network map
│   └── network.rl             # Persistent Relate single-file database
├── scripts/
│   ├── start-relate.ps1       # Starts Relate graph engine on Bolt :7687
│   └── ingest.py              # Resets and MERGEs JSON topology into Relate
├── app/
│   ├── main.py                # FastAPI endpoints (/api/*)
│   └── graph_service.py       # Cypher queries (impact, path, teams, status)
├── static/
│   └── index.html             # Single-page operator dashboard
├── tests/                     # Pytest suite
└── docs/                      # Full engineering & architecture documentation
```

---

## Documentation
For a complete walkthrough of the system, Cypher queries, and design trade-offs, start with the end-to-end guide:

* **[00-project-guide-end-to-end.md](docs/00-project-guide-end-to-end.md)** — Complete 21-section guide (mental model, telecom glossary, graph schema, Cypher mechanics, demo scenarios, and troubleshooting).
* **[01-requirements.md](docs/01-requirements.md)** — Functional and non-functional requirements.
* **[02-high-level-design.md](docs/02-high-level-design.md)** — System architecture and data flow.
* **[03-low-level-design.md](docs/03-low-level-design.md)** — UML diagrams and full Cypher query catalog.
* **[04-testing.md](docs/04-testing.md)** — `pytest` strategy and test coverage plan.
* **[05-deployment-pc.md](docs/05-deployment-pc.md)** & **[06-relate-setup.md](docs/06-relate-setup.md)** — Windows deployment and Relate `.rl` configuration details.


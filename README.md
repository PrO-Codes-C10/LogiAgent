Copy and paste the exact Markdown below into your `README.md` file:

```markdown
# LogiAgent

[![LogiAgent CI](https://github.com/PrO-Codes-C10/LogiAgent/actions/workflows/ci.yml/badge.svg)](https://github.com/PrO-Codes-C10/LogiAgent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A tool-calling logistics assistant built with Python, LangChain, and SQLAlchemy. It tracks parcel checkpoints, estimates geodesic ETAs from live GPS coordinates, logs exception tickets, and redacts sensitive customer PII before passing data to the LLM.

## Architecture

```mermaid
flowchart TD
    User([User / Support Agent]) -->|Query| Agent[LogiAgent Orchestrator]
    
    subgraph Tools [Agent Tools]
        T1[track_shipment]
        T2[calculate_eta_and_distance]
        T3[report_shipment_issue]
        T4[get_customer_support_info]
    end

    Agent --> Tools
    Tools <--> DB[(SQLite / SQLAlchemy)]
    
    T2 --> GEO[Haversine Distance Engine]
    T4 --> PII[Regex PII Masker]

```

## Core Components

* **Agent Tools (`src/tools/`)**:
* `track_shipment`: Queries current status (`IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELAYED`, `DELIVERED`) and checkpoint history.
* `calculate_eta_and_distance`: Computes great-circle distance from live vehicle coordinates to destination using the Haversine formula ($R = 6371\text{ km}$) and estimates arrival based on carrier average speed.
* `report_shipment_issue`: Logs `DAMAGED`, `DELAYED`, or `LOST` tickets to `shipment_issues` and updates shipment state.
* `get_customer_support_info`: Fetches carrier helpline and recipient details with automated PII redaction.


* **PII Protection (`src/utils/pii_masker.py`)**: Recursively redacts emails (`a***n@example.com`), phone numbers (`+1-***-***-8812`), and street numbers before tool outputs reach the LLM context.
* **Dual-Mode Orchestrator (`src/agent/orchestrator.py`)**: Uses LangChain tool-calling when an `OPENAI_API_KEY` is present, with a deterministic rule-based fallback for offline testing.
* **Database Schema (`src/database/models.py`)**: Normalized SQLAlchemy models covering `customers`, `carriers`, `shipments`, `tracking_checkpoints`, and `shipment_issues`.

## Project Structure

```text
LogiAgent/
├── data/                      # Local SQLite database
├── src/
│   ├── config.py              # Environment and app configuration
│   ├── database/
│   │   ├── models.py          # SQLAlchemy relational models
│   │   ├── connection.py      # Session management
│   │   └── seed_data.py       # Sample shipment & GPS telemetry data
│   ├── utils/
│   │   ├── geo.py             # Haversine distance & ETA math
│   │   └── pii_masker.py      # Recursive regex PII redaction
│   ├── tools/
│   │   ├── tracking_tool.py   # Shipment status & checkpoint lookup
│   │   ├── eta_tool.py        # Geodesic ETA calculator
│   │   ├── issue_tool.py      # Exception ticket creation
│   │   └── support_tool.py    # Masked support & recipient info
│   └── agent/
│       └── orchestrator.py    # Dual-mode LangChain / fallback agent
├── tests/                     # Pytest suite (geo, ETA, and PII masking)
├── .env.example
├── main.py                    # CLI & demo entrypoint
└── requirements.txt

```

## Setup & Usage

```bash
git clone [https://github.com/PrO-Codes-C10/LogiAgent.git](https://github.com/PrO-Codes-C10/LogiAgent.git)
cd LogiAgent

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Optional: add OPENAI_API_KEY to .env (runs in local fallback mode without it)
cp .env.example .env

```

**Run the demo showcase:**

```bash
python main.py --demo

```

**Run interactive CLI:**

```bash
python main.py

```

**Run unit tests:**

```bash
pytest tests/ -v

```

## Sample Queries

* `"Where is package PKG-1001 right now?"`
* `"What is the ETA for shipment PKG-1001?"`
* `"Package PKG-1002 was damaged during delivery, please report an issue."`
* `"Provide the carrier support phone and recipient details for PKG-1004."`

## Limitations & Planned Improvements

* **Road-network routing:** Haversine computes straight-line great-circle distance. Integrating a routing engine (such as OSRM) or applying a regional road circuity factor would improve ETA accuracy.
* **Database scalability:** Currently uses SQLite for local portability; migrating to PostgreSQL with PostGIS would support concurrent writes and spatial indexing in production.

## License

MIT

```

```

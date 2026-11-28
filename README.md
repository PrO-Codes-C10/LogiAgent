# LogiAgent: AI-Powered Logistics & Shipment Tracking Agent

[![LogiAgent CI](https://github.com/PrO-Codes-C10/LogiAgent/actions/workflows/ci.yml/badge.svg)](https://github.com/PrO-Codes-C10/LogiAgent/actions/workflows/ci.yml)
![Python Version](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-blue)
![Tests](https://img.shields.io/badge/unit%20tests-9%20passed-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

> **An intelligent agent that tracks parcels, computes real-time geodesic ETAs from live GPS data streams, registers exception tickets, and protects sensitive customer data via PII masking.**

## Overview of this project in simple way

Imagine you ordered a package(or material from **supplier company**) online. Usually, you have to open an app or website of particular logistic that your shipment is coming, copy a tracking number(also called **Docket number** or **LR number**), find a tracking page, wonder why it says "In Transit", and call support if there is a delay.

**LogiAgent** acts like an intelligent logistics assistant working at the shipping headquarters:
1. You can talk to it naturally: *"Where is my package PKG-1001?"* or *"When will PKG-1001 arrive?"*
2. It looks at the real database and uses **4 backend tools** to get exact answers.
3. It takes the **live GPS satellite coordinates** of the delivery truck and destination city, uses a mathematical formula called the **Haversine formula** to measure real curvature adjusted Earth distance, and estimates the exact arrival time.
4. When customer or courier details are displayed, it automatically **masks personal data (PII)** like phone numbers, street addresses, and emails so private information is never leaked.

## System Architecture

```mermaid
flowchart TD
    User([User / Support Agent]) -->|Natural Language Query| Agent[LogiAgent Orchestrator]
    
    subgraph Backend_Tools [4 Orchestrated Backend Tools]
        T1["Tool 1: track_shipment<br/>(Status, Carrier & Route Checkpoints)"]
        T2["Tool 2: calculate_eta_and_distance<br/>(Live GPS + Haversine Formula)"]
        T3["Tool 3: report_shipment_issue<br/>(Damage/Delay Exception Tickets)"]
        T4["Tool 4: get_customer_support_info<br/>(Carrier Helpline + PII Masking)"]
    end

    Agent -->|Orchestrates| Backend_Tools
    Backend_Tools -->|Queries & Updates| DB[(Relational Database<br/>SQLite / SQLAlchemy)]
    
    subgraph Security_and_Geo [Core Algorithms]
        GEO["Haversine Geodesic Engine<br/>R = 6371 km | Great Circle Distance"]
        PII["PII Masker<br/>Email, Phone & Address Obfuscation"]
    end
    
    T2 --> GEO
    T4 --> PII
```

---

## Key Project Features

### 1. 4 Orchestrated Backend Tools
- **`track_shipment`**: Fetches real-time status (`IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELAYED`, `DELIVERED`), carrier info, and chronological checkpoint journey.
- **`calculate_eta_and_distance`**: Gathers current live GPS telemetry (`latitude`, `longitude`) and destination coordinates, executing the Haversine formula to calculate geodesic distance in km/miles and projected arrival time.
- **`report_shipment_issue`**: Creates incident tickets (`DAMAGED`, `DELAYED`, `LOST`) in the database, updates parcel status, and alerts dispatchers.
- **`get_customer_support_info`**: Retrieves carrier customer care contact and recipient info while passing data through our PII security layer.

### 2. Relational Database Schema
Built with **SQLAlchemy** with relational models:
- **`customers`**: Customer profile, addresses, and contacts.
- **`carriers`**: Carrier profiles (`FedEx`, `UPS`, `DHL`) with average highway speed parameters.
- **`shipments`**: Origin, destination, live GPS coordinates, and delivery status.
- **`tracking_checkpoints`**: Historical time-stamped location waypoints.
- **`shipment_issues`**: Audit log of tickets and exceptions.

### 3. Haversine Distance & Real-Time ETA Computation
Calculates great-circle distance between two points on a spherical Earth:

$$\Delta\phi = \text{radians}(\text{lat}_2 - \text{lat}_1)$$
$$\Delta\lambda = \text{radians}(\text{lon}_2 - \text{lon}_1)$$
$$a = \sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\text{lat}_1) \cdot \cos(\text{lat}_2) \cdot \sin^2\left(\frac{\Delta\lambda}{2}\right)$$
$$d = 2 \cdot R \cdot \text{atan2}(\sqrt{a}, \sqrt{1-a})$$

Where Earth radius $R = 6371.0\text{ km}$. ETA is then dynamically calculated using the carrier's average velocity ($\text{km/h}$) plus any transit delays.

### 4. PII-Masking Logic
Ensures sensitive personal information is never exposed to LLMs or support logs:
- **Email Masking**: `alice.johnson@example.com` $\rightarrow$ `a***n@example.com`
- **Phone Masking**: `+1 (555) 349-8812` $\rightarrow$ `+1-***-***-8812`
- **Street Address Masking**: `1004 Elm Street, Apt 4B` $\rightarrow$ `*** Elm Street, Apt ***`

### 5. 9 Comprehensive Unit Tests
Covering all core logic before deployment:
- 3 tests for **Geolocation & Haversine Distance** (known distance validation, zero distance, coordinate boundary errors)
- 3 tests for **ETA & Speed Calculations** (standard transit math, invalid speed detection, arrival timestamps)
- 3 tests for **PII Obfuscation** (email patterns, phone patterns, recursive dictionary structures)

---

## Project File Structure

```text
LogiAgent/
├── data/                      # Local SQLite database directory
│   └── logiagent.db
├── src/
│   ├── __init__.py
│   ├── config.py              # Configuration & environment variables
│   ├── database/
│   │   ├── __init__.py
│   │   ├── models.py          # SQLAlchemy relational models
│   │   ├── connection.py      # Database session manager
│   │   └── seed_data.py       # Realistic logistics telemetry seed
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── geo.py             # Haversine distance & ETA formulas
│   │   └── pii_masker.py      # Privacy masking algorithms
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── tracking_tool.py   # Tool 1: Real-time tracking
│   │   ├── eta_tool.py        # Tool 2: Haversine ETA computation
│   │   ├── issue_tool.py      # Tool 3: Exception ticketing
│   │   └── support_tool.py    # Tool 4: Support info with PII masking
│   └── agent/
│       ├── __init__.py
│       └── orchestrator.py    # Dual-mode LangChain orchestrator
├── tests/
│   ├── __init__.py
│   ├── test_geo.py            # 3 Geolocation unit tests
│   ├── test_eta.py            # 3 ETA unit tests
│   └── test_pii.py            # 3 PII unit tests (Total: 9 tests)
├── .env.example               # Template environment variables
├── .gitignore                 # Standard Git ignore file
├── main.py                    # Interactive CLI & Demo runner
├── requirements.txt           # Python project dependencies
└── README.md                  # Project documentation
```

## License
This project is open-source under the MIT License.

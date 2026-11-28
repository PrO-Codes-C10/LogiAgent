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

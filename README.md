# EV Telemetry Monitor

A Python data pipeline for EV charging station (EVSE) health monitoring, automated fault detection, and operator alerting, built as a technical extension of [GridPulse](https://github.com/adam-elhajj/gridpulse), my Google Cloud Rapid Agent Hackathon project.

![CI](https://github.com/adam-elhajj/ev-telemetry-monitor/actions/workflows/test.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![Coverage](https://img.shields.io/badge/coverage-94%25-brightgreen)
![Tests](https://img.shields.io/badge/tests-27%20passing-brightgreen)

---

## The Problem

EV charging stations fail silently. A station running at 265V instead of 230V, or drawing 40A instead of the IEC 61851 safe limit of 32A, can damage vehicles, trip breakers, or cause thermal failures, but operators only find out after something breaks. Most EVSE deployments have no automated monitoring layer catching these deviations in real time.

This pipeline is that monitoring layer.

---

## What It Does

Ingests EVSE telemetry continuously, scores every reading against IEC 61851 electrical thresholds, fires prioritized alerts when a station exceeds safe parameters, and aggregates fleet-wide health via SQL queries on a live dashboard.

---

## Results

| Metric | Value |
|---|---|
| Automated unit tests | 27 |
| Code coverage | 94% |
| Coverage on database.py + simulator.py | 100% |
| Pipeline runtime (200 readings, 5 stations) | 1.13 seconds |
| CI/CD coverage gate | 80% minimum enforced on every push |

![pytest output](https://github.com/user-attachments/assets/fc0c4b5a-adf0-4048-85da-98bf93bb866a)

---

## Technical Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Database | SQLite with SQL aggregation queries |
| Testing | pytest, 27 tests, 94% coverage |
| CI/CD | GitHub Actions, 80% coverage gate on every push |
| Containerization | Docker |
| Dashboard | Streamlit |
| Standards | IEC 61851 EVSE fault thresholds |

---

## Project Structure

---

## Key Technical Decisions

**Decoupled architecture**, 4 independent modules each with a single responsibility and its own test suite, so a fault in one module cannot silently corrupt the rest.

**IEC 61851 compliance**, fault thresholds (overvoltage >250V, overcurrent >32A, critical temperature >70°C) are mapped directly from the IEC 61851 standard, so alerts reflect real electrical safety limits.

**Coverage-gated CI/CD**, GitHub Actions enforces a minimum 80% test coverage threshold. Any push that drops below 80% fails the build.

**SQL-first data layer**, all analytics (per-station averages, fault counts, alert history) are computed with SQL aggregation queries, not in-memory Python loops, which keeps the pipeline fast and auditable.

---

## Related Projects

- [GridPulse](https://github.com/adam-elhajj/gridpulse) - Autonomous EV charging fault-detection agent built with Vertex AI, Gemini 2.0, and Google Cloud Pub/Sub, Google Cloud Rapid Agent Hackathon, May 2026

---

## About

Built by **Adam El Hajj**, ECE Co-op student, University of Waterloo. This project was developed independently.

# MedBridge Open Directory

**An Open Agentic Web directory enabling autonomous AI assistants and patients to verify real-time generic medicine availability, transparent pricing, and clinic operating hours.**

- **Live Demo:** https://github.io
- **Agent Manifest:** https://github.io
- **Structured Data Endpoint:** https://github.io

## Problem Statement
Neighborhood generic dispensaries (such as Jan Aushadhi Kendras) and community clinics provide essential medications at a fraction of branded retail cost, yet almost none expose machine-readable inventory or operating hours. When AI assistants attempt to help patients locate affordable medicines, they are forced to rely on outdated listings or fragile HTML scraping.

## Architecture (Open Agentic Web Standards)
MedBridge serves both human visitors and autonomous AI agents from a lightweight, zero-scrape architecture:
1. **Semantic Discovery (`Schema.org` JSON-LD):** Embedded `MedicalWebPage` structured metadata directly inside `index.html`.
2. **Capability Manifest (`/agent.json`):** Declares supported agent actions (`query_medicine_availability`), HTTP methods, and query parameters.
3. **Deterministic Data Payload (`/clinics.json`):** Exposes strict ISO-8601 operating intervals (`08:30-21:00`), standardized generic drug names, real-time stock flags, and transparent INR pricing.

## Availability Ranking Model
To help AI agents recommend the most reliable clinic rather than only the nearest one, queries evaluate:

$$S = w_1 \cdot A_{\text{stock}} + w_2 \cdot \left(1 - \frac{d}{d_{\max}}\right) + w_3 \cdot R_{\text{freshness}}$$

where $A_{\text{stock}} \in \{0,1\}$ verifies active inventory, $d$ is patient distance, and $R_{\text{freshness}}$ measures inventory timestamp recency.

## Tech Stack
- **Frontend & UI:** HTML5, Vanilla CSS, ES6 JavaScript
- **Agentic Web Standards:** Schema.org JSON-LD, Custom Agent Manifest (`agent.json`), RESTful Static JSON Endpoints
- **Deployment:** GitHub Pages

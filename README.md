# HealthGuard — Health Risk Awareness Concept

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2FHealthGuard-Health-Risk-Awareness-System-181717?style=flat-square&logo=github)](https://github.com/kalyan870/HealthGuard-Health-Risk-Awareness-System) [![Primary language](https://img.shields.io/badge/Primary%20language-HTML-2563eb?style=flat-square)](https://github.com/kalyan870/HealthGuard-Health-Risk-Awareness-System) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://kalyan870.github.io/HealthGuard-Health-Risk-Awareness-System/)

<p align="center"><strong>A health-awareness project concept for turning basic user inputs into an understandable risk estimate.</strong></p>

## Preview locally

This repository is a dependency-free static HTML concept. From the repository root, start Python's built-in web server:

```bash
python -m http.server 8000
```

Open <http://localhost:8000/>. The screenshots and architecture notes show the concept scope; planned flows are not connected backend features.

## Live preview

![Live screenshot of HealthGuard — Health Risk Awareness Concept](docs/screenshots/live-preview.png)

[Open the live app →](https://kalyan870.github.io/HealthGuard-Health-Risk-Awareness-System/)

## Intended experience

The project description proposes an interface that accepts basic health-related inputs and presents an estimated risk level to support early awareness. Any eventual experience should explain the inputs and limits behind the estimate and direct users to qualified care for medical decisions.

## Conceptual workflow

```mermaid
flowchart LR
  U[User-provided inputs] --> V[Input validation — planned]
  V --> M[Risk estimation — planned]
  M --> X[Plain-language result and limitations — planned]
  X --> U
```

This diagram describes planned functionality. The repository includes a single-file static HTML concept preview with a hard-coded sample response. It has no user-input form, risk model/rules, backend, clinical evidence, or evaluation dataset. Opening `index.html` is enough to view the mock interaction; no build or install step exists.

## Limitations and next steps

To move beyond a concept, add a real interface and model/rule implementation, document the data source and validation approach, and explain clinical limitations. Do not use this preview to diagnose or treat a condition.


## Live concept preview

[Open the interactive prototype](https://kalyan870.github.io/HealthGuard-Health-Risk-Awareness-System/). This is a static concept preview using sample data, not a production backend. See the limitation notice in the app.

## Architecture


![HealthGuard-Health-Risk-Awareness-System architecture map](docs/images/healthguard-health-risk-awareness-system-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/healthguard-health-risk-awareness-system-architecture.svg)

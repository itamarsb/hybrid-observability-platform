# Hybrid Observability Platform

**Language:** **English (US)** | [Português (Brasil)](README.pt-BR.md)

[![Application CI][application-ci-badge]][application-ci-link]
[![Markdown Lint][markdown-lint-badge]][markdown-lint-link]

[application-ci-badge]: https://github.com/itamarsb/hybrid-observability-platform/actions/workflows/app-ci.yml/badge.svg?branch=main
[application-ci-link]: https://github.com/itamarsb/hybrid-observability-platform/actions/workflows/app-ci.yml
[markdown-lint-badge]: https://github.com/itamarsb/hybrid-observability-platform/actions/workflows/markdown-lint.yml/badge.svg?branch=main
[markdown-lint-link]: https://github.com/itamarsb/hybrid-observability-platform/actions/workflows/markdown-lint.yml

A local-first observability platform that collects metrics, logs, and traces from an
instrumented FastAPI service through OpenTelemetry. Prometheus, Loki, Tempo, and Grafana
provide local storage, querying, visualization, and investigation workflows. An optional
AWS integration is planned for short-lived hybrid validation.

> **Status:** the instrumented application, six-service local stack, provisioned Grafana
> health dashboard, application CI, and end-to-end local validator are operational. Load
> testing, alerting, platform CI, and the optional AWS path remain on the roadmap.

## What this project demonstrates

- vendor-neutral application instrumentation with OpenTelemetry;
- multi-signal telemetry pipelines through the OpenTelemetry Collector;
- local metrics, logs, and traces with Prometheus, Loki, and Tempo;
- provisioned Grafana data sources and a version-controlled platform health dashboard;
- repeatable local deployment with Docker Compose;
- controlled latency, dependency, and error scenarios;
- automated end-to-end validation of service health and telemetry delivery;
- application quality checks, tests, container build, and smoke testing in GitHub Actions;
- practical controls for secrets, retention, cardinality, and future cloud cost.

## Architecture

```mermaid
flowchart TB
    CLIENT["Client or validator"] --> API["FastAPI service"]
    API --> OTEL["OpenTelemetry Collector"]
    OTEL --> PROM["Prometheus"]
    OTEL --> LOKI["Loki"]
    OTEL --> TEMPO["Tempo"]
    PROM --> GRAFANA["Grafana"]
    LOKI --> GRAFANA
    TEMPO --> GRAFANA
    OTEL -. "planned optional export" .-> AWS["CloudWatch and X-Ray"]
```

Local storage is the default. The future AWS export must be enabled explicitly and will
not replace the local backends.

| Signal | Source | Current local destination | Planned AWS destination |
| :---: | :---: | :---: | :---: |
| Metrics | FastAPI / Collector | Prometheus | CloudWatch Metrics |
| Logs | FastAPI / containers | Loki | CloudWatch Logs |
| Traces | FastAPI | Tempo | AWS X-Ray |
| Visualization | All local backends | Grafana | AWS consoles / Grafana data sources |

See [the architecture documentation](docs/architecture.md) for component responsibilities
and telemetry flows.

## Technology stack

| Area | Technology | Status |
| :---: | :---: | :---: |
| Reference workload | Python, FastAPI, Uvicorn | Implemented |
| Instrumentation and collection | OpenTelemetry SDK and Collector | Implemented |
| Metrics | Prometheus | Implemented |
| Logs | Loki | Implemented |
| Traces | Tempo | Implemented |
| Visualization | Grafana | Implemented |
| Local orchestration | Docker Compose | Implemented |
| Application CI | GitHub Actions | Implemented |
| End-to-end validation | Python standard library | Implemented |
| Load testing | k6 | Planned |
| AWS provisioning | Terraform | Planned |

## Quick start

### Prerequisites

- Python 3.12 or later for the standalone validator (Python 3.12 or 3.13 for
  native application development, as specified in `app/pyproject.toml`);
- Docker Engine or Docker Desktop with Docker Compose v2;
- Git.

The complete list of required host ports is in the
[Local Stack Validation](docs/operations/local-stack-validation.md) guide.

Clone the repository and enter its directory:

```bash
git clone https://github.com/itamarsb/hybrid-observability-platform.git
cd hybrid-observability-platform
```

Run the end-to-end validator on Windows PowerShell:

```powershell
python .\scripts\validate-local-stack.py
```

On Linux or macOS:

```bash
python3 ./scripts/validate-local-stack.py
```

The validator builds and starts the stack, checks all six services, generates controlled
traffic, and checks that metrics, logs, and traces reached their respective backends.
The additional HTTP 503 check compares a newly returned trace ID with a structured
Loki event and the corresponding Tempo server span, alongside route-level Prometheus
metrics. The check passed during a local integration run on 2026-11-20, alongside
11 passing offline correlation unit tests. The validator leaves the stack running
and preserves all named volumes.

After validation, open:

| Interface | URL |
| :---: | :---: |
| Application API documentation | <http://127.0.0.1:8000/docs> |
| Grafana | <http://127.0.0.1:3000> |
| Prometheus | <http://127.0.0.1:9090> |

Grafana uses `admin` / `admin` by default in local mode unless the credentials are
overridden through environment variables.

Stop the containers and network while preserving telemetry and Grafana volumes:

```bash
docker compose down
```

Do not add `--volumes` or `-v` unless permanent deletion of all local project data is
intentional.

For the complete validation contract and troubleshooting guidance, see
[Local Stack Validation](docs/operations/local-stack-validation.md).

For a request-specific HTTP failure investigation using Prometheus, Loki, and Tempo,
see the [HTTP Error Investigation Runbook](docs/operations/http-error-investigation.md).
The runbook documents the manual investigation workflow. Automated per-request
correlation verification is implemented in the local validator; its first
successful local integration run is documented in the
[HTTP Correlation Validation Record](docs/operations/http-correlation-validation-2026-11-20.md).

For standalone application execution, endpoints, and development tests, see the
[application documentation](app/README.md).

## Operating modes

### Local

The implemented default mode requires no AWS account or cloud credentials. Telemetry
remains in project-owned Docker volumes with bounded retention.

### Hybrid — planned

The planned hybrid mode will add selected AWS exporters while keeping the local pipeline
active. It is intended for short-lived integration validation rather than permanent
duplication of all telemetry.

## Repository layout

```text
.
├── .github/workflows/        # Application CI and Markdown lint
├── .markdownlint.yaml        # Markdown formatting policy
├── app/                      # Instrumented FastAPI service and tests
├── docs/
│   ├── adr/                  # Architecture decision records
│   ├── operations/           # Validation and troubleshooting guides
│   ├── screenshots/          # Reviewed, sanitized evidence
│   └── architecture.md       # System design and telemetry flow
├── observability/
│   ├── collector/            # OpenTelemetry Collector configuration
│   ├── grafana/              # Provisioning and dashboard definitions
│   ├── loki/                 # Log backend configuration
│   ├── prometheus/           # Metrics backend configuration
│   └── tempo/                # Trace backend configuration
├── scripts/                  # Cross-platform validation tools
└── compose.yaml              # Local six-service platform
```

Directories are added only when they contain working artifacts. Planned components are
described in the roadmap instead of being represented by empty placeholders.

## Engineering decisions

- [ADR 0001 — Use the OpenTelemetry Collector](docs/adr/0001-use-opentelemetry-collector.md)
- [ADR 0002 — Use a local Grafana observability stack](docs/adr/0002-use-prometheus-instead-of-mimir.md)
- [ADR 0003 — Keep local telemetry ephemeral](docs/adr/0003-store-telemetry-locally.md)
- [ADR 0004 — Make AWS export optional](docs/adr/0004-make-cloudwatch-export-optional.md)

## Validation evidence

The repository keeps a small set of reviewed screenshots as reproducible engineering
evidence. Runtime telemetry and generated backend data remain outside Git.

### Application CI

Quality checks, automated tests, container build, and smoke testing complete successfully
in GitHub Actions.

![Successful Application CI workflow](docs/screenshots/ci/application-ci-success.png)

### Provisioned platform health dashboard

Grafana queries provisioned Prometheus data and shows the application metrics endpoint,
OpenTelemetry Collector, and Prometheus targets as available.

![Grafana platform health dashboard](docs/screenshots/grafana/grafana-dashboard-success.png)

### End-to-end local validation

The cross-platform validator confirms service health and verifies delivery of application
metrics to Prometheus, logs to Loki, and traces to Tempo.

![Successful local stack validation](docs/screenshots/validation/local-stack-validation-success.png)

A separate [local HTTP correlation validation record](docs/operations/http-correlation-validation-2026-11-20.md)
documents a successful 16/16 run and 11 passing unit tests on 2026-11-20.
The screenshot above belongs to an earlier validation run and must not be
interpreted as evidence of the newer 16-check execution. A separate manual
Grafana investigation on 2026-11-21 recovered matching Loki records and a
Tempo trace by the same request ID; see the validation record for links to
the existing screenshots, which retain their original generic filenames.

### Application telemetry under controlled load

The provisioned application dashboard exposes request rate, HTTP error rate, P95 and P99
latency, route-level behavior, controlled scenarios, simulated dependencies, and
correlated structured logs.

![Application overview under controlled load](docs/screenshots/grafana/application-overview-under-load.png)

See the [application observability guide](docs/operations/application-observability.md) for indicator interpretation and
error investigation.

## Guardrails

- Local mode is the safe default.
- Secrets, credentials, Terraform state, and runtime telemetry are never committed.
- Observability interfaces bind locally unless a documented scenario requires otherwise.
- Retention starts at 48 hours for metrics and 24 hours for logs and traces.
- Trace sampling, log filtering, and metric cardinality are validated before AWS export.
- Future hybrid resources must be tagged, time-bounded, and removed after validation.
- Screenshots and sample data must not expose account IDs, credentials, tokens, or
  personal data.

See [SECURITY.md](SECURITY.md) for vulnerability reporting and security expectations.

## Roadmap

- [x] Define architecture, scope, and engineering decisions
- [x] Implement and test the instrumented FastAPI service
- [x] Add the local OpenTelemetry, Prometheus, Loki, Tempo, and Grafana stack
- [x] Provision Grafana data sources and the platform health dashboard
- [x] Add reproducible end-to-end local validation
- [x] Publish baseline CI, dashboard, and validation evidence
- [x] Add application telemetry dashboards and cross-signal investigation links
- [ ] Add alerting and Prometheus recording rules
- [ ] Add k6 workloads and sustained failure scenarios
- [ ] Run full-platform validation, security scanning, and cleanup checks in CI
- [ ] Provision the optional AWS path with Terraform
- [x] Publish a complete metrics-to-logs-to-traces investigation runbook
- [x] Implement per-request HTTP 503 correlation assertions across Loki and Tempo
- [x] Record a successful local full-stack execution of the correlation check

## Definition of done

The first release is complete when a new user can clone the repository, start local mode,
generate a controlled workload, investigate one request across metrics, logs, and traces,
run automated platform checks in CI, and remove project resources through documented
commands. Hybrid mode must additionally prove bounded AWS export and successful cleanup.

## Non-goals

- production hosting or 24/7 availability;
- a managed observability service;
- long-term telemetry archival;
- production compliance certification;
- a Kubernetes deployment in the initial release;
- monitoring third-party systems without authorization.

## License

Licensed under the [Apache License 2.0](LICENSE).

---

## 📈 Repository Metrics

[![Flag Counter][visitor-counter-image]][visitor-counter-link]

[visitor-counter-image]: https://s05.flagcounter.com/count/2wro/bg_FFFFFF/txt_000000/border_CCCCCC/columns_8/maxflags_120/viewers_0/labels_1/pageviews_1/flags_0/percent_0/
[visitor-counter-link]: https://info.flagcounter.com/2wro

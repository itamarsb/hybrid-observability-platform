# Local Stack Validation

**Language:** **English (US)** | [Português (Brasil)](local-stack-validation.pt-BR.md)

## Purpose

The local stack validator provides a reproducible end-to-end check of the Hybrid
Observability Platform. It verifies not only that the containers are running, but also
that the application can emit metrics, logs, and traces and that each signal reaches its
intended local backend.

The validator is designed to run consistently on Windows, Linux, macOS, and GitHub
Actions. It uses only the Python standard library and the Docker CLI.

## Prerequisites

- Python 3.12 or later;
- Docker Engine or Docker Desktop with Docker Compose v2;
- the Docker daemon running;
- host loopback TCP ports `3000`, `3100`, `3200`, `4317`, `4318`, `8000`,
  `8888`, `8889`, `9090`, `13133`, and `24224` available, plus UDP `24224`;
- permission to build images and start containers.

The validator runs independently of the application package's Python version constraint.
Run all commands from the repository root.

## Run the validation

Windows PowerShell:

```powershell
python .\scripts\validate-local-stack.py
```

Linux or macOS:

```bash
python3 ./scripts/validate-local-stack.py
```

The telemetry backends are eventually consistent. By default, the validator waits up to
60 seconds for generated telemetry to become queryable. Increase that interval on slower
workstations or CI runners:

```powershell
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

## Offline correlation unit tests

The parser assertions are independent of Docker and can be executed on any
machine with Python 3.12 or later:

```bash
python -m unittest discover -s scripts/tests -v
```

The offline tests reject mismatched IDs, error events, routes, statuses, and
services. They do not verify that the running Collector delivers telemetry.
The GitHub Actions application workflow runs them whenever application or
script code changes.

## Validation sequence

The checks run in a fixed order and stop at the first failure:

1. validate the resolved Docker Compose configuration;
2. build and start the local stack with Docker Compose;
3. confirm that all six Compose services are running and healthy;
4. query the OpenTelemetry Collector health endpoint;
5. query the Prometheus health endpoint;
6. query the Loki readiness endpoint;
7. query the Tempo readiness endpoint;
8. query the Grafana health endpoint;
9. query the application liveness endpoint;
10. query the application readiness endpoint;
11. confirm that the Prometheus scrape targets are up;
12. generate deterministic application, latency, and controlled-error requests;
13. confirm that custom application metrics reached Prometheus;
14. confirm that structured application logs reached Loki;
15. confirm that application traces reached Tempo;
16. issue another controlled HTTP 503, require its `trace_id` in the JSON
    response, confirm the route/status metric in Prometheus, and verify a
    structured Loki error log and a matching Tempo HTTP server span with that
    exact trace ID.

The sixteenth item is **one composite correlation check**. The first 15
checks and the composite check make 16 checks in total. Prometheus metrics are route-level aggregates; the
per-request correlation is established by the response, Loki, and Tempo.
The new correlation parser is covered by offline unit tests. A successful local
16/16 integration run on 2026-11-20 is documented in the
[HTTP Correlation Validation Record](http-correlation-validation-2026-11-20.md).

The controlled error generated during validation is intentional. An HTTP `503` response
from that scenario is expected and is used to validate error telemetry.

## Successful result

A successful run ends with:

```text
Validation completed successfully: 16/16 checks passed.
The stack remains running and all named volumes are preserved.
```

Exit code `0` means that every check passed. Exit code `1` means that a prerequisite was
missing or a validation check failed.

The validator does not stop the platform or remove telemetry after completion. This makes
the generated signals available for investigation in Grafana. A complete local run
returned `16/16 checks passed` on 2026-11-20; see the
[record of that execution](http-correlation-validation-2026-11-20.md).
The existing versioned validation screenshot belongs to an earlier run and
should not be presented as proof of the newer correlation check.

## Inspect the running platform

After a successful run, the main local interfaces are:

| Component | URL |
| --- | --- |
| Application API documentation | <http://127.0.0.1:8000/docs> |
| Grafana | <http://127.0.0.1:3000> |
| Prometheus | <http://127.0.0.1:9090> |

Grafana uses `admin` / `admin` by default in local mode unless
`GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` are set in the environment.

## Stop the stack safely

Stop and remove the project containers and network while preserving all named volumes:

```powershell
docker compose down
```

Do not add `--volumes` or `-v` when the telemetry databases and Grafana configuration
must be preserved. Removing the named volumes permanently deletes the locally stored
Prometheus metrics, Loki logs, Tempo traces, and Grafana state.

## Troubleshooting

### Docker is not available

Confirm that Docker Desktop or Docker Engine is running:

```powershell
docker version
docker compose version
```

### A container is unhealthy

Inspect service state and recent logs:

```powershell
docker compose ps
docker compose logs --tail 100 <service-name>
```

Replace `<service-name>` with `app`, `otel-collector`, `prometheus`, `loki`, `tempo`, or
`grafana`.

### Telemetry is not found before the timeout

Run the validator with a longer telemetry timeout:

```powershell
python .\scripts\validate-local-stack.py --telemetry-timeout 120
```

If the failure remains, inspect the application and Collector logs:

```powershell
docker compose logs --tail 100 app otel-collector
```

### A local port is already in use

Stop the conflicting process or stack before retrying. On Windows, identify the process
using a port with:

```powershell
Get-NetTCPConnection -LocalPort <port-number>
```

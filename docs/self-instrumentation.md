# Instrumenting the MCP Server Itself

The SigNoz MCP server ships with built-in OpenTelemetry instrumentation for its
**own** behavior — traces of incoming/outgoing HTTP, application metrics, and Go
runtime metrics. This is separate from the telemetry it *queries* on your behalf.

Export is **off by default**. It turns on only once you point it at an OTLP
endpoint. This doc shows how.

## What gets emitted

| Signal  | Source                                                        | Exported via |
| ------- | ------------------------------------------------------------- | ------------ |
| Traces  | OTel SDK + `otelhttp` (HTTP server/client spans)              | OTLP gRPC    |
| Metrics | Application metrics + Go runtime metrics (`contrib/runtime`)  | OTLP gRPC    |
| Logs    | Emitted as JSON to **stderr** — *not* exported over OTLP      | stderr only  |

There is no OTLP log exporter, so `OTEL_LOGS_EXPORTER` is unused.

## Configuration

The OTLP exporters read the standard OpenTelemetry environment variables. The
server adds two convenience switches (`OTEL_TRACES_EXPORTER` / `OTEL_METRICS_EXPORTER`)
to disable a signal individually.

| Variable                            | Purpose                                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT`       | OTLP **gRPC** endpoint for the server's own traces + metrics. Setting this enables export. |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`  | Trace-specific endpoint; overrides `OTEL_EXPORTER_OTLP_ENDPOINT` for traces.            |
| `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` | Metrics-specific endpoint; overrides `OTEL_EXPORTER_OTLP_ENDPOINT` for metrics.         |
| `OTEL_EXPORTER_OTLP_HEADERS`        | Extra OTLP headers, e.g. the SigNoz Cloud ingestion key (see below).                      |
| `OTEL_RESOURCE_ATTRIBUTES`          | Resource attributes, e.g. `service.name=signoz-mcp-server`.                               |
| `OTEL_TRACES_EXPORTER=none`         | Disable trace export even when an endpoint is set.                                        |
| `OTEL_METRICS_EXPORTER=none`        | Disable metrics export + runtime metrics even when an endpoint is set.                    |

> Endpoint scheme matters for gRPC: `https://…` enables TLS, `http://…` is plaintext.

## Setup: export to SigNoz Cloud

SigNoz Cloud ingestion needs the OTLP endpoint for your region plus an
**ingestion key** (Settings → **Ingestion Settings**). This is a *different*
credential from the **API key** the server uses to query SigNoz.

Find your region under **Settings → Ingestion** (e.g. `us`, `eu`, `in`), then:

```bash
# OTel self-instrumentation -> SigNoz Cloud (region: us)
export OTEL_EXPORTER_OTLP_ENDPOINT="https://ingest.us.signoz.cloud:443"
export OTEL_EXPORTER_OTLP_HEADERS="signoz-ingestion-key=<YOUR_INGESTION_KEY>"
export OTEL_RESOURCE_ATTRIBUTES="service.name=signoz-mcp-server"
```

Region → endpoint:

| Region | OTLP endpoint                       |
| ------ | ----------------------------------- |
| `us`   | `https://ingest.us.signoz.cloud:443` |
| `eu`   | `https://ingest.eu.signoz.cloud:443` |
| `in`   | `https://ingest.in.signoz.cloud:443` |

## Setup: export to a self-hosted SigNoz / OTel Collector

Point at your collector's OTLP gRPC port (plaintext example):

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:4317"
export OTEL_RESOURCE_ATTRIBUTES="service.name=signoz-mcp-server"
```

No ingestion key/header is needed for a self-hosted collector unless you've put
auth in front of it.

## Full example (HTTP mode + self-instrumentation)

A `.env` file (the repo gitignores `.env`):

```bash
# --- Querying SigNoz (read path) ---
SIGNOZ_URL=https://<your-tenant>.<region>.signoz.cloud
SIGNOZ_API_KEY=<YOUR_API_KEY>          # Settings -> API Keys (NOT the ingestion key)

# --- HTTP transport ---
TRANSPORT_MODE=http
MCP_SERVER_PORT=8000

# --- OTel self-instrumentation -> SigNoz Cloud ---
OTEL_EXPORTER_OTLP_ENDPOINT=https://ingest.<region>.signoz.cloud:443
OTEL_EXPORTER_OTLP_HEADERS=signoz-ingestion-key=<YOUR_INGESTION_KEY>
OTEL_RESOURCE_ATTRIBUTES=service.name=signoz-mcp-server
```

Build and run:

```bash
make build
set -a && . ./.env && set +a && ./bin/signoz-mcp-server
```

> **Credential hygiene:** the **API key** queries SigNoz; the **ingestion key**
> ships the server's own telemetry. Don't swap them, and keep both out of version
> control and shell history.

## Verifying it works

1. **Check startup logs.** You should see both lines:

   ```
   OpenTelemetry tracer initialized successfully
   OpenTelemetry meter provider initialized successfully
   ```

   If export is not configured, the server starts fine but does not emit these
   for an active exporter — telemetry simply stays local.

2. **Watch for export errors.** OTLP export is batched (traces per batch,
   metrics on an interval ~60s). A bad endpoint/key surfaces as OTLP/connection
   errors in the logs; no errors after a minute means the TLS handshake and auth
   succeeded.

3. **Look in SigNoz.** After 1–2 minutes, find the service
   **`signoz-mcp-server`** in the Services list, with traces and runtime metrics.
   Traces stay sparse until an MCP client connects and issues tool calls —
   generate some load to populate them.

## Turning a signal off

Disable just one signal while keeping the endpoint configured:

```bash
export OTEL_TRACES_EXPORTER=none    # metrics still export
export OTEL_METRICS_EXPORTER=none   # traces still export
```

To disable all self-instrumentation export, leave the OTLP endpoint variables
unset.

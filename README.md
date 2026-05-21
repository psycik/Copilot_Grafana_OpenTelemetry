# Copilot Grafana OpenTelemetry

This repository adapts the official GitHub Copilot observability dashboard from the Microsoft Learn guide for a Grafana Tempo backend. Instead of sending GitHub Copilot telemetry through Azure Monitor/Application Insights and querying it with KQL, this project keeps the workflow in Grafana by storing OpenTelemetry data in Tempo and querying it with TraceQL.

## Sample dashboard

![Sample Grafana dashboard for GitHub Copilot telemetry in Tempo](docs/sample-dashboard.png)

## What is in this repo

- `GitHubCopilot-Tempo-Template.json` - a Grafana dashboard for GitHub Copilot telemetry stored in Tempo
- `docker-compose.yml` - a minimal Tempo container definition
- `tempo.yaml` - Tempo configuration with OTLP receivers, local storage, and TraceQL metrics support

The dashboard is built to visualize the same kinds of signals highlighted in the original guide:

- total operations
- input and output token usage
- model usage and latency
- time to first token (TTFT)
- tool and hook activity
- recent traces and error traces

## How this differs from the Microsoft guide

The Microsoft Learn article uses this pipeline:

`GitHub Copilot -> OpenTelemetry Collector -> Application Insights -> Grafana (Azure Monitor datasource)`

This repository uses a simpler Tempo-based pipeline:

`GitHub Copilot -> Tempo -> Grafana (Tempo datasource)`

That makes this project useful if you want GitHub Copilot observability in a self-hosted Grafana stack without depending on Azure Monitor queries.

## Prerequisites

You will need:

- Docker
- a Grafana instance
- a Tempo datasource in Grafana
- GitHub Copilot OpenTelemetry export enabled in your client

Notes:

- The current `docker-compose.yml` uses fixed host volume paths under `/mnt/cache/...`. Update those paths for your environment before starting Tempo.
- This repository does not provision Grafana for you. It only provides the Tempo config and dashboard JSON.

## Quick start

1. Edit `docker-compose.yml` so the mounted config and data paths match your machine.
2. Start Tempo:

   ```bash
   docker compose up -d
   ```

3. In Grafana, add a **Tempo** datasource that points at your Tempo instance, typically `http://localhost:3200`.
4. Import `GitHubCopilot-Tempo-Template.json` into Grafana.
5. Select your Tempo datasource when prompted for the `tempo_ds` variable.
6. Generate some GitHub Copilot activity and open the dashboard.

## Enable GitHub Copilot telemetry

The Microsoft Learn article points to the Visual Studio Code Copilot monitoring guide. A minimal VS Code `settings.json` example is:

```json
{
  "github.copilot.chat.otel.enabled": true,
  "github.copilot.chat.otel.exporterType": "otlp-http",
  "github.copilot.chat.otel.otlpEndpoint": "http://localhost:4318",
  "github.copilot.chat.otel.captureContent": true
}
```

Important:

- `captureContent` can include prompts, responses, tool arguments, and code content. Only enable it in environments where that is acceptable.
- VS Code Copilot telemetry uses `service.name = copilot-chat` by default.
- This dashboard also includes `github-copilot` as a source value, so it can be used with Copilot CLI style traces that use that resource service name.

If you use a custom `OTEL_SERVICE_NAME`, update the dashboard's **Source** variable to match your emitted `resource.service.name`.

## Tempo and dashboard requirements

This dashboard depends on Tempo features beyond basic trace search:

- OTLP ingestion on ports `4317` and `4318`
- TraceQL queries
- TraceQL metrics support

The included `tempo.yaml` enables:

- OTLP HTTP and gRPC receivers
- local trace storage
- the metrics generator
- local blocks flushing for TraceQL metrics queries

The bundled files are currently aligned with:

- Tempo `2.10.4`
- Grafana `12.3.1` or compatible versions that support the imported panel types and Tempo queries

## Dashboard variables

The imported dashboard includes these main variables:

- `tempo_ds` - the Tempo datasource
- `source` - defaults to `copilot-chat` and `github-copilot`
- `copilotTraceId` - hidden textbox used for trace drilldown panels

## Attribution

This repository is based on the GitHub Copilot observability work published by Microsoft:

- Microsoft Learn: [Monitor AI coding agents with Grafana, OpenTelemetry, and Application Insights](https://learn.microsoft.com/en-us/azure/managed-grafana/grafana-opentelemetry-app-insights#github-copilot)
- VS Code docs: [Monitoring GitHub Copilot agents](https://code.visualstudio.com/docs/copilot/guides/monitoring-agents)

The dashboard in this repo is a Tempo/TraceQL adaptation of the GitHub Copilot dashboard described in that guide.

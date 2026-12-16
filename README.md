# Clinker Vision

Fault detection for the clinker elevator at a cement plant. The elevator moves a loop of steel buckets (godets) through a hot, dusty line, and the plant needs to know when a bucket lip is bent or short, or when side plates overlap.

The system runs two camera lanes, each inside its own operating window:

- **CAM-1 (night):** godet lips.
- **CAM-4 (day):** side-plate overlap.

It tracks each godet across passes and raises an alert only when the evidence holds, instead of acting on one frame. The review viewer shows the evidence frame, the marked bucket, the measurements, and the alert timeline.

![Clinker Vision alert viewer](docs/assets/clinker-vision.webp)

*Built-in preview with synthetic evidence and demo labels. The confidence-style scores shown in the viewer are demonstration values; the production v2 contract reports `DAMAGE` events and row-count measurements. These are not production frames.*

Built during an industrial internship at Holcim by Redha Meddour and Louai Nasrellah Soufi.

## Architecture

```text
RTSP camera (CAM-1 / CAM-4)
  -> ordered 25 FPS JPEG intake (Go pipeline)
  -> gRPC model service (Python, CPU-only ONNX bundles)
  -> Tier-1 measurements + Tier-2 godet state and damage events
  -> alerting, deduplication, sparse evidence cache
  -> SQLite alert store
  -> localhost REST API and HTML review viewer
```

- The pipeline accepts dense ordered frames with backpressure. A lost or slow frame is counted, never silently treated as good input.
- Tier-2 responses carry replayable damage events with stable deduplication keys. The pipeline correlates candidate frame IDs with cached evidence frames.
- The model service stores restart snapshots, so the pipeline and model can restart without losing godet state.
- The viewer and API listen on localhost only. There is no remote access or authentication layer by design.

## Repository layout

| Path | Contents |
| --- | --- |
| `cmd/pipeline/` | Main Go pipeline binary |
| `internal/` | Ingest, inference client, alerting, evidence, store, metrics, and web viewer |
| `godet-damage-detector-model/` | Python gRPC model service, calibration bundles, and model documentation |
| `proto/` | Inference protobuf definitions (v1 and v2) |
| `deploy/`, `docker-compose.yml` | Local and plant deployment |
| `docs/` | Deployment and contract adoption notes |
| `Docs/` | Requirements, architecture, data model, security, and runbook documents |
| `RUN-CAM4.md`, `RUN-SERVER.md` | Camera setup and plant server operations |

## Quick start

Requirements: Go 1.25 or newer, Docker Compose, and Python 3.10 or newer for the model service.

Run the Go checks:

```bash
make fmt vet test race
make check
```

Create the runtime configuration. It holds the camera URL and must stay out of Git:

```bash
install -D -m 600 deploy/config.example.yaml config/config.yaml
```

Replace the placeholder in `config/config.yaml` with the real RTSP URL, then run the pipeline:

```bash
go run ./cmd/pipeline -config config/config.yaml
```

Or build and start the stack with Compose. Compose builds the model service from `godet-damage-detector-model/`, mounts the calibration bundles read-only, and keeps model state in `model-state/`. The model container is limited to 2 CPU and 2 GiB:

```bash
docker compose up --build
```

The viewer is available at `http://127.0.0.1:8080` by default (`WEB_PORT` changes the host port).

Model service quickstart and tests live in [godet-damage-detector-model/README.md](godet-damage-detector-model/README.md):

```bash
cd godet-damage-detector-model
python -m pytest tests/ -q
```

## HTTP endpoints

```text
GET  /health/live
GET  /health/ready
GET  /metrics
GET  /
GET  /api/v1/status
GET  /api/v1/alerts
GET  /api/v1/alerts/{alert_id}
GET  /api/v1/alerts/{alert_id}/evidence
POST /api/v1/alerts/{alert_id}/seen
```

Alert listing supports `camera`, `fault`, `unseen`, `since`, `limit`, and opaque `cursor` filters.

## Documentation

- [godet-damage-detector-model/README.md](godet-damage-detector-model/README.md): model service, v2 contract, CAM-4 lane, and operational limits
- [RUN-CAM4.md](RUN-CAM4.md): step-by-step CAM-1 and CAM-4 setup
- [RUN-SERVER.md](RUN-SERVER.md): day-to-day operation on the plant server
- [docs/deployment.md](docs/deployment.md): Ubuntu host setup, permissions, RTSP checks, backup, and service management
- [docs/contract-adoption.md](docs/contract-adoption.md): v1 to v2 contract decision
- [Docs/ProjectsDocs/](Docs/ProjectsDocs): SRS, architecture, data model, security, and deployment runbook

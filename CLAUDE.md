# CLAUDE.md

> 🧠 **Brain:** Global rules → `~/.claude/CLAUDE.md` (canonical: `ai-brain-repository/global/CLAUDE.md`) + `~/.claude/docs/`.
> Wiki: [[monitor-grafana]] · Skills: [[grafana-screenshot-pipeline]], [[docker-compose-ops]]. This file lists ONLY what is unique to this project.

<!-- BRAIN:CONTEXT (auto-generated from the wiki note — edit the note, then run scripts/sync-context.py) -->
## Context
- **Group:** apps · Family: Monitoring · **Tech:** Docker, Helm-K8s, Python, Terraform
- 📂 `~/projects/apps/monitor-grafana`
<!-- /BRAIN:CONTEXT -->


Guidance for Claude Code when working with this repository.

This repo works on `develop` (not `main`) — owner opt-out from the merge-into-main rule.

## Project Overview

Open-source monitoring stack: Grafana + Prometheus + a custom Python exporter with a **database-driven admin UI**,
so users add monitored services and labs through a web form instead of editing YAML. The catalog (systems, labs,
Grafana datasources) lives in **Postgres 16**; the exporter serves it to Prometheus via HTTP Service Discovery on
port 9119, so a new service reaches Prometheus within ~30 s — no Prometheus reload, no file edits, no restarts.

Probe types: HTTP, TCP, ICMP, SSL, LDAP, Keycloak, DATABASE (MySQL/MariaDB handshake), Postgres, Redis, MongoDB,
Elasticsearch, gRPC, DNS, Version detection (Spring Actuator / OpenAPI / Kubernetes / Camunda / Gateway / JSON / Monitor).

Tech: Python 3.11 (exporter + Flask + httpx + psycopg 3 + aiosmtpd), Prometheus 2.54, Grafana, Blackbox exporter.

## Where things are

- `monitor_exporter/` — exporter (`exporter.py`), admin UI and HTTP-SD on :9119 in one Flask app (`admin_ui.py`, `sd_endpoints.py`), `datasource_sync.py` reconciles the `datasource` table into Grafana.
- `deployments/docker/` holds only symlinks to root files; the real `docker-compose.yml` is at the repo root. The Helm chart (`deployments/k8s-helm/`) is the canonical K8s/OpenShift artefact.
- `smtp_to_graph/` — optional SMTP → Microsoft Graph sidecar; ignore it unless the tenant sends mail via Graph.

Docs:
- Tables, per-type columns, init-db order, demo seed → `docs/DB.md` (read when changing schema, seed or adding a `system_type`)
- Adding and verifying one monitored service, metric names, agent pitfalls → `docs/AGENTS.md` (read when adding a target)
- Alert runbook and admin UI walkthrough → `docs/runbook.md` (read when an alert fires)
- Secret handling, pre-publish checklist → `docs/SECURITY.md` (read before committing config)

## Commands

```bash
docker compose up -d                        # lean local stack
COMPOSE_PROFILES=full docker compose up -d  # + 5 demo DB targets (postgres/mysql/redis/mongo/es), ~600 MB more RAM
docker compose down
docker compose logs -f monitor-exporter

# Endpoints
open http://localhost:3000                  # Grafana (password: GF_SECURITY_ADMIN_PASSWORD, see docker-compose.yml)
open http://localhost:9119/admin/           # CRUD systems/labs/datasources
curl http://localhost:9119/sd/http | jq     # what Prometheus sees
curl http://localhost:9119/sd/healthz       # liveness
curl http://localhost:9116/metrics | grep monitor_   # exporter metrics

# Tests
pip install -r requirements-test.txt
pytest tests/unit tests/dashboards tests/config   # fast, no stack needed
pytest tests/live --live                          # needs docker compose up (bundled-DB cases also need COMPOSE_PROFILES=full)
```

## Conventions

- **Dashboard `uid` prefix is `monitor-`** — used in cross-dashboard links.
- **Datasource UIDs** follow `monitor-<type>[-<lab>]` (e.g. `monitor-postgres-demo-a`). The internal monitoring DB is always `monitor-postgres`.
- **Adding a target = "+ New system" in the admin UI** (or SQL, see `docs/AGENTS.md`). The exporter rereads `monitored_system` every cycle and Prometheus refreshes HTTP-SD every 30 s. There are no YAML target files.
- **Dashboard variables are SQL** against `lab` + `datasource`; the overview dashboard uses `repeat: "system_group"` on its per-lab stat tile, so a new lab auto-creates a tile.
- **Each Python module exposes a `start_*()` function** invoked from `exporter.py main()` in a daemon thread. The main thread sleeps.
- **Tokens / passwords come from env vars** (see `.env.example`). Never commit a real credential.
- **The demo seed targets real public services**, plus two intentionally broken SSL rows — do not "fix" them (`docs/DB.md`).

## Pitfalls / gotchas

- **Admin UI / SD endpoints (:9119) are a hard Prometheus dependency.** If the exporter pod is down, Prometheus loses its blackbox/SSL/node target set after one HTTP-SD refresh (~30 s). The Helm chart has a readiness probe on the SD healthz endpoint; Prometheus uses the last good response between scrapes.
- **Admin UI requires Grafana basic auth enabled** (anonymous mode off). docker-compose sets `GF_SECURITY_ADMIN_PASSWORD`; on K8s the Secret must include the same key. Without a logged-in Grafana user, the admin UI 302s to the Grafana login page.
- **Datasource passwords use Grafana env-var refs** inside the chart (`password: ${GF_DS_POSTGRES_PASSWORD}`), NOT Helm `{{ .Values… }}` substitution, so the rendered ConfigMap has no plaintext passwords.
- **Seed SQL is mirrored by hand into the Helm chart** — see `docs/AGENTS.md` "Pitfalls that catch agents".
- **`tests/live/*` only runs with `--live`.** "0 tests collected" without the flag is expected.
- **Grafana re-reads provisioned dashboards ~10 s after a file edit.** Before rendering a screenshot, confirm the Grafana dashboard API already returns the new query (workflow: the global `grafana-screenshot-pipeline` skill).
- **Dashboard SQL is Postgres dialect** (details in `docs/DB.md`).
- **Six SD types use Blackbox modules**: HTTP / TCP / ICMP / SSL / GRPC / DNS. The rest (LDAP / Keycloak / DB / Postgres / Redis / Mongo / Elasticsearch / Version) are probed by the exporter itself.

## Deployment paths

| Path                | When to use                                    | Where it lives |
|---------------------|------------------------------------------------|----------------|
| docker-compose      | Local dev, small single-host install           | repo root      |
| Helm chart          | K8s / OpenShift, production                    | `deployments/k8s-helm/` |
| AWS (EKS+RDS)       | Public-cloud deploy on AWS                     | `deployments/aws/` |
| GCP (GKE+Cloud SQL) | Public-cloud deploy on GCP                     | `deployments/gcp/` |
| Cloud Run           | Run only admin UI + HTTP-SD (BYO Grafana/Prom) | `deployments/gcp/cloud-run/` |

When you change the exporter code or templates, mirror them into the chart: copy to
`deployments/k8s-helm/dev/monitor-grafana/` (Python files at chart root, Jinja templates under
`deployments/k8s-helm/dev/monitor-grafana/web_templates/`). The chart's `deployments/k8s-helm/dev/monitor-grafana/templates/` directory is reserved for K8s manifests.

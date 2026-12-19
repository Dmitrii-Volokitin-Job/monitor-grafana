# Monitoring database (`monitoring`, Postgres 16)

Read this when you change the schema, the seed files in `docker/init-db/`, or add a `system_type`.
For adding one monitored service step by step, see `docs/AGENTS.md`.

## Tables

Eight tables in `monitoring`:

| Table              | Edited by             | Read by                                  |
|--------------------|-----------------------|------------------------------------------|
| `lab`              | admin UI / SQL seed   | dashboards (dropdowns), admin UI         |
| `monitored_system` | admin UI / SQL seed   | exporter checks, SD endpoints, dashboards|
| `datasource`       | admin UI / SQL seed   | dashboard dropdowns, datasource_sync     |
| `health_check_history` | exporter          | Health Check Logs panels                 |
| `alert_state`      | exporter / webhook    | Alert History dashboard                  |
| `email_log`        | webhook / smtp_to_graph | Alert History dashboard (email rail)   |
| `maintenance_window` | admin UI / SQL seed | Historical Data dashboard maintenance panel |
| `maintenance_window_system` | admin UI / SQL seed | join: which systems each window covers |

## Per-type column usage on `monitored_system`

| system_type     | url               | db_host/db_port | extra                |
|-----------------|-------------------|-----------------|----------------------|
| HTTP            | full URL          | —               | `blackbox_module`    |
| TCP             | host:port         | —               | `blackbox_module`    |
| ICMP / NODE     | IP                | —               | `node_id`, `node_name`, `lab_group`, `node_type` |
| SSL             | host:port         | —               | `cert_alias`, `cert_description` |
| LDAP            | ldap[s]://uri     | —               | —                    |
| KEYCLOAK        | base URL          | —               | `realm_path`         |
| DATABASE        | display only      | required        | MySQL/MariaDB handshake |
| POSTGRES        | display only      | required        | —                    |
| REDIS           | display only      | required        | —                    |
| MONGODB         | display only      | required        | —                    |
| ELASTICSEARCH   | base URL          | —               | —                    |
| GRPC            | host:port         | —               | `blackbox_module` (grpc / grpc_plain) |
| DNS             | resolver IP       | —               | `blackbox_module` (dns_udp / dns_tcp) |
| VERSION         | endpoint URL      | —               | `version_strategy`   |

The required-field matrix lives in `admin_ui.REQUIRED_FIELDS` (`monitor_exporter/admin_ui.py`) — keep it in sync
if you add a type.

## Init-db file ordering

Postgres runs `docker/init-db/*.sql` alphabetically, and only on the first start of an empty data volume.
Current numbering:

- `01-schema.sql` — base tables
- `06-extend-monitored-system.sql` — adds type-discriminated columns + `lab`
- `07-seed-systems.sql` — demo systems + labs (real public services + SSL negatives)
- `08-datasource-and-new-types.sql` — `datasource` table
- `09-seed-new-types-and-datasources.sql` — Postgres/Redis/Mongo/ES/gRPC/DNS demos
- `10-seed-demo-history.sql` — backfilled synthetic check history (init-only, NOT idempotent by design)

New schemas must pick a number after their deps. Every seed edit must be mirrored into the Helm chart's ConfigMap
`deployments/k8s-helm/dev/monitor-grafana/templates/monitor-db-init.yaml` (manual contract, no auto-sync).

## Demo seed targets real services

Every row in `docker/init-db/*.sql` points at a real, reachable service so dashboards show live data on first boot —
not placeholder DOWNs (guarded by `tests/db/test_schema.py`). Public services used: `httpbin.org`, `dns.google:53`,
`one.one.one.one:53`, `1.1.1.1`, `8.8.8.8`, `github.com:443`, `ldap.forumsys.com:389`, `www.keycloak.org`,
`grpcb.in:9001`, `petstore3.swagger.io`, `play.grafana.org`. Two SSL rows are intentionally broken negatives
(`expired.badssl.com`, `self-signed.badssl.com`) so the SSL alerting pipeline can be observed firing — see
`docs/runbook.md`.

DB-style probes (Postgres/MySQL/Redis/Mongo/ES) use bundled containers because no public unauthenticated service
exists. They are gated behind `COMPOSE_PROFILES=full` in docker-compose and `demoTargets.enabled` (default `false`)
in the Helm chart. The seed rows point at `demo-postgres-target`, `demo-mysql-target`, `demo-redis-target`,
`demo-mongo-target`, `demo-es-target` — these only resolve when the profile/values toggle is on. Lean default
install: those probes show DOWN. Full profile: every dashboard panel has live data.

## Dashboard SQL

Dashboard variables are SQL queries against the `lab` + `datasource` tables; a new admin-UI row shows up in the
dropdown on the next dashboard load. rawSql in `dashboards/*.json` is Postgres dialect (double-quoted aliases,
`make_interval()` / `INTERVAL '1 day'`, `string_to_array()` for multi-value vars, `EXTRACT(EPOCH FROM …)`).

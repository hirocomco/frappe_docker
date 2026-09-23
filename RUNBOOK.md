# ERPNext (Hirocom) — Operations Runbook

Daily ops for the ERPNext instance at `https://erp.hirocom.co`.

## The one rule

**This stack runs from `pwd-bind-mounts.yml`, never from `compose.yaml`.**

`compose.yaml` is the upstream frappe_docker file. It is kept only for reference and
for building images. It defines no `db`, no `redis`, no bind mounts, no published
port, and it uses the stock `frappe/erpnext` image instead of our custom one.

`.env` sets `COMPOSE_FILE=pwd-bind-mounts.yml`, so a bare `docker compose` command
in this directory now resolves to the correct file automatically. Verify with:

```bash
docker compose config --services   # must list 11 services incl. db, redis-cache, redis-queue
```

If that prints only 7 services and no `db`, `COMPOSE_FILE` is missing from `.env`.
**`.env` is gitignored, so a fresh clone will not have it — re-add the line first.**

## Normal operations

```bash
cd /home/odeezl/opps/books/frappe_docker

docker compose up -d          # start (safe to re-run; converges)
docker compose ps             # status
docker compose logs -f backend
docker compose stop           # stop without removing
docker compose down           # remove containers (data is on bind mounts, so safe)
```

`create-site` exits 1 with `Site frontend already exists` on every `up`. **This is
normal** — it is a one-shot guard, not a failure. It never touches an existing site.

**Never use `docker compose down -v`.** The `-v` would delete named volumes. Our data
lives in `./data/`, so it would survive, but there is no reason to ever risk it.

## Where the data lives

| Path | Contents |
|------|----------|
| `./data/db-data` | MariaDB — the entire database |
| `./data/sites` | Site files, `site_config.json` (**holds `encryption_key`**), private/public files |
| `./data/logs` | Application logs |
| `./data/redis-queue-data` | Redis queue persistence |

All are **bind mounts**, not Docker volumes. Removing containers never removes data.
Site DB name: `_5e5899d8398b5f7b`. Site name: `frontend`.

Cold backup (best taken while the stack is stopped):

```bash
sudo tar czf ~/erpnext-backup-$(date +%Y%m%d).tar.gz \
  -C /home/odeezl/opps/books/frappe_docker data/db-data data/sites
```

## Reboot behaviour

All 9 long-running services use `restart: unless-stopped`; `configurator` and
`create-site` use `restart: "no"` (they are one-shot by design).

The Docker daemon does **not** honour `depends_on` when restarting containers at
boot, so services can start in any order. This is fine: services that start before
their dependencies crash and are restarted until they succeed.

Verified 2026-07-24 by starting the stack in deliberately hostile order
(frontend → websocket → backend → workers → redis → db last):
**fully converged and serving HTTP 200 in 30 seconds.** No intervention needed.

## Gotcha: stale-DNS 502s

nginx in the `frontend` container uses static upstream blocks with no `resolver`:

```
upstream backend-server { server backend:8000; }
```

It resolves `backend` **once at startup and caches the IP forever**. So if you
recreate `backend` while `frontend` keeps running, the frontend serves 502s against
a dead IP.

**Rule: whenever you recreate `backend`, restart `frontend` too.**

```bash
docker compose restart frontend
```

## Health checks

```bash
curl -s http://localhost:8080/api/method/ping          # {"message":"pong"}
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/login   # 200
docker compose ps                                       # db must be "healthy"
docker logs --tail 5 frappe_docker-queue-short-1        # "Listening on ...:short, ...:default"
```

Public URL returns **HTTP 302 to `hirocom.cloudflareaccess.com`** — that is the
Cloudflare Access gate working, not an error.

The tunnel (`frappe-cloudflared`, separate compose project in
`../frappe_cloudflared_tunnle/`) points at `192.168.1.192:8080`. If it logs
`connection refused`, the `frontend` container is down or not publishing 8080.

## Incident history

**2026-07-24 — full outage, ~40 min.** Host rebooted for a kernel upgrade (6.8.0-134
→ 6.8.0-136). Every container got a clean SIGTERM and exited 0. `db`, `redis-cache`
and `redis-queue` were on `restart: on-failure`, and exit 0 is not a failure, so
Docker never restarted them. Someone then ran a bare `docker compose up -d`, which
picked up `compose.yaml` and **replaced** the real containers with ones pointing at
an empty named volume, the stock image, and no published port. Workers crash-looped
on `localhost:6379`; the tunnel got connection-refused.

No data was lost — everything was on bind mounts.

Fixes applied the same day: `COMPOSE_FILE` pin in `.env`, `restart: unless-stopped`
on all 9 long-running services, and this runbook.

## Known issues

- MariaDB flagged `tabError Log` (2026-07-09) and `__global_search` (2026-07-10) as
  *marked as crashed and should be repaired*. Both are non-critical and rebuildable.
  Repair with `REPAIR TABLE` during a quiet window.
- `pwd-bind-mounts.yml` still carries an obsolete `version: "3"` key; Compose warns
  about it and ignores it. Harmless.
- `frontend` publishes on `0.0.0.0:8080`, so it is reachable from the whole LAN, not
  just the tunnel. Binding to `127.0.0.1:8080` would be tighter — see
  `../docs/superpowers/specs/2026-05-15-erpnext-new-server-design.md`, which
  specifies that shape for the Novabridge instance.

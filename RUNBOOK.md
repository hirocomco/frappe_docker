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

## Upgrading an app (rebuilding the image)

App code is **baked into the image** — nothing under `apps/` is bind-mounted, and
`data/apps/` is not used by the running stack. To change an app version you rebuild
the image. `apps.json` pins every app to a tag; never point it at a moving branch
like `main` (a rebuild would silently jump to the next major version).

```bash
cd /home/odeezl/opps/books/frappe_docker

# 1. Back up the database (lands in data/sites/frontend/private/backups)
docker compose exec -T backend bench --site frontend backup

# 2. Edit apps.json, then build under a NEW tag so the old image stays for rollback.
#    Pin Frappe/Python/Node explicitly — the Containerfile defaults move with upstream.
docker build \
  --build-arg FRAPPE_PATH=https://github.com/frappe/frappe \
  --build-arg FRAPPE_BRANCH=v15.98.1 \
  --build-arg PYTHON_VERSION=3.11.6 \
  --build-arg NODE_VERSION=20.19.2 \
  --build-arg APPS_JSON_BASE64=$(base64 -w 0 apps.json) \
  --tag custom-erpnext-fac:<new-tag> \
  --file images/custom/Containerfile .

# 3. Point all 8 `image:` lines in pwd-bind-mounts.yml at the new tag, then:
docker compose up -d -V       # -V is required: it renews the anonymous sites/assets
                              # volumes, otherwise containers keep the OLD image's assets
docker compose exec -T backend bench --site frontend migrate
docker compose restart backend queue-short queue-long scheduler websocket
docker compose restart frontend
```

Then run the health checks below. Rollback: restore the old tag in
`pwd-bind-mounts.yml`, `docker compose up -d -V`, and restore the DB backup if the
migration changed anything the old version cannot read.

**2026-12-12 — dob_crm v0.1.0 added (DigitalOnlyBanks requests, workspace "Digital Only Banks")**
- **Image:** `custom-erpnext-fac:v15.91.3-fac2.5.1-ho1.0.1-dob0.1.1` (current, same day, backup `20261212_135824`; deployed with `sync_for` + `dob_crm.setup.ensure_seeds` + `clear-cache` since migrate is broken). Previous: `...-dob0.1.0`. Rollback image: `custom-erpnext-fac:v15.91.3-fac2.5.1-ho1.0.1`. Backup before: `20261212_132505`.
- **Build:** same token-free private-repo method as hirocom_outreach. The git daemon exports both `hirocom_outreach` and `dob_crm`, and the throw-away apps.json points both at `git://172.17.0.1/<repo>`.
- **First install:** `bench --site frontend install-app dob_crm` took about 15 s. It creates 10 DocTypes plus seeds (stages, features, regions, email templates, notification, Module Profile "DOB Only"). Later releases: while `migrate` is broken, run `bench --site frontend execute frappe.model.sync.sync_for --args "['dob_crm']"` then `... execute dob_crm.setup.ensure_seeds`.

**2026-11-10 — hirocom_outreach v1.0.0 → v1.0.1 added (Leads Workspace at `/leads`)**
- **Images:**
  - `custom-erpnext-fac:v15.91.3-fac2.5.1-ho1.0.0`, then `custom-erpnext-fac:v15.91.3-fac2.5.1-ho1.0.1` (current).
  - Rollback image: `custom-erpnext-fac:v15.91.3-fac2.5.1`.
  - Backups: `20261110_020126` (before v1.0.0) and `20261110_023312` (before v1.0.1).
- **Private-repo build without a token.** `hirocomco/hirocom_outreach` is private. To build without putting a token into image history, the build reads a throw-away copy of apps.json in which the app URL points at a temporary read-only git daemon on the docker bridge:
  ```bash
  git daemon --detach --pid-file=/tmp/gitd.pid --reuseaddr --listen=172.17.0.1 \
    --base-path=/home/odeezl/opps/books --export-all /home/odeezl/opps/books/hirocom_outreach
  # build with APPS_JSON_BASE64 of a copy of apps.json whose hirocom_outreach url is
  #   git://172.17.0.1/hirocom_outreach   (same tag), plus `docker build --network=host`
  kill $(cat /tmp/gitd.pid)
  ```
  The committed `apps.json` keeps the GitHub URL and tag.
- **First install of a new app.** After `up -d -V`, `data/sites/apps.txt` is regenerated by `configurator`. Check it lists the app, then run `bench --site frontend install-app hirocom_outreach`. This is a one-off; it took 26 s and added 5 Lead columns and 8 indexes.
- **KNOWN ISSUE (pre-existing, also in the previous image): `bench migrate` exits 1.**
  - **Error:** it fails at `Dropbox Settings` with `No module named 'pkg_resources'`. The image's setuptools (84.x) no longer ships `pkg_resources`, and the `dropbox` SDK imports it.
  - **Effect:** migrate aborts before patches, fixtures and `after_migrate`.
  - **Until fixed, for hirocom_outreach releases, run:** `bench --site frontend execute frappe.model.sync.sync_for --args "['hirocom_outreach']"`, then `... execute hirocom_outreach.setup.apply_settings_defaults` and `... execute hirocom_outreach.setup.ensure_lead_indexes`.
  - **Proper fix (not yet done):** pin `setuptools<81` in the image's bench env.
- **MariaDB buffer pool.** `innodb_buffer_pool_size` was raised from 128 MB to 1 GB (`--innodb-buffer-pool-size=1G` in `pwd-bind-mounts.yml`). `tabLead` is about 210 MB of data plus indexes and did not fit, so pool filter queries were reading from disk.

**2026-10-01 — frappe_assistant_core 2.3.0 → 2.5.1** (image
`custom-erpnext-fac:v15.91.3-fac2.5.1`; Frappe and ERPNext unchanged). Reason: MCP
`update_document` crashed on any child table. Downtime about 1–2 minutes. Behaviour
change to remember: MCP `list_documents` now returns only submitted records on
submittable DocTypes unless `docstatus` is passed. The previous image
`custom-erpnext-fac:v15.91.3` is kept for rollback.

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

---
title: "Deployment"
sidebar:
  order: 4
---

Getting one instance running in production. JamHooks runs as a **single-tenant,
self-hosted unit**: one instance and one store, on a Linux host with Docker. Once it
runs, [OPERATIONS.md](/reference/operations/) covers keeping it running (reverse proxy examples,
backup and restore, upgrades and rollback, monitoring, secret rotation) and
[PRIVACY.md](/reference/privacy/) says what it stores and logs about callers. To try it out first,
the [quick start](/getting-started/quick-start/) runs the same installer on one machine.

## Deploying for real

**1. Install it.** The host needs:

- Linux on amd64 (x86-64) or arm64, with Docker Engine and the Docker Compose plugin,
  2.24 or newer;
- root: the installer writes to `/opt/jamhooks` and `/usr/local/bin`;
- outbound HTTPS to `jamhooks.app` (the installer, and every update),
  `license.jamhooks.app` (the registry login, and the license check-ins), the JamHooks
  registry (an `*.dkr.ecr.eu-west-1.amazonaws.com` address, and Amazon S3 in eu-west-1,
  which holds its image layers) and Docker Hub (the monitoring stack's images).

In the [JamHooks Portal](https://jamhooks.app), an owner or admin creates the company's
**download token** on the **Downloads** page. It is shown once; **Replace token** makes a
new one and stops the old one at once. It works while your company holds a license that
is not revoked, an expired one included. Then, on the host:

```bash
curl -fsSL https://jamhooks.app/install.sh | sudo bash
```

The installer checks Docker and Compose, asks for the download token, trades it for a
short login to the JamHooks registry and pulls the release's image. It asks for the
address Jambonz will reach JamHooks at and the Jambonz webhook secret (press Enter to set
either later), writes `.env` with generated passwords, starts JamHooks, waits until
`/health` answers and installs the `jamhooks` command. Options go after `bash -s --`
(`curl -fsSL https://jamhooks.app/install.sh | sudo bash -s -- --no-monitoring`):

| Option | What |
|---|---|
| `--dir DIR` | Install into `DIR` instead of `/opt/jamhooks` |
| `--base-url URL` | The address Jambonz reaches JamHooks at (`BASE_WEBHOOK_URL`), without asking |
| `--no-monitoring` | Leave the monitoring stack off (step 8) |
| `--yes` | Ask nothing: the token comes from `JAMHOOKS_DOWNLOAD_TOKEN`, the webhook secret from `JAMHOOKS_WEBHOOK_SECRET` |
| `--version` | Say which release this installer installs, and stop |

Unattended, as root, with the token in a file only root can read:

```bash
curl -fsSL https://jamhooks.app/install.sh -o install.sh
JAMHOOKS_DOWNLOAD_TOKEN=$(cat /root/jamhooks-token) bash install.sh --yes \
  --base-url https://ivr.example.com
```

What ends up in `/opt/jamhooks`:

| Path | What |
|---|---|
| `docker-compose.yml`, `monitoring/`, `scripts/`, `.env.example` | The release's own files. Every update replaces them, so don't edit them |
| `docker-compose.override.yml` | Names the release's image, by digest. Written by the installer; don't edit it |
| `.env` | Your settings (mode `0600`). Written once; an update never touches it |
| `backups/` | Store backups: `jamhooks backup`, and one before every update |
| `.jamhooks/` | The installer's own: the download token (mode `0600`) and the release before, for `jamhooks rollback` |

`/usr/local/bin/jamhooks` manages it (`status`, `update`, `rollback`, `backup`;
[upgrade and rollback](/reference/operations/#upgrade-and-rollback)). Running the installer again
upgrades to the latest release, as `jamhooks update` does.

**2. The secrets.** Nothing ships with a default: an empty value means that protection
is off. The installer generated the passwords an install needs; the rest you copy or
create:

| Secret | Who makes it | Needed |
|--------|--------------|--------|
| `AUTH_ADMIN_PASSWORD` | **The installer**, in `.env` (user `admin`) | Yes. Without it the editor and the API are open to anyone who can reach the port |
| `WEBHOOK_SECRET` | **Jambonz**: copy it from the portal (account page) or `GET /Accounts/{Sid}/WebhookSecret`. Don't invent one | Yes, unless you use webhook basic auth instead |
| `WEBHOOK_BASIC_AUTH_PASSWORD` | **You**: generate it, then enter the same value on both of the application's webhooks in Jambonz | Optional: instead of, or as well as, `WEBHOOK_SECRET` |
| `AUTH_READONLY_PASSWORD` | **You**: generate it | Only if you want the view-only account |
| `GRAFANA_ADMIN_PASSWORD` | **The installer**, in `.env` | Yes, with the monitoring stack on (step 8). Grafana won't start without it |
| Session signing key | The app: written to `.sesskey` (mode `0600`) on the store volume at first start | Nothing to do. Deleting it signs everyone out. Anyone holding it can forge a sign-in, so treat store backups as secrets |
| License key | **The [JamHooks Portal](https://jamhooks.app)**: enter it on the editor's License page (step 5), not in `.env` | Yes. Until then the editor stays on the License page (calls are still answered) |
| Download token | **The JamHooks Portal** (Downloads page). The installer keeps it in `.jamhooks/download-token`, never in `.env` | To install and update; the running app never uses it |

Generate a password you add yourself, long and random:

```bash
openssl rand -base64 32
# or
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

Both generators print no `$`, which Docker Compose would try to expand. A password you
pick yourself that contains `$` must be single-quoted in `.env`. Anything under 16
characters gets a warning in the log at startup.

To **change** a password later, change it in `.env` and run `docker compose up -d` in
`/opt/jamhooks`: every session signed in with the old one ends on its next request.
(Rotating the webhook secret takes a little more care; see
[OPERATIONS.md](/reference/operations/#rotation).)

**3. Check `.env`.** The installer wrote it from `.env.example` and set
`AUTH_ADMIN_USER=admin`, the generated passwords, `FORWARDED_ALLOW_IPS=172.16.0.0/12`
(step 4 says why), and `BASE_WEBHOOK_URL` and `WEBHOOK_SECRET` if you gave them. Keep it
private: it is readable by root only. Compose passes the whole file to the container
(`env_file`), so every setting in `.env.example` works there, except `STORE_DIR`,
`DEBUG`, `UVICORN_WORKERS`, `APP_HOST` and `APP_PORT`, which the compose file pins.
Fill in what is still missing:

```ini
BASE_WEBHOOK_URL=https://ivr.example.com
WEBHOOK_SECRET=<copied from the Jambonz portal>
```

and apply it:

```bash
cd /opt/jamhooks && sudo docker compose up -d
```

`up -d` recreates the container with the new values (`docker compose restart` keeps the
old ones). The monitoring stack is on (`COMPOSE_PROFILES=monitoring`, `LOG_FORMAT=json`,
`LOG_RETENTION=30d`) unless you installed with `--no-monitoring`; see step 8. Every
setting is described in [CONFIGURATION.md](/reference/configuration/).

**4. Put TLS in front.** The app speaks plain HTTP on `127.0.0.1:5001` (set
`APP_PUBLISH=5001` to publish it on every interface instead). Terminate HTTPS at a
reverse proxy on the same host ([OPERATIONS.md](/reference/operations/#reverse-proxy) has Caddy
and nginx examples) that passes `Host` through, sets `X-Forwarded-For` /
`X-Forwarded-Proto`, upgrades websockets for `/ws/` (the editor's Debug pane), allows
bodies up to `MAX_REQUEST_BYTES` and waits longer than `MAX_HOOK_SECONDS` for an answer.

`FORWARDED_ALLOW_IPS` is how the app sees the real client IP (the request rate limit and
the failed sign-in limit both count per IP; without it, everyone shares the proxy's
count) and that the original request was `https`. Its default, `127.0.0.1`, never
matches in Docker: a proxy on the host reaches the container from the compose network's
gateway, a `172.x.0.1` address. The installer therefore trusts Docker's private range,
`172.16.0.0/12` (add `192.168.0.0/16` if Docker has run out of 172.x networks): with the
port published on loopback, nothing outside this host connects from it. To narrow it to
the gateway, [which address to trust](/reference/operations/#which-address-to-trust) shows how to
read it; put it in `.env` and run `docker compose up -d` again.

**Not `*`**: it makes uvicorn believe the *left-most* `X-Forwarded-For` entry, and behind
a proxy that appends to the header (nginx's usual `$proxy_add_x_forwarded_for`) that
entry is whatever the client sent: every request picks its own address, past the rate
limit and the sign-in lockout, and into the log. Have the proxy *overwrite* the header
with the address it saw, as both examples in
[OPERATIONS.md](/reference/operations/#which-address-to-trust) do. With an `https://`
`BASE_WEBHOOK_URL` the sign-in cookie is marked `Secure` automatically; set
`SESSION_COOKIE_SECURE` to override that either way.

**5. Check it, and enter the license key:**

```bash
sudo jamhooks status
cd /opt/jamhooks && sudo docker compose logs app | grep -E "SECURITY|CONFIG|Editor login|Webhook basic auth"
```

You want `health: ok`, an `Editor login enabled` line and **no** `SECURITY:` or `CONFIG:`
line. After any later change to `.env`, run `docker compose up -d` again. The container
runs with a read-only root filesystem: the store volume is the only place it writes.

Then sign in and enter the license key on the **License** page, where the editor opens
until you do ([License](/reference/license/)). The install checks the key with the
portal then, at every start and about once a day, so the host needs **outbound HTTPS to
`license.jamhooks.app`**.

**6. Point Jambonz at it.** An application has two webhooks; set both (method POST):
the **calling webhook** `https://ivr.example.com/webhooks/<flow name>`, and the **call
status webhook** `…/webhooks/<flow name>/callstatus`; without the second, the flow's
Call Status and Disconnect handlers never run. The flow's detail page lists both. With
`WEBHOOK_SECRET` set there is nothing else to enter; if you use webhook basic auth
instead, enter the same username and password on both.

**7. Back up the store volume.** Flows, version history, the session key and the
license all live in the `storedata` volume (`/app/data` in the container). There is no
database to dump: `jamhooks backup` stops the app, copies the volume into
`/opt/jamhooks/backups/` and starts it again, and `scripts/restore.sh` puts an archive
back; [OPERATIONS.md](/reference/operations/#backup-and-restore) has the details and a cron line.
A backup contains the session-signing key, so keep it as private as `.env`.

**8. Monitoring and alerts.** Unless you installed with `--no-monitoring`, the
installer also started the monitoring stack: Loki keeps the app's logs for
`LOG_RETENTION` (**30 days** by default) and then deletes them, Alloy collects them and
probes `/health`, and Grafana (on `127.0.0.1:3000`, through an SSH tunnel or the proxy)
has a dashboard and alert rules for an unreachable app, shed or failing webhooks, slow
webhooks, an unwritable store, password guessing, an unsafe configuration and any other
error. Two things to do once it runs:

```bash
cd /opt/jamhooks
GRAFANA_PASSWORD='<GRAFANA_ADMIN_PASSWORD from .env>' python3 scripts/check_monitoring.py --wait 180
```

checks it is collecting and alerting; then, in Grafana, **Alerting → Contact points**
decides where alerts go (email, Teams, Slack, a webhook); until then they reach no one.
Add an outside uptime check on `https://<your host>/health` for the host itself going
down. Don't restart the app on a `503` from `/health`: calls keep being answered, a
restart drops every one in progress and fixes none of the causes
([health and logs](/reference/operations/#health-and-logs)).
[Monitoring](/reference/operations/#monitoring) has the details, what each alert means and how to
run without the stack.

Once running, a sign-in ends after `SESSION_IDLE_TIMEOUT` seconds without a request
(default one hour), and an address that fails `LOGIN_MAX_ATTEMPTS` sign-ins within
`LOGIN_LOCKOUT_SECONDS` is locked out for that long. If failures from many addresses add
up to `LOGIN_GLOBAL_MAX_ATTEMPTS`, sign-in pauses for browsers that have never signed in
here, and the log says so at `ERROR` (worth an alert). What else the app defends against
is in [HARDENING.md](/reference/hardening/).

## Without Compose

The installer needs Compose, but the image runs with plain `docker run` too. Pull it
yourself with the download token: trade the token for a registry login (the token goes
to curl on stdin, not on its command line)

```bash
printf 'header = "Authorization: Bearer %s"\n' "$(cat /root/jamhooks-token)" |
  curl -fsS -K - -X POST https://license.jamhooks.app/api/v1/registry-login
```

which answers with `registry`, `repository`, `username` and `password`. Log in with them
(`docker login --username AWS --password-stdin <registry>`, and paste the password),
pull a release (`docker pull <repository>:<version>`, the versions are in the
[changelog](/reference/changelog/)) and run it with the same `.env`:

```bash
docker run -d --name ivr --restart unless-stopped --stop-timeout 45 \
  --read-only --tmpfs /tmp:size=64m \
  --log-opt max-size=10m --log-opt max-file=5 \
  -p 127.0.0.1:5001:5001 --env-file .env -v ivr-store:/app/data <repository>:<version>
```

`--env-file` takes each line literally: no quotes, no `${…}`, and no comment after a
value. `--stop-timeout 45` gives uvicorn time to drain: on `SIGTERM` it waits up to
`GRACEFUL_SHUTDOWN_SECONDS` (40) for running requests (well past `MAX_HOOK_SECONDS`, the
longest a webhook can run, so a webhook in flight still answers), and Docker's own
default of 10 s would kill it first. Leave `STORE_DIR`, `DEBUG`, `UVICORN_WORKERS`,
`APP_HOST` and `APP_PORT` at the image's defaults (the values the compose file pins) or
match the `-p` and `-v` flags to what you set. The login lasts at most 12 hours: ask
for a new one for each pull.

The `--log-opt`s bound the log the way the compose file does; without them Docker's
default driver keeps everything, forever, unless the daemon sets a limit. The backup
scripts drive the compose file; with plain `docker run`, do what
`scripts/backup.sh` does: stop the container, read the volume as
root (its files are owner-only), start it again whether or not the copy worked.

Instead of the login accounts, editor auth can be delegated to a gateway with
`TRUSTED_USER_HEADER` (see [HARDENING.md](/reference/hardening/)). Set `LOG_FORMAT=json` if you
aggregate logs. `DEBUG` is already `false` in the image.

## One instance per store

Keep `UVICORN_WORKERS=1` and run **one** instance of the app per store (the default). A
second process pointed at the same store fails to start (it can't take the advisory lock
on `<store>/.lock`) rather than corrupting the uniqueness and version invariants. There
is no read-only or webhook-only instance mode, and a *copy* of the store is not a
replica: an instance on a copy has its own writable editor, and the two diverge from the
first save. Under an orchestrator that means `replicas: 1` with a stop-before-start
rollout (Kubernetes `strategy: Recreate`), on a local or block volume; `flock` on NFS,
CIFS and some FUSE mounts may not be enforced across machines. High availability is a
job for the future hosting platform; see
[OPERATIONS.md](/reference/operations/#one-instance-per-store).

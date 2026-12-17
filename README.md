# Church Monitoring

Lightweight monitoring dashboard for church AV infrastructure. A central server pulls status from agents running on each monitored host. Communication is secured with mutual TLS and token-based enrollment.

## Architecture

```mermaid
graph LR
    Server["Monitoring Server\n(dashboard :8080)"]
    A1["Agent\nhost-a :8033"]
    A2["Agent\nhost-b :8033"]

    Server -- "mTLS" --> A1
    Server -- "mTLS" --> A2
```

- **Pull model** — the server fetches status from agents on demand
- **Agents** collect metrics via cron every 5 minutes and cache locally
- **CEC** (TV power/input) checks are triggered from the dashboard, not polled
- **Mutual TLS** — both server and agents present certificates signed by the same CA. The
  server checks each agent's certificate against its client `name` in `server-config.json`
  (that name must match the agent's certificate, which enrollment ensures; `host` may be any
  address or alias), and agents accept only the server's certificate
  (`CN=church-monitoring-server`)
- **Token enrollment** — single-use tokens, valid for 24 hours, authorize new agents to join

## Prerequisites

- Debian/Ubuntu (tested on Raspberry Pi OS)
- Root access on both server and client machines
- Network connectivity between server and clients

## Server Installation

Run on the machine that will host the monitoring dashboard:

```bash
sudo ./server/install.sh
```

The installer will:

1. Install packages (`apache2`, `openssl`, `jq`)
2. Create a Certificate Authority for mutual TLS
3. Generate a server client certificate
4. Set up the dashboard on port 8080 (configurable with `--port`)
5. Bootstrap the initial admin login account (role-based: user/contributor/admin)
6. Create the enrollment endpoint for client onboarding
7. Generate the first enrollment token

Options:

```
--port NUM      Dashboard port (default: 8080)
--renew-cert    Regenerate the server client certificate only
```

After installation, note the enrollment token printed at the end — you'll need it for each client.

## Client Installation

Run on each machine to be monitored:

```bash
sudo ./client/install.sh
```

You'll be prompted for:

- **Server address** — hostname or IP with port (e.g. `server-ip:8080`)
- **Enrollment token** — the single-use token from the server
- **Client hostname** — defaults to `$(hostname)`
- **Services to monitor** — auto-detected, you confirm each one

The installer will:

1. Install packages (`apache2`, `openssl`, `jq`, `curl`)
2. Generate a TLS certificate and enroll with the server
3. Detect available services and prompt which to monitor
4. Configure Apache on port 8033 with mutual TLS
5. Install status collection scripts and set up a 5-minute cron job

To re-enroll or renew the certificate:

```bash
sudo ./client/install.sh --renew
```

### Monitored Services

The client auto-detects and offers to monitor:

| Service | Type | Description |
|---------|------|-------------|
| apache2 | systemd | Web server |
| church-calendar | systemd | Calendar display server |
| videokiosk2 | systemd | Video kiosk v2 |
| vlc | process | VLC media player |
| midori | process | Midori web browser |
| CEC | on-demand | TV power/input via HDMI-CEC |

### Dashboard Status Layout

- Service and process rows show version badges beside the monitored name.
    Debian package versions are used for Apache, VLC, and supported browsers;
    application manifests are used for Church Monitoring and videokiosk2; a
    systemd service's deployed git revision is used as a fallback. Apache rows
    include all installed Church Monitoring roles because the dashboard/client
    endpoints run through Apache.
- Healthy certificate, Tailscale, package-maintenance, firmware, and backup
    checks are collapsed under **Maintenance details**. Warning and error checks
    remain visible without expanding anything.
- A Bluetooth HID-controlled display reports its live channel as `connected`,
    `waiting`, `inactive`, or `error`. Any state other than `connected` marks the
    host card as warning.

### HDMI Signal Monitoring

On an X11 kiosk, configure the connector used for HDMI signal control in the
client configuration. The dashboard then reports `active` when that output has
an active X11 mode, `off` when the connected output has been disabled, and
`disconnected` when no display is present:

```json
"display_control": {
    "strategy": "hdmi_signal",
    "output": "HDMI1",
    "mode": "1920x1080",
    "rate": 60
}
```

Use the connector name reported by `xrandr --query`; names differ by driver,
for example `HDMI1` and `HDMI-1`. This signal state is independent of CEC and
does not infer whether the television panel itself is powered on.

### Fire TV Bluetooth Control

When `videokiosk2` has installed and paired its Fire TV Bluetooth HID service,
Monitoring can expose **Power on** and **Standby** actions with:

```json
"display_control": {
    "strategy": "bluetooth_hid",
    "output": "HDMI1",
    "mode": "1920x1080",
    "rate": 60
}
```

The client helper resolves the `videokiosk2.service` user and runs that user's
managed `tvOn.sh` or `tvStandby.sh` hook without granting the dashboard an
arbitrary command path. Those hooks synchronize Fire TV wake/standby with X11
HDMI on/off. If Bluetooth is disconnected, the On action still restores HDMI
and reports a partial result rather than leaving the output off. Bluetooth HID
does not report authoritative TV panel power state, so the dashboard displays
the separately measured X11 output state.

### Standby Countdown

When `videokiosk2` shows its failover browser it counts down to `tvStandby.sh`
(60 minutes by default) and publishes the state in `/run/videokiosk2/standby.json`.
The collector reports it as `standby_timer` in `status.json`, and the dashboard
shows an approximate "Standby in ~N min (about HH:MM)" row on that host's card.
Contributors can add or remove 30 minutes with the card's buttons, or reset to
the base captured when that countdown started. The adjustment applies only to the current countdown,
cannot leave less than 5 minutes remaining, and cannot push the total past
12 hours. The dashboard action runs `church-monitoring-standby-timer` through
`standby-timer.cgi` and a sudoers rule limited to `plus`, `minus`, `reset`, and
`settings` (validated minutes and apply flag arrive on stdin; no arbitrary arguments).

With a compatible videokiosk2 wrapper, contributors can save **Auto TV-off**
under the host's **TV + HDMI** (display) action dropdown as 5–720 whole minutes
for future countdowns, even while idle or after standby has fired. The main
card shows only the active countdown and its adjustment buttons. Read-only
users can see the saved default in the dropdown. There is no disable option.
**Apply to current countdown** is optional and appears only while counting:
it sets the **total duration since failover began**, not minutes remaining.
It requires a fresh countdown with at least five minutes remaining after the
change; rejected requests do not save a new default. Save alone leaves the
current base, deadline, and adjustment untouched.

The fixed, root-managed numeric file `/etc/videokiosk2/standby-after-minutes`
overrides the startup `STANDBY_AFTER_MINUTES` value only for new countdowns.
The wrapper advertises `settings_version: 1` and `default_minutes` in its
idle/counting/fired/disabled state; older wrappers explicitly lack this capability.
Current applications use `standby-adjust` and the shared `standby.lock`, so the
next wrapper tick preserves them without restarting playback. Legacy
`STANDBY_AFTER_MINUTES=0` remains disabled unless a positive default is saved.
Include the numeric override in the kiosk app's backup `config_paths` (as in
`client/config.example.json`); older manifests need that path added.
Updating deployed kiosks and Monitoring requires separate deployment approval;
source changes alone do not activate this feature on existing hosts.

### Calendar Image Scheduling

Uploading, restoring from the archive, and activating an evergreen image all use
the same chooser, which has no default: pick **Persistent** (always shown) or
**Scheduled** (optional start date, required last day shown, optional
auto-archive). An image is shown through its last day and hidden the next day;
with auto-archive on, church-calendar moves it to `images/archive/` after that
day. Restored and activated images always start with the dates chosen in the
dialog, never their old ones. Tiles show `starts …` / `ends …` / `auto-archive`
badges, and the expired count in `status.json` comes from the schedule.

The schedule lives in church-calendar (`image_schedule.py`, `images/image-schedule.json`)
and needs church-calendar v1.1.0-rc.3 or newer; the helpers take a shared lock
with the calendar so a file move and its schedule entry change together. On an
older calendar, an upload is still written with its end date in the filename but
reports that the schedule was not applied, and restore/activate are refused and
leave the image where it was.

The helpers, the image list and the collector find church-calendar's code through the
optional `calendar_app_path` setting in `client-config.json`, then the calendar service's
`WorkingDirectory`, then the parent of `calendar_images_path`. Set `calendar_app_path` only
when the images folder is on a share away from the calendar's code. Previews for images on a
share need church-calendar v1.1.0-rc.10 or newer, which keeps them in its own `images/` folder.

`tests/test-image-schedule-helpers.sh`, `tests/test-external-images-folder.sh` (both need a
church-calendar checkout), `tests/test-upload-cgi-validation.sh` and `tests/test-escape-attr.js`
cover the helpers, upload validation and the dashboard's escaping of file names.

### Opt-in monitor groups

Existing unmarked monitors remain flat, including the legacy VLC/browser
expected-down behavior. To opt in, add an explicit one-level group to the
client's `monitors` array (see `client/config.example.json`):

```json
{"name":"background-workers","label":"Background workers","type":"group",
 "children":[
   {"name":"cron","label":"Scheduler","type":"systemd"},
   {"name":"rsyslogd","label":"Logging process","type":"process"}
 ]}
```

Names are stable identifiers, unique across all monitors and children, using
letters, digits, dot, underscore or dash (starting with a letter or digit).
Labels are optional nonempty display strings and default to names. Children
support only `systemd` (name is the unit) and `process` (name is the process,
or optional `match` is an extended regex against `ps -ef`, as for flat monitors).
Group keys are `name`, `label`, `type`, `children`; child keys are `name`,
`label`, `type`, `match`. Empty groups, nesting, duplicate/invalid names,
unsupported types/providers, invalid process regexes and other keys are
rejected without running their checks. No arbitrary commands are supported.
The separately opted-in `yt-streamer` display adapter below is the only supported provider.

The collector emits a `services` entry with `type:"group"`, `name`, `label`,
`status`, `severity`, `reason`, and `children`. Each child carries its name,
type, optional label, status, severity and reason; process match expressions
are not emitted. Severities, worst first, are `error`, `warning`, `unknown`,
`ok`. Down/failed children are errors; transitional systemd states are
warnings; unrecognized systemd states are unknown.
The summary uses the worst child's reason, breaking ties by configuration
order; invalid groups emit an error and an empty children array.

The dashboard defaults groups to collapsed, remembers expansion per host/name
across refreshes in the current page, and uses worst health even when collapsed.
The status digest also reads grouped severities. Groups do not inherit the
flat VLC/browser expected-down exception, add automatic alerts, or authorize
child service restarts; restart authorization remains top-level systemd only.

Roll out the server dashboard and digest **first**, then collectors, then opt
in through client configuration. Older clients remain supported; older servers
do not understand this grouped contract. Generic groups need no new installed
files or permissions.

### Optional streaming diagnostics

The `yt-streamer` adapter implements the yt-azure-streamer v1 diagnostics
contract, but this implementation does **not** deploy that backend. Update the
Monitoring **server first**, deploy the backend separately with explicit
authorization, then update the Monitoring agent and opt in on that host.
Older/missing backends (including HTTP 404) show four unknown rows, not green.
The backend source contract and its `tools/test-streamer-state.js` /
`tools/test-streamer-diagnostics.py` fixtures describe source behavior;
Monitoring's offline tests do not prove that endpoint is deployed.

Add this entry to the agent's `monitors` array; do not supply `children`:

```json
{"name":"streaming","label":"Streaming","type":"group","provider":"yt-streamer",
 "ui_url":"https://streaming.example.org/"}
```

Set `"streaming_diagnostics":{"enabled":true}` at the configuration's top level.
The example configuration defaults it to false and does not include a provider
monitor. The optional `ui_url` is an operator-approved, static authenticated UI
page, not an API/control URL. Only HTTP(S) links without credentials, query,
fragment, whitespace or unsafe characters are accepted. Omit it if unavailable.
No link or action is discovered from backend configuration. The dashboard never
executes `next_action`; known policy projections are text, unknown enums say
“See streamer diagnostics”. The provider remains excluded from the status
digest's alert selection. If supported by the streamer, **Recording failover**
shows primary, backup, or unavailable storage. On an expected broadcast, the
normal five-minute host collector uses the existing ntfy configuration to notify
once on entry to backup playback (including Azure bandwidth use) or when no
source is usable. Unchanged, stale or intentionally stopped states do not send
a new notification. The 30-second snapshot collector and status requests
remain read-only and never send notifications.

The client installer (fresh and update paths) installs Python 3, the
`church-monitoring-streaming` helper and its service/timer. It enables the
30-second timer only for an explicitly enabled provider; otherwise disables it.
After a later authorized configuration opt-in, enable
`church-monitoring-streaming.timer` separately or apply the normal agent update.
No encoder, scheduler or backend restart is needed by the adapter.
The unprivileged `www-data` oneshot has its own nonblocking flock and atomically
replaces a sanitized snapshot. It only performs a GET to the fixed loopback
`http://127.0.0.1:8080/api/streamer/diagnostics`, with no proxy or redirects,
1-second connect / 3-second total timeout and 128-KiB response limit. No
filesystem media probes, full collectors, slow-metric scans or browser fetches
run at this cadence. CGI uses the existing mTLS transport. Existing client
AppArmor rules already allow the helper/interpreter and cache/config reads;
no additional executable paths or privileges are required.

`status.cgi` cheaply merges only configured provider entries and the
`blob_access` slow metric, leaving host CPU/memory/temperature/root disk,
other services, fields and maintenance caches unchanged. Disabled collection
or a missing/invalid snapshot retains Playback, Encoder, Media storage and
Scheduling as unknown. Source service severity/reason folds into Scheduling;
unit states/restarts are not reconstructed as health or restart authorizations.
Scheduling and control-service observations retain separate timestamps and
advancing ages in the status payload. The dashboard shows only Streaming's
top-level health/reason and a link to the streaming service, not child rows,
raw telemetry, or scheduling projections. Detailed diagnostics belong on the
streaming service itself. `source` selects `weekly` or `youtube`;
`provider` is YouTube discovery's `api` or `yt-dlp`, not a scheduling mode.
Weekly mode requires its weekly timestamp, not a YouTube decision. YouTube
requires its decision and discovery cache freshness, not a weekly timestamp;
the optional discovery scan checked time is not the cache observation time.
Top diagnostics severity (which includes resources and auth) is not Streaming
severity. Storage errors remain errors even during intentional playback pauses.
Saved enabled count zero is not an empty directory-scan fallback.

Source timestamps are retained and freshness recalculated on each status read;
fetch time never renews observations. A snapshot older than 90 seconds is
unknown. Invalid or future observations are rejected, allowing only **2 seconds**
of explicit clock skew. Storage/services/auth expire after 120 seconds,
decisions/weekly observations after 90, calendar after 180 and discovery after
600; equality at the boundary is fresh. Source stale flags are honored.
Old encoder progress is permitted for a confirmed stall, not mistaken for an
invalid snapshot timestamp. Stale errors become historical unknown. Display
priority remains error > warning > unknown > ok, with uncertainty counts when
a warning/error masks unknown rows.

Expanded rows expose only allowlisted operational fields and ages; no PIDs,
tokens, credentials, runtime configuration, unknown fields or API links are
exported. Blob access is separate from Cert: SAS warns at <=30 days and errors
at <=7 days/expired; managed modes (`msi`, `azcli`, `workloadidentity`) and
account-key modes (`key`, `accountkey`) do not need SAS expiry.
Missing/malformed/stale auth is visible unknown; only a current, fresh,
healthy `not_applicable` observation omits the metric. Invalid/stale/disabled
snapshots omit next-action projections rather than displaying historical policy
as current. Reported source ages also advance by snapshot age; an older reported
age cannot be forgiven by a newer timestamp.

Offline validation (no deployed endpoint or services required):

```bash
PYTHONDONTWRITEBYTECODE=1 python3 tests/test-streaming-adapter.py
bash tests/test-streaming-adapter.sh
node tests/test-streaming-renderer.js
```

Optional actual-builder verification against an authorized read-only source
checkout (evaluates only the pure diagnostics builder; no backend starts):

```bash
node tests/streaming-source-fixtures.js /path/to/yt-azure-streamer |
  PYTHONDONTWRITEBYTECODE=1 python3 tests/test-streaming-adapter.py --source-fixtures
```

### Error Alerts (ntfy)

`collect.sh` (installed as `church-monitoring-collect`, run every 5 minutes
by cron) sends a push alert via [ntfy](https://ntfy.sh) whenever: it fails to
run (uncaught error), a monitored service/process is down, or the encoder
identity check fails. Repeated identical alerts are suppressed for 30
minutes. Enable it by writing your topic:

```bash
echo YOUR_TOPIC | sudo tee /etc/church-monitoring/ntfy-topic
```

Never commit this file or its value; anyone who knows an ntfy.sh topic can
read and send to it.

These automatic alerts only fire while a church service is active, per the
Church Calendar's restart-schedule API (`SERVICE_WINDOW_URL`, default
`http://liturgystream2:8000/api/service-restart-schedule`); if that check is
unreachable the gate fails open rather than silently dropping a real alert.
Pass `-A` to `ntfy-notify.sh` for an alert that should always send regardless
of the gate (used by the two on-demand/scheduled scripts below).

### Status digest and device checks (server)

Two optional, read-only server-side scripts build on the same
`server-config.json` used by `fetch-status.cgi`/`device-status.cgi`:

- `server/church-status-report.sh [--notify]` — prints a one-shot summary of
  every configured client and device; pass `--notify` to also push it as a
  single consolidated ntfy alert (always sent, via `-A`). Intended to be run
  on demand (e.g. "what's the status right now?"), not on a schedule.
- `server/camera-reachability-check.sh` — checks one named device from
  `devices[]` (default `Camera`, override with `CAMERA_DEVICE_NAME`) and
  sends an alert (always sent, via `-A`) only when it's unreachable; no
  alert when reachable, no recovery notice. Intended for cron, e.g. every
  5 minutes, so it runs continuously even outside a service window.

Both require `jq`, `curl`, and `ntfy-notify.sh` at `/usr/local/bin/ntfy-notify.sh`.

### Branding and version footer

The dashboard, login and help pages take their name from an optional `branding`
section in `/etc/church-monitoring/server-config.json` (see
`server/config.example.json`); every field falls back to a generic default:

| Field | Default | Used for |
|---|---|---|
| `title` | `Church Monitoring` | Page titles and the heading |
| `icon` | `📡` | Text or emoji beside the heading |
| `organization` | empty | Shown first in the footer |

`branding.cgi` serves these without a login (the login page needs them) and
returns nothing but display text. The footer also shows the installed server
release (e.g. `v1.1.0-rc.8`) from `installed-version.json` via `version.cgi`,
which does require a login. Changes take effect on the next page load, with no
restart.

## Management Commands

Run these on the **server**:

```bash
# Generate a new enrollment token for another client
sudo ./server/generate-token.sh

# Manually sign a certificate signing request
sudo ./server/sign-csr.sh <path-to-csr>
```

Dashboard user accounts (add/remove, change roles, reset passwords, lock/unlock)
are managed from the dashboard itself, in the admin-only "Manage Users" panel
after logging in at `https://<host>:<port>/login.html` — see
[User Accounts & Roles](#user-accounts--roles) below.

## User Accounts & Roles

The dashboard has its own login screen with per-account sessions and three roles:

| Role | Can do |
|------|--------|
| `user` | Read-only: view status, screenshots, backup status, calendar images |
| `contributor` | Everything a `user` can, plus actions: reboot, restart services, CEC control, mode-switch, calendar settings, backup creation, calendar image upload/archive/restore |
| `admin` | Everything a `contributor` can, plus user management: add/remove users, change roles, reset passwords, lock/unlock accounts; and downloading backups, which contain every key, the CA key and password hashes |

Any logged-in user can change their own password from the dashboard header
(requires the current password). Five consecutive failed login attempts locks
the account out temporarily, with an exponentially increasing wait (30s, 1m,
2m, 4m, ... capped at 30 minutes) for each additional failed attempt — an admin
can also lock/unlock accounts manually at any time. Passwords are stored as
SHA-512 crypt hashes (`openssl passwd -6`), never in the clear.

## File Locations

### Server

| Path | Purpose |
|------|---------|
| `/etc/church-monitoring/` | Configuration root |
| `/etc/church-monitoring/ca/` | CA certificate and key |
| `/etc/church-monitoring/ssl/` | Server client certificate |
| `/etc/church-monitoring/tokens/` | Enrollment tokens |
| `/etc/church-monitoring/users.json` | Dashboard accounts (hashed passwords) |
| `/etc/church-monitoring/sessions/` | Active login sessions |
| `/etc/church-monitoring/installed-version.json` | Installed server/client release metadata |
| `/var/www/church-monitoring/` | Dashboard web root |
| `/usr/lib/cgi-bin/church-monitoring-server/` | Server CGI scripts |

### Client

| Path | Purpose |
|------|---------|
| `/etc/church-monitoring/` | Configuration root |
| `/etc/church-monitoring/ssl/` | Agent certificate and CA cert |
| `/etc/church-monitoring/client-config.json` | Service configuration |
| `/etc/church-monitoring/installed-version.json` | Installed server/client release metadata |
| `/var/cache/church-monitoring/` | Cached status data |
| `/usr/lib/cgi-bin/church-monitoring-client/` | Client CGI scripts |

## Configuration Examples

See `server/config.example.json` and `client/config.example.json` for reference configurations.

## Installed Versions

Every server or client install/update records its release tag, source commit,
and installation time in `/etc/church-monitoring/installed-version.json`.
Clients include that data, along with an installed `videokiosk2` version when
present, in their status payload. The dashboard displays the release tags and
shows the commit and installation time in the Version tooltip.

## Releases

`VERSION` records the current release version. Update it in the same PR as a
user-visible change: increment major for incompatible changes, minor for new
backward-compatible features, and patch for fixes.

After merging a stable release to `master`, push a SemVer tag such as `v1.0.0`.
The **Publish Release** workflow creates the GitHub release and attaches a
versioned source tarball. For branch testing, run that workflow from the branch
with a tag such as `v1.1.0-rc.1`; it creates a GitHub prerelease rather than a
latest stable release. Set `VERSION` to the intended final version (`1.1.0` in
this example) before publishing the candidate.

## License

MIT
On Ubuntu, opt into an AppArmor complain-mode rollout after Apache is already
configured with the compatible prefork MPM:

```bash
sudo ./server/install.sh --update --configure-apparmor
```

On an Ubuntu client, enable its CGI hat the same way:

```bash
sudo ./client/install.sh --update --configure-apparmor
```

For an unattended update, choose the client service configuration explicitly.
`E` keeps the enrolled host's current config, `I` imports the archive's
`client/config.json`, and `N` runs the normal service prompts:

```bash
sudo ./server/install.sh --update
sudo ./client/install.sh --update --config-choice E
```

The shared `configure-apparmor.sh` script never changes Apache's MPM. It skips
non-Ubuntu hosts, including Raspberry Pi OS, and skips Ubuntu hosts not already
using `mpm_prefork`. Profiles begin in complain mode; inspect
`journalctl -k | grep apparmor` before explicitly switching to enforcement with
`sudo ./configure-apparmor.sh --role server --mode enforce` or `--role client
--mode enforce`. Enforcement applies to the monitoring CGI hat; Apache's parent
profile remains in complain mode so unrelated Apache startup behavior is not
blocked.

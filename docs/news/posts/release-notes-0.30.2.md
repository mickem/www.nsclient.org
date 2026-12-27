---
date:
  created: 2026-12-27
---

# 0.30.2 Stand-alone e-mail alerts, a drop-in for the NCPA agent, and stored state in SQLite

0.30.2 turns SMTPClient into a stand-alone alerting channel: a readable HTML mail, mail on changes only with reminders and recoveries, a heartbeat, and the machine's diagnostics in the alert. The experimental NCPAServer now answers NCPA's own nodes, so the Nagios XI NCPA wizard and existing `check_ncpa.py` service definitions work against NSClient++. The agent's stored state moves to an SQLite database with a new `nscp storage` command, scripts can keep state there, and every module can publish its metrics in full, as a summary or not at all. There are four new checks, CheckDisk is built on macOS, and the generated TLS certificate is valid for ten years. The Windows installer's wizard shows its settings page again.

0.30.0 was only published as a pre-release, and 0.30.1 fixed the installer fault found while it was being cut. 0.30.2 fixes two of the new checks, `check_sensors` and `check_rds_experience`, which testing the release showed to be wrong on current systems. These notes cover all three.

## ✨ Highlights

- ✉️ **E-mail alerts that stand on their own.** A target sends a built-in HTML mail with the check's output and a table of its performance data, to several recipients. With `notify = changes` it mails a problem once it is confirmed, reminders while it lasts, a change of severity and the recovery, as one thread, and `heartbeat` tells a healthy host from a dead agent. `include context = diagnostics` adds the top processes and services in trouble to the alert (#1893, #1911, #1914, #1926).
- 🔁 **The Nagios XI NCPA wizard works against NSClient++.** `NCPAServer` serves NCPA's `cpu`, `memory`, `disk`, `interface`, `services`, `processes`, `system` and `user` nodes and `/testconnect/`, answered by the agent's own checks, and `nscp ncpa install` sets it up in one step (#1922, #1923, #1928).
- 🗄️ **Stored state in SQLite, and a command line for it.** Bookmarks, disk trends, web sessions and script state are committed to `nsclient.sqlite3` as they are written, so they survive a crash. `nscp storage` lists, exports, imports, renames, deletes and prunes them, entries can expire, and Lua and Python scripts get a `Storage` API (#1916, #1925, #1917, #1892).
- 📊 **Metrics publishing levels.** Every module that publishes metrics can publish them `full`, as a `summary` (the total row of each per-instance section) or `off`, per module and per section. New `total` rows add up the network interfaces, the filesystems and the Proxmox nodes and guests (#1884, #1885).
- 🌀 **Four new checks.** `check_sensors` for fans, voltages and clocks, `check_vmware_guest` for host contention seen from inside a VMware guest, `check_fsrm_quota` for File Server Resource Manager quotas and `check_rds_experience` for how an RDP session feels. All four are experimental (#1900, #1905, #1901, #1899).
- 🍎 **CheckDisk on macOS.** The macOS package gains `check_drivesize`, `check_mount`, the file checks, `check_disk_io` and `check_disk_health`, with the storage facts (#1939, #1943).
- 🔐 **The generated certificate is valid for ten years and can be renewed.** Listeners warn 30 days before it expires, `nscp nrpe make-cert --renew-within` replaces only a certificate NSClient++ generated, and the Linux packages ship an opt-in renewal timer (#1645, #1883).
- 🔎 **Checks proposed for what is on the host.** `nscp discovery --suggest-checks` names a check for each service of software it recognises, each fixed volume and each scheduled task, and says what it found that the check is for (#1838).
- 🪟 **The Windows installer shows its settings page again.** The wizard skipped the page with allowed hosts, password and modules, and an upgrade through Custom or Complete wrote the defaults over the settings the host had. Both are fixed (#1956).
- 🩹 **Two of the new checks work on current systems.** `check_sensors` reads current LibreHardwareMonitor releases, which no longer have the WMI provider, through their web server. `check_rds_experience` reports one record per session on Windows Server 2025, where it reported two (#1965, #1964).
- 🛡️ **Security.** SMTP target settings such as `password` and `security` were never read and now take effect, clearing the web log needs `logs.delete`, and on Windows the stored state is restricted to SYSTEM and Administrators (#1887, #1932, #1929).

## 🔍 Detailed changes

### ✉️ SMTPClient — stand-alone e-mail alerts

A target that names no template now sends a built-in mail instead of `Hello, this is %source% reporting %message%!`: the check, the host and the status in a coloured title, the check's output, and a table of its performance data with the thresholds. It is HTML with a plain-text alternative, and the default subject is `[NSClient++] ${alias} on ${host} is ${status}`.

| Setting or command | What it does |
|--------------------|--------------|
| `recipient = a@example.com, b@example.com` | Several recipients, all sent the same mail. |
| `format = text` | Sends the plain text alone. |
| `template file`, `text template file` | A [Mustache](https://mustache.github.io/mustache.5.html) template for the body (HTML when the file ends in `.html`) and for its plain-text alternative. |
| `notify = changes` | Mails only problems, reminders, changes of severity and recoveries. |
| `confirm`, `remind every`, `minimum status` | How many results in a row open an incident, how often to mail again while it lasts, and the least severe status that counts. |
| `forget after`, `notify removed` | When a check that stopped reporting is forgotten, and whether that is mailed. |
| `heartbeat = 24h` | A summary mail that often, whatever happened: `[Heartbeat] NSClient++ on web01: 12 checks, 1 problem`. |
| `include context = diagnostics` | Adds the tables of the latest diagnostics snapshot to a problem mail. Needs `capture diagnostics = true` under `[/settings/core/failed checks]`. |
| `nscp smtp test [--target name]` | Sends a sample alert through a target and reports whether the server took it. **Send test mail** in the web UI does the same. |

```ini
[/settings/SMTP/client/targets/default]
address = smtp.example.com:587
sender = nsclient@example.com
recipient = ops@example.com, oncall@example.com
notify = changes
confirm = 3
remind every = 4h
heartbeat = 24h
include context = diagnostics
```

- **Mail on changes only.** The target remembers what each check last reported and what the recipient was told. Mails go out from a queue per target and are retried with a growing delay, and the state is saved in the agent's store, so a restart neither repeats nor forgets a problem. A schedule that feeds such a target must report every status (`report = all`, the default), or the recovery never arrives.
- **Templates see the whole result.** Subjects and bodies, and SyslogClient's tag and message, are rendered against `alias`, `command`, `host`, `time`, `status`, `output`, `perfdata` and `message`, written `${name}`, `%(name)` or the older `%name%` (#1887).
- **`${host}` names this machine.** A result without a host of its own no longer renders an empty `${host}`, and the agent announces its own name in EHLO instead of `localhost`.
- **Lua.** A `simple_subscription` handler gets a fifth argument with the schedule's `alias`, the `target`, tags and what kind of notification the result is, and `simple_submit` takes a table that sets them (#1902).

The walkthrough is [Stand-alone E-mail Alerts](https://nsclient.org/docs/scenarios/standalone-email-alerts/).

### 🔁 NCPAServer — NCPA's built-in nodes

The module is still experimental and not loaded by default. It used to answer the `plugins/` node only. It now serves NCPA's own nodes with NCPA's check semantics (`-w`, `-c`, `-u`, `aggregate=`, `delta`), so these work unmodified:

```
check_ncpa.py -H web01 -t TOKEN -M cpu/percent -w 80 -c 90 -q 'aggregate=avg'
check_ncpa.py -H web01 -t TOKEN -M 'disk/logical/|'
check_ncpa.py -H web01 -t TOKEN -M services -q 'service=ssh,status=running'
```

The nodes are answered by the agent's own checks (`check_cpu`, `check_memory`, `check_network`, `check_service`, `check_process`, `check_drivesize`, `check_users`, ...), so `CheckSystem`, `CheckDisk` and `CheckSecurity` have to be loaded and the `os` facts switched on. `nscp ncpa install --token <token> [--allowed-hosts <list>]` sets all of that, and the web UI's NCPA page says when something is missing. Two new keys under `[/settings/NCPA/server]`: `default units` (`Gi`) and `expose version`.

To answer as a real NCPA agent does, three checks changed underneath:

| Check | Change |
|-------|--------|
| `check_drivesize` (Linux, macOS) | `drive=all-mounts` lists every mount, pseudo filesystems included, and `exclude-type=` leaves filesystem types out before anything is read from them (#1942). |
| `check_memory` (Linux, macOS) | `type=available` counts what the kernel can hand out without swapping as free (`MemAvailable`). NCPA's `memory/virtual` uses it (#1936). |
| `check_process` | On Windows `System`, `Registry` and the like are named instead of listed with an empty name, and `scan-idle=true` lists the System Idle Process. On Linux a name cut at 15 characters is completed from the command line (#1940, #1934). |

See [Nagios NCPA](https://nsclient.org/docs/scenarios/ncpa/) for the setup and [NSClient++ and NCPA](https://nsclient.org/docs/comparisons/ncpa/) for where the two still differ.

### 🗄️ Core — stored state in SQLite and `nscp storage`

What modules and scripts keep through the storage API (CheckDisk drive trends, CheckLogFile and CheckEventLog bookmarks, WEBServer sessions, SMTPClient state, script state) is now in `${storage-path}/nsclient.sqlite3`. Every write is committed as it is made, where the whole store used to be rewritten at shutdown, so state is no longer lost when the agent is killed. The old `nsclient.db` is imported once and renamed `nsclient.db.bak` (#1916).

- **Where it is.** On Unix beside the old file (`/var/lib/nsclient` on a packaged install). On Windows in the `storage` folder of the layout in use, restricted to SYSTEM and Administrators, where `nsclient.db` was in LocalSystem's profile folder (#1929).
- **`nscp storage`** works on the store from the host's command line: `list`, `export`, `import`, `delete`, `rename` and `prune`, each with `--dry-run` and `--json`. Renaming an alias no longer loses its bookmarks: `nscp storage rename --plugin CheckLogFile --alias logs_a --to-alias app_logs` (#1925).
- **Entries can expire.** An entry is persistent, as before, or transient: deleted once it has gone unused for its time-to-live. The stored web session table is now transient (#1917).
- **Scripts.** Lua gets a `Storage()` object and Python a `Storage` class with `set_string`, `get_string` and `get_all`. Each script has a store of its own (#1892).
- **Keys with a dot.** Context `app`, key `db.host` and context `app.db`, key `host` were the same entry. They are now kept apart.

The page is [Stored State](https://nsclient.org/docs/concepts/storage/).

### 📊 Metrics — publishing levels

CheckSystem, CheckSystemUnix, CheckDisk, CheckProxmox, CheckMSSQL, CheckHyperV, Scheduler, GearmanClient, PythonScript and the core each gained a `metrics` section. `default` sets the level for the module and one key per section overrides it:

```ini
[/settings/system/windows/metrics]
default = summary
cpu = full
network = off
```

`summary` keeps only the aggregate row of a per-instance section (`core="total"`, `nic="total"`, `drive="total"`), and `off` leaves the section out. The default is `full`, which publishes every key it did before. The level only decides what reaches `/api/v2/metrics`, `/api/v2/openmetrics` and the metrics clients. Checks read the collectors as before.

New at `full` and `summary` alike: `system.network.total.*`, `disk.free.total.*`, `proxmox.node.total.*` and `proxmox.guest.total.*`.

### 🌀 New checks

| Check | Module | What it reports |
|-------|--------|-----------------|
| `check_sensors` | CheckSystem | One row per fan (`rpm`), voltage rail (`voltage`) and clock, with the chip's own limits and its `alarm` and `fault` flags. Linux reads hwmon. Windows reads LibreHardwareMonitor, which has to be running, through its WMI provider or its web server (#1900, #1965). |
| `check_vmware_guest` | CheckSystem | CPU stolen time, ballooned and host-swapped memory, and the limits, reservations and shares the host applies, from the counters VMware Tools installs (#1905). |
| `check_fsrm_quota` | CheckDisk | Limit, usage and share in use of every FSRM quota on a Windows file server, where a volume has free space but a user's quota is full (#1901). |
| `check_rds_experience` | CheckWindowsApps | Round-trip time, bandwidth, packet loss, frame quality and skipped frames per connected Remote Desktop session (#1899). |

```
check_sensors "warning=rpm < 500 and label like 'cpu'" "critical=fault = 1 or (voltage < 11.4 and label = '+12V')"
check_rds_experience "warning=rtt > 150" "critical=rtt > 300"
```

A host without the underlying data answers UNKNOWN (no sensors, not a VMware guest) rather than a quiet OK. A server without the FSRM role reports OK with "No FSRM quotas found".

### 🍎 macOS — CheckDisk

`check_drivesize`, `check_mount`, `check_files`, `check_single_file`, `check_largest_files`, `check_disk_write`, `check_uncpath`, `check_disk_io`, `check_disk_health` and the storage facts work on a Mac (#1939, #1943). A few things read differently than on Linux:

- **`/` is the sealed, read-only system volume.** Its used share stays low however full the disk is, so a check meant to catch a full Mac belongs on the Data volume: `drive=all-mounts` lists it.
- **Disk load is judged on latency.** macOS counts the time spent on requests, so `percent_disk_time` reads 100% on a fast SSD that is coping easily. The default thresholds on macOS are `total_latency > 20` and `> 50` milliseconds.
- **`check_smart` has no reader on macOS** and answers UNKNOWN. CheckLogFile is still not built there.

### 🔐 Certificates — ten years, and renewal

The self-signed certificate the listeners generate when none is configured, and the CA `nscp nrpe install` generates, were valid for one year, and nothing renewed them (#1645). What is generated now is valid for ten years. An upgrade does not replace a certificate that is already there.

- **Listeners warn** at start-up when their certificate has expired or expires within 30 days.
- **`nscp nrpe make-cert --renew-within N`** generates a missing certificate, replaces one NSClient++ generated that expires within N days, and keeps a certificate you installed. `--days` sets the validity.
- **`nsclient-cert-renew.timer`**, in the Linux packages and off by default, renews daily and restarts the service when it did.

### 🔎 Discovery, Icinga and the web UI

- **`nscp discovery --suggest-checks`** proposes a "running" check for each automatic service of software it recognises (SQL Server, IIS, Docker, PostgreSQL, nginx, ...), free space for each fixed volume, the last result of each Windows scheduled task outside `\Microsoft\`, and the known-bad events of the Windows roles the host has. `--json` prints the list for a script. Experimental (#1838).
- **`IcingaAgent` connects to both parents of an HA zone.** Set `second parent host` and `second parent endpoint` under `/settings/Icinga/agent`. `nscp icinga-agent import` writes both when the parent zone has two endpoints (#1880).
- **Save and reload is one click, and waits.** A module page in the web UI saves, stores and reloads with one button, which spins until the agent reports that the reload has finished and names a module that refused its settings. `GET /api/v2/settings/status` has a `reload` object for REST clients (#1890, #1891).

### 🛡️ Security and access control

| Change | Who is affected |
|--------|-----------------|
| The keys of an SMTP target section (`sender`, `recipient`, `password`, `security`, `insecure-skip-verify`, ...) were declared but never read. They now take effect, and a target with a `password` refuses a request that redirects the mail (#1887). | Setups with `[/settings/SMTP/client/targets/<name>]` sections. |
| `DELETE /api/v2/logs/status`, behind `Clear log` in the web UI, asks for `logs.delete`. It asked for `logs.list` (#1932). | Custom roles with `logs.list` whose users should clear the log. |
| NCPAServer's built-in nodes report host details to token holders. | Installs that enabled the experimental NCPAServer. |
| On Windows the `storage` folder is restricted to SYSTEM and Administrators in both layouts (#1929). | A service that runs under an account of its own needs *Modify* on it. |
| `nscp` commands say when the service's account cannot use what they created, with the `icacls` or `chown` to run. Nothing is granted automatically (#1944). | Services that do not run as LocalSystem. |
| Reinstalling with `LAYOUT=modern` keeps the folder an uninstall left when only Administrators could write to it (#1889). | The experimental modern layout. |
| `include context` mails process names, services and log messages off the host (#1926). | Targets that set it. The default is `none`. |
| `check_sensors` on Windows asks `http://127.0.0.1:8085/data.json` when LibreHardwareMonitor's WMI provider gives nothing, and does not verify what answers (#1965). | Hosts with untrusted local users that run `check_sensors` without the helper: set `web server url` to empty. |
| Two new discovery probes, `host.volumes` and `host.tasks`, sit behind the `discovery.run` grant (#1838). | Nothing to do. |

### 🪟 Windows installer — the settings page

The wizard's page with allowed hosts, password and modules was skipped: Typical and Complete (since 0.8.0) and Custom (since 0.11.21) went straight to *Ready to install*, and only **Back** revealed it. Custom and Complete also skipped reading the existing configuration, so an upgrade through either wrote the defaults over it (#1956).

- **The settings page is shown** on all three routes, and Custom and Complete read the existing configuration first, as Typical always did.
- **A configuration that cannot be read** shows the installer's error page. It used to show the "cannot change" page instead. The page now says what continuing does: no settings are written, and the source only becomes the primary one in `boot.ini` (#1958).
- **The default configuration source** (`ini://${shared-path}/nsclient.ini`) is listed in the drop-down. On the modern layout the closest entry was a different, empty file in Program Files.
- **The *Install sample configuration* checkbox is gone.** It did nothing, and the undocumented `GENERATE_SAMPLE_CONFIG=1` option behind it is removed. `nscp settings --generate --add-defaults --load-all` still fills the configuration with every option.

Silent installs (`/qn`) and upgrades through Typical were not affected.

### 🩹 Fixed in 0.30.2 — `check_sensors` and `check_rds_experience`

**`check_sensors` and current LibreHardwareMonitor releases.** Current releases of the helper no longer have the WMI provider the check reads, so on a host running one the check answered `UNKNOWN: No hardware sensors found` and blamed a helper that "is not running". The check now also reads the helper's remote web server. Switch it on in LibreHardwareMonitor (*Options → Remote Web Server → Run*) and the check finds it, with nothing to configure in the agent. A helper whose WMI provider still answers is read as before (#1965).

```ini
[/settings/system/windows/sensors]
; the default; set it to empty to never ask the web server
web server url = http://127.0.0.1:8085/data.json
web server user =
web server password =
```

- **Names.** Current processors label a core's clock and its voltage alike. The check told them apart with a number (`... P-Core #1` and `... P-Core #1-1`). They are now `... P-Core #1 clock` and `... P-Core #1 voltage`. Only names shared by sensors of different types change.
- **The reason given with `No hardware sensors found`** says what each interface answered, for example `LibreHardwareMonitor's WMI provider is not registered` followed by what the web server answered.
- **Credentials stay out of the output.** An address of the form `http://user:password@host/` is refused without being repeated, and messages show only the host, port and path.
- **The agent trusts what answers at the address.** While the helper is not running, any local user can listen on port 8085 and answer with readings of their own. See the [security notice](https://nsclient.org/docs/security/notices/#hardware-sensors-are-read-from-a-local-web-server-by-default).

**`check_rds_experience` and one record per session.** Windows Server 2025 spells a session's counter instance `RDP-tcp 0` in the network counters and `RDP-Tcp 0` in the graphics counters. The check joined the two on the exact name, so one session came back as two records, one with `frame_quality` 0 and one with `rtt` 0. A threshold such as `frame_quality < 80` matched every session, and one that combined both halves (`rtt > 150 and frames_skipped > 5`) matched none. The join now ignores case, and the record carries the network spelling (#1964).

### 🐛 Bug fixes

- **`check_cpu` on hosts with more than 64 logical CPUs** reads every processor group. It used to report the wrong load, sometimes negative billions of percent (#780, #1879).
- **A sender host name with a colon or a slash** is sent whole by the client modules. An IPv6 address from `${address_ipv6}` arrived as `2001` (#1894).
- **SimpleFileWriter and SimpleCache** no longer write an empty `${host}` for scheduled and script results.
- **A submission no listener accepted** is reported as failed, so a real-time filter retries it (#1888).
- **A result that arrives during a settings reload** is mailed with complete settings (#1915).
- **Log paging over REST** no longer repeats the last entry of the previous page, and the `rel="last"` link no longer points at an empty page (#1932).
- **`check_fsrm_quota`** no longer reports a partial quota list as OK (#1908).
- **Shutdown** waits for settings calls that are still in flight (#1859).

### 📦 Packaging and building

- **Building from source needs SQLite 3.24 or newer** (`libsqlite3-dev`, `sqlite-devel`, or `SQLITE_SOURCE_DIR` on Windows). `-DNSCP_WITH_SQLITE=OFF` builds without it and keeps `nsclient.db`, as the legacy Windows XP build does (#1913).
- **The macOS package** carries CheckDisk.
- **The Linux packages** install `nsclient-cert-renew.timer`, disabled.

## ⚠️ Upgrade notes

The full list is on the [upgrading page](https://nsclient.org/docs/setup/upgrading/), and the security fixes are on the [security notices page](https://nsclient.org/docs/security/notices/).

- **Windows hosts upgraded with the wizard through Custom (0.11.21 to 0.30.0) or Complete (0.8.0 to 0.30.0):** check `nsclient.ini`. `allowed hosts` may be back at `127.0.0.1`, the password replaced by a generated one, and the web server enabled. After a first install through the wizard, check that `allowed hosts` names the monitoring server.
- **`check_sensors` on Windows:** a name shared by sensors of different types now ends in the type (`... P-Core #1 clock`). Update a filter, threshold or perfdata consumer that names one, and anything that matches the old `No hardware sensors found` reasons. A host with no helper takes about two seconds longer to answer its UNKNOWN.
- **`check_rds_experience`:** a session is one record. Perfdata that carried the graphics spelling (`'RDP-Tcp 0_frame_quality'`) now carries the network one (`'RDP-tcp 0_frame_quality'`), which starts a new series in a graphing backend. Check thresholds and filters on `session`, `has_network` or `has_graphics` written around the split records.
- **SMTPClient: review your target sections before upgrading.** `password`, `security`, `insecure-skip-verify` and `allow recipient override` were ignored and now change how the mail is sent. A `password` with `security = none` is refused.
- **SMTPClient: the default mail and subject changed.** A target without `template` or `subject` sends the built-in mail. Set `template = Hello, this is %source% reporting %message%!` and `subject = [NSClient++] %source%` to keep the old ones. Mail rules that match the whole subject need a look.
- **SMTPClient: EHLO announces this machine's name.** If a mail server checks it against DNS and the name does not resolve, set `ehlo-hostname` on the target.
- **Stored state: stop the service before upgrading, and check backups.** `nsclient.db` becomes `nsclient.sqlite3` with `-wal` and `-shm` files beside it. On Windows it moves to the `storage` folder. An older agent does not read the new file: to downgrade, rename `nsclient.db.bak` back.
- **Windows services with an account of their own** need access to the `storage` folder, or they keep their state in memory and log an error.
- **`check_cpu` with `use pdh for cpu`, or more than 64 CPUs:** cores are named `core 0`, `core 1`, ... instead of `0`, `1`. Filters, perfdata labels and metric keys that name a core change.
- **`check_process`:** a filter on an empty name (`exe = ''`) on Windows, or on a name cut at 15 characters on Linux (`exe = 'systemd-journal'`), no longer matches. Use the full name.
- **NCPAServer on Linux:** `memory/virtual` reports a much lower usage on a host with a large page cache, as a real NCPA agent does, and `disk/logical` lists more mounts.
- **SimpleFileWriter and SimpleCache:** file lines that had an empty host now carry one, and cache keys change from `/check_cpu` to include the host.
- **Client modules:** a `hostname` or `source` with a colon or a slash now arrives whole. Make sure the monitoring server knows the host by that name.
- **Generated certificates from an earlier version** keep their one-year validity. Where clients verify them, run `nscp nrpe make-cert --renew-within 365`, restart the service and copy the new certificate to those clients.
- **Custom web roles:** add `logs.delete` where users with `logs.list` should clear the log.
- **Web UI:** every save on a module page now reloads the agent.

## Download

[You can download the new version from GitHub](https://github.com/mickem/nscp/releases/0.30.2){ .md-button }

// Michael Medin

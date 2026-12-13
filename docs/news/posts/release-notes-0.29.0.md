---
date:
  created: 2026-12-13
---

# 0.29.0 Proxmox VE monitoring, a drop-in for the Icinga 2 agent, and more of the Windows checks on Linux

0.29.0 adds an experimental CheckProxmox module that watches a Proxmox VE node or cluster through its API, and makes the Icinga agent a near drop-in for the Icinga 2 Windows agent: it answers the ITL commands and seven Icinga for Windows plugins under their own names, and can take over an existing agent's identity. CheckMSSQL, `check_file_security` and `check_tasksched` now run on Linux. The bundled `check_nsclient` can show the evidence behind a failed check and have a language model explain it. On Linux the service logs to the systemd journal, and the packages keep their certificates in `/etc/nsclient/security`.

## ✨ Highlights

- 🖥️ **Proxmox VE monitoring.** The new experimental `CheckProxmox` module reads a node or cluster over the PVE REST API with a read-only token: `check_proxmox`, `check_proxmox_nodes`, `check_proxmox_storage` and `check_proxmox_vms`, plus fact sets, metrics and discovery probes. On a PVE node, `nscp-proxmox-setup` creates the user, the token and the configuration in one step (#1836, #1847).
- 🔁 **Replace the Icinga 2 agent without touching the master.** `IcingaAgent` answers the ITL's Windows commands (`disk-windows`, `load-windows`, ...) and seven `Invoke-IcingaCheck*` plugins with the service's own thresholds. `nscp icinga-agent import` copies an Icinga 2 agent's endpoint name, certificate and parent, so nothing has to be signed again (#1765, #1869, #1822).
- 🗄️ **CheckMSSQL runs on Linux.** The Debian and Ubuntu packages carry the same module as Windows, with every `check_mssql*` check, the facts and the metrics, and it talks to SQL Server through unixODBC. A Linux agent can now watch a remote instance or SQL Server on Linux (#1857).
- 🐧 **More checks on Linux.** `check_file_security` reads owner, group, mode bits and POSIX ACLs and gains a directory walk. `check_tasksched` reports systemd timers (#1743, #1848).
- 💡 **Why did the check fail?** The bundled `check_nsclient` 1.2.2 can print the metrics and diagnostics the agent recorded when a check failed, and with `--llm` add an explanation from Claude, ChatGPT or a local Ollama model below the check's own output. Status, perf data and exit code stay the check's (#1874, #1864).
- 📝 **The Linux service logs to the journal.** Each line carries its level, so `journalctl -u nsclient -p warning` finds the warnings and errors. `nsclient.log` is no longer written under systemd (#1862, #1702).
- 🔐 **Certificates move to `/etc/nsclient/security` on Linux and macOS.** They are out of the package directory, the install scripts move existing files and generate the TLS certificate, and no CA is generated where nothing verifies against it (#1863, #1860, #1861).
- 📊 **New checks and metrics.** `check_dhcp_scopes` and `check_dhcp_server` for Windows DHCP servers (#1790), engine counters from CheckMSSQL as metrics (#1857), `check_network total=true` (#1835), and an `smbios_uuid` fact that joins an agent inside a VM to the VM's record on the hypervisor (#1855).
- 🛡️ **Security.** A wildcard in `allowed files` no longer exposes the tree beneath a directory it matches, `allowed hosts` refuses a malformed `/prefix` instead of guessing (#1659), and exec requests made by modules and scripts now name their caller for the permission log (#1871).

## 🔍 Detailed changes

### 🖥️ CheckProxmox — Proxmox VE

The module is experimental and not enabled by default. It runs on the PVE node itself or on any other Linux or Windows machine.

| Check | What it reports |
|-------|-----------------|
| `check_proxmox` | API reachable, version, quorum, nodes online. |
| `check_proxmox_nodes` | One row per node: online state, CPU, memory, root file system. |
| `check_proxmox_storage` | One row per storage: available on its nodes, how full. A shared storage is one row however many nodes see it. |
| `check_proxmox_vms` | One row per VM and container: state, HA state, lock, CPU, memory, uptime. `vm=` names guests that must exist and run. |

The API is configured once under `[/settings/proxmox]` (`url`, which takes several node URLs tried in order, `token id` plus `token secret` or `token file`, `ca`, and `node`), and the web UI has a page for it. No check accepts `url=`, `host=` or `token=`, so a REST caller cannot redirect the token to another server. The `proxmox`, `proxmox.vms` and `proxmox.containers` fact sets and the `proxmox` metrics are off until switched on. Discovery suggests the module on a host running `pveproxy`, `pvedaemon` or `pve-cluster`.

`nscp-proxmox-setup`, in the Linux packages, does the manual setup in one step when run as root on a PVE node:

```
nscp-proxmox-setup --dry-run    # print the plan
nscp-proxmox-setup              # user nscp@pve (PVEAuditor), a token, /etc/nsclient/pve-token, [/settings/proxmox]
```

It checks with `openssl s_client` that the URL verifies against the CA before it creates anything, and never replaces a token that already exists.

### 🔁 IcingaAgent — migrating from the Icinga 2 Windows agent

The module is still experimental and not loaded by default.

- **ITL commands.** `disk-windows`, `load-windows`, `memory-windows`, `swap-windows`, `service-windows`, `procs-windows`, `uptime-windows`, `users-windows`, `network-windows`, `perfmon-windows`, `update-windows`, `ping-windows` and the `nscp-local` commands are answered under their Icinga names, with the service's variables converted to the matching query's `-w` / `-c`. A script or alias that already has one of those names keeps answering it.
- **Icinga for Windows plugins.** `Invoke-IcingaCheckCPU`, `...Memory`, `...PartitionSpace`, `...UsedPartitionSpace`, `...Uptime`, `...Service` and `...ProcessCount` are answered with their thresholds and units converted (`80%`, `5GB`, `20d`, `@10:20`), whether the `CheckCommand` is `PowerShell Base` or imports `ifw-api`. A parameter with no counterpart is refused by name and the service goes UNKNOWN, rather than running a check that watches something else.
- **Your own commands** map to queries under `/settings/Icinga/agent/commands`. `translate commands = false` turns the built-in translations off.
- **`nscp icinga-agent import`** reads the endpoint name and parent from `constants.conf` and `zones.conf`, checks that the certificate, key and CA belong together, and copies them into NSClient++. `--dry-run` shows the plan, and `--stop-icinga` stops and disables the `icinga2` service once the import succeeds.

### 🐧 Linux — file security and scheduled tasks

**`check_file_security`** no longer answers "not supported" off Windows. It applies the Windows rules to Unix: a write bit on `other` is CRITICAL, and any other user or group with write access is a WARNING unless it is `root`, the owner you expect or a trustee named with `allow-write`. New on every platform:

| Addition | What it is |
|----------|------------|
| `expected-group`, `group`, `group_expected` | The owning group, with an allow-list like `expected-owner`. |
| `mode`, `setuid`, `setgid`, `sticky`, `has_acl` | Unix permission bits and special bits (`critical=mode != '0600'`). |
| `sddl` | The raw Windows security descriptor. |
| `size`, `written`, `access`, `creation`, `age` | File metadata next to the permissions. |
| `max-depth` | Also inspect what is inside a directory, at most 10000 paths a call. |
| `file access`, `allowed files` in `[/settings/security]` | Which paths a caller may inspect, as for the disk checks. |

**`check_tasksched`** reports the systemd timers on Linux: did the job run, did it succeed, when does it run next. The Windows defaults keep their meaning, and two Linux keywords are new: `result` and `duration`. On Windows the check now converts run times with the offset in force on that date, reports `max_run_time` in seconds, shows no next run for a disabled task, and actually sends the `password` option.

### 🗄️ CheckMSSQL — SQL Server from Linux

CheckMSSQL is now built for the Debian and Ubuntu packages. It is the same module as on Windows: every `check_mssql*` command, the inventory facts and the opt-in metrics, talking to SQL Server through unixODBC instead of the Windows driver manager. A Linux agent can monitor a remote instance, or SQL Server running on Linux (#1857).

The package pulls in unixODBC's driver manager but not a driver. Install Microsoft's `msodbcsql18` from packages.microsoft.com before enabling the module, or every check fails to connect. Three things differ from Windows:

| | Windows | Linux |
|---|---|---|
| Driver | Newest `ODBC Driver NN for SQL Server`, then the legacy driver | Newest `ODBC Driver NN for SQL Server` in `odbcinst.ini`, with no legacy fallback |
| Empty `user` and `password` | Integrated (Windows) authentication | Kerberos: the agent's account needs a ticket, so a SQL login is the usual choice |
| Installed instances | Discovered from the registry | Not discovered: type `server` in |

The RPM and macOS packages do not carry the module yet. This is its first release on Linux, tested against SQL Server 2022 with a SQL login. It is also the first release in which CheckMSSQL can publish the engine counters as metrics, on both platforms (see below).

### 💡 check_nsclient — failure context and LLM explanations

The `check_nsclient` bundled with the MSI, the zip and the Linux packages moves to 1.2.2. A failed check no longer has to be investigated by logging in to the host afterwards: the agent's failed-check log already keeps the metrics snapshot and the diagnostics tables (top processes, services in trouble, recent errors, disk growth spots) captured with each failure, and `check_nsclient` can now read them back right after the check (#1874, #1864).

| Command | What you get |
|---------|--------------|
| `checks execute-with-context CHECK` | The check, then the failure, the metrics and the diagnostics as tables, or one JSON/YAML document. For a terminal. |
| `checks execute-nagios --context-file FILE CHECK` | The check as usual, and the same document written to `FILE` when the check fails. For a ticket or a script. |
| `checks execute-nagios --llm CHECK` | The check as usual, with a language model's explanation as Nagios long output. For the monitoring system itself. |

```
check_nsclient nsclient -p web01 checks execute-nagios --llm check_uptime "warning=uptime < 5000000"
WARNING: uptime: 1d 06:02h, boot: 2026-12-11 15:12:29 (local)|'uptime'=108132s;5000000;86400
Explanation: The host has been up for 1.25 days, which is below the 5000000s (about 58 days) warning threshold.
Likely causes:
  - The warning threshold is far above any normal uptime.
Suggested checks:
  - Check whether warning=uptime < 5000000 is the threshold you meant.
Explained by anthropic/claude-haiku-5-5 (confidence medium); check it against the evidence before acting on it.
```

- **The check stays the check.** The first line, all the performance data and the exit code are what the agent returned. The explanation follows as long output (`$LONGSERVICEOUTPUT$`), and a `|` in the model's text is replaced so it cannot add perf data. A model that cannot be reached, or a used-up limit, leaves the check's state untouched.
- **Models.** `check_nsclient llm login` stores a profile for `anthropic`, `openai` (or anything that speaks its API: Azure OpenAI, vLLM, an in-house gateway) or `ollama`, with the key in the system keyring. `--daily-limit` caps how many explanations a profile gives per day, since a check that stays failed asks again on every interval.
- **On the agent.** Turn on `capture metrics` and `capture diagnostics` under `[/settings/core/failed checks]`, and give the monitoring server's user a role with `failures.list` (and `facts.get` for `--llm`). Without `failures.list` the check still runs and `--llm` explains from the output and facts alone.
- **What leaves the host.** With a hosted model, the check's output and arguments, the metrics, the diagnostics and the inventory are sent to the provider. Credential-like values are masked first, but that is a coarse filter. Use `ollama` when nothing may leave your network.

`nsclient queries` is renamed `nsclient checks` (the old name still works). The Linux binary now needs glibc 2.28 rather than 2.39, so it runs on Rocky 9, and the Linux packages install it executable. The walkthrough, with Nagios and Icinga 2 command definitions, is [Failure Context and LLM Explanations with check_nsclient](https://nsclient.org/docs/scenarios/explained-checks/).

### 📝 Logging — the systemd journal

The packaged unit now starts the service with `--log-backend journal`. One message is one journal entry at its own priority, with the source file and line in parentheses after an error. Before this, every line was written twice, and the journal copy was always at `info` (#1702). To keep the file, add a drop-in with `systemctl edit nsclient`:

```ini
[Service]
ExecStart=
ExecStart=/usr/sbin/nscp service --log-backend threaded-file --run
StandardOutput=null
```

### 📦 Packaging — certificates, packages and `check_nsclient`

- **`/etc/nsclient/security`.** The default `${certificate-path}` on Linux and macOS was inside the package (`/usr/lib/nsclient/security`). The DEB, RPM and macOS install scripts move what was there.
- **The TLS certificate is generated at install.** The install scripts run `nscp nrpe make-cert` as root, so a host configured by configuration management no longer fails every NRPE TLS handshake with `Cannot write to the certificate folder`. An existing certificate is never overwritten, and one only root can read is handed to the service account.
- **No CA where nothing verifies against it.** With `verify mode` not including `peer` (the default), no `ca.pem` / `ca-key.pem` is generated and a missing CA is not reported.
- **Debian 13 amd64.** `NSCP-<version>-debian-trixie-amd64.deb` covers Debian 13 and Proxmox VE 9 (#1829).
- **`check_nsclient` 1.2.2**, described above, runs on Rocky 9 and is installed executable (#1874, #1864).

### 📊 Checks, facts and metrics

| Change | Module | What it does |
|--------|--------|--------------|
| `check_dhcp_scopes`, `check_dhcp_server` | CheckWindowsApps | Scope utilisation and server packet rates and queues on a Windows DHCP server. Experimental (#1790). |
| `metrics = true` | CheckMSSQL | Buffer cache, page life, batch, compilation, deadlock and lock wait rates as `mssql_*` metrics (#1857). |
| `total=true` / `total=only` | CheckSystem | `check_network` adds the interfaces up into a `total` record (#1835). |
| `smbios_uuid` | CheckSystem, CheckProxmox, CheckHyperV | The same string on the guest and on its VM record, so a facts consumer can tell which VM an agent is running in (#1855). |
| Protected processes | CheckSystem | `check_process` reads CPU time, handles and memory for `csrss.exe`, `MsMpEng.exe` and the like. What it still cannot read is `unknown`, not `0` (#1663). |
| ETag and `facts list` | WEBServer | Facts and metrics answer `304 Not Modified` to a revalidation. `nscp test` gains `facts list` (#1641). |
| `vm metrics` | CheckHyperV | The per-VM WMI walk is now opt-in, default off (#1837). |

### 🛡️ Security and access control

| Change | Who is affected |
|--------|-----------------|
| A wildcard in `allowed files` that matches a directory no longer lets `check_files`, `check_largest_files` or a `max-depth` walk list the tree beneath it. | `file access = allowed` with a wildcard entry such as `/srv/*`. End it in `**` if you meant the subtree. |
| `allowed hosts` logs and drops a malformed `/prefix` (`/abc24`, `/33`, a dotted mask) instead of guessing (#1659). | Lists with dotted masks: rewrite `10.0.0.0/255.255.255.0` as `10.0.0.0/24`. |
| Exec requests from modules, scripts and `/api/v2/scripts` carry the caller, and `nscp web` dispatches through declared module commands (#1871). | Scripts calling `simple_exec('any', 'web', [...])`. |
| The built-in `monitoring` role gets `facts.get` on a fresh install. | New installs only. Existing role strings are never rewritten. |
| `check_domain` caps an RDAP answer at 1 MB on the EL9 packages too (#1842). | Nothing to do. |
| `token id` and `token file` are shown instead of `***` (#1853). | Nothing to do. |

### 🐛 Bug fixes

- **External scripts.** Stopping the agent ends scripts that are still running, and a check asked for once the stop has begun answers UNKNOWN. With `kill tree = true` on Windows 8 / Server 2012 and later, a script runs in a job object, which also ends children whose parent has already exited (#1870).
- **`[/includes]`** entries take effect in the order the file lists them, not in the alphabetical order of their names (#565, #1858).
- **`file=` and `path=` together** are all checked by `check_files`, `check_certificate` and `check_file_security`. Before, one spelling silently dropped the other.
- **Linux `check_hardware`** emits `hardware_memory` and `hardware_modules` perf data only from a complete SMBIOS read (#1791).
- **HTTPS clients** no longer leak about 1 MB per reused request on Boost before 1.87, which hit `check_proxmox*` and CheckKubernetes on Debian 13 (#1866).
- **Legacy `CheckDriveSize`** prints `c: Total:` instead of `c:: Total:` (#687, #1865).
- **IcingaAgent's `network-windows`** compares the sum of all interfaces (#1845).
- **A settings reload** no longer waits for CheckMSSQL's metrics read (#1868).

## ⚠️ Upgrade notes

The full list is on the [upgrading page](https://nsclient.org/docs/setup/upgrading/), and the security fixes are on the [security notices page](https://nsclient.org/docs/security/notices/).

- **Linux: `nsclient.log` is no longer written under systemd.** Point log shippers and `check_logfile` at the journal, or add the drop-in above to keep the file.
- **Linux and macOS: certificates are in `/etc/nsclient/security`.** Packaged installs are moved for you. If `boot.ini` sets `shared-path`, a source build, or scripts that write `/usr/lib/nsclient/security/certificate.pem` need attention. `dpkg --purge` now removes the certificates.
- **CheckHyperV: per-VM metrics are off by default.** Set `vm metrics = true` under `[/settings/hyperv]` if you graph them.
- **`check_process`: unreadable counters are `unknown`, not `0`.** Series and low-value alerts on protected processes go silent where the value cannot be read.
- **`check_tasksched`: `max_run_time` is now real.** An expression comparing it used to match against 0 for every task.
- **`allowed files` wildcards and `allowed hosts` prefixes** are stricter, as described above. A host whose only `allowed hosts` entry was malformed refuses every connection until it is fixed.
- **`[/includes]` order.** If two included files set the same key, reorder the entries so the file that should win comes first.
- **External scripts that should outlive a service stop** no longer do.
- **The CheckTaskSched reference page moved** from `reference/windows/` to `reference/check/`.

## Download

[You can download the new version from GitHub](https://github.com/mickem/nscp/releases/0.29.0){ .md-button }

// Michael Medin

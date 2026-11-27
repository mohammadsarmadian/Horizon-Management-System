
# Horizon Monitor

**A self-hosted, open-source monitoring and remote-support portal for Omnissa/VMware Horizon VDI environments.**

Horizon Monitor watches your Horizon deployment end to end — active sessions, Connection Server health, per-machine diagnostics, logon-time breakdowns — and lets admins and helpdesk staff act directly on a session or machine, automate routine remediation, and even open a live remote-control view of a user's desktop, all from one lightweight web portal you run on your own infrastructure.

No telemetry leaves your network. No vendor cloud. No per-seat SaaS bill. Just Apache, Perl, and MariaDB on a box you control.

Video Links to see how is it working:
https://youtu.be/3s9W2lBDUBI?si=Ud38juy3N6eGuxDG 

---

## Table of contents

- [Why this exists](#why-this-exists)
- [Features](#features)
- [Architecture](#architecture)
- [Script Library, Triggers & Actions](#script-library-triggers--actions)
- [Remote Session — MeshCentral integration](#remote-session--meshcentral-integration)
- [Multi-Environment support](#multi-environment-support)
- [Security](#security)
- [Installation](#installation)
- [License](#license)

---

## Why this exists

Horizon's own console tells you *what* is happening. It doesn't tell you *why a specific user's logon took 40 seconds today*, it doesn't let your helpdesk kill one runaway process without a full RDP session, and it has no concept of "when X happens, automatically do Y." Horizon Monitor is the operational layer on top: a background collector that continuously builds a history Horizon itself doesn't keep, a set of per-machine diagnostic panels (Event Log, FSLogix, GPO/RSOP, DEM, processes, performance) that normally require logging into the machine directly, and an automation layer (Script Library + Triggers) so the fix for a recurring problem runs itself the next time the problem shows up.

## Features

**Monitoring**
- Live session list, Connection Server health, and (optionally) vCenter performance stats — all polled in the background, so no page load ever blocks on a live call to Horizon.
- Logon-time breakdown per session (login → Group Policy → profile load → DEM), to answer "why is logon slow" with data instead of guesses.
- Session History that survives Instant Clone destruction — a non-persistent VDI pool destroys the VM the instant a user logs off, so this portal captures what it can *while the session is still open* and keeps it as a durable record.
- Multi-Environment: monitor more than one independent Horizon deployment (separate pod, DR site, or separate customer) from one portal, switchable from the header.

**Per-machine diagnostics, without logging into the machine**
- Windows Event Log, FSLogix container logs, GPO/RSOP results, running processes/applications, DEM profile archive logs, and live performance — each with a cached (fast) view and an explicit "Refetch live" for a real-time re-check.

**Actions & automation**
- One-click Log Off / Restart VM / Send Message / Kill Process / Run Script against any session or machine.
- **Script Library**: author reusable remediation scripts once, run them on demand or automatically.
- **Triggers**: "when this condition is seen, run this script" — event-driven (an Event ID appears, an agent goes offline, a logon/logoff happens) or on-demand batch ("Run now" against every machine matching a scope).
- Full audit trail of every action taken, by whom, with what result.

**Remote Session**
- Live, embedded view-or-control of a session's actual desktop, via a self-hosted MeshCentral server — see below.

**Two transports, your choice per environment**
- **WinRM** (default, no agent to deploy) or the **Horizon Monitor Agent** (a small Go binary, self-updating, for environments where WinRM isn't available or desired).

## Architecture

```
Browser (admin / helpdesk / auditor)
        │
        ▼
 cgi-bin/*.cgi  ◄────────► MariaDB (hzn_* tables)
  (Apache+Perl)                 ▲
        │                       │
        │               collector.pl (~4 min timer)
        │               batch_runner.pl (~3s timer)
        │                       │
        ▼                       ▼
  Connection Server (REST)   vCenter (optional)
        │
        ▼
  Each VDI/RDS machine — WinRM listener, or the Horizon Monitor Agent
```

A background collector (`collector.pl`) polls Horizon (and, optionally, vCenter) on a fixed cycle and writes everything into MariaDB. **The portal itself only ever reads that database** — opening any page is never a live round-trip to Horizon, WinRM, or an Agent. A separate daemon (`batch_runner.pl`, its own ~3s timer) drains the on-demand action queue independently, so a large batch of script runs never delays session/performance polling, and vice versa.

Full diagrams (component overview, the collection cycle, action dispatch, and the Remote Session connection flow) live in [`docs/architecture.md`](docs/architecture.md) / [`docs/architecture.pdf`](docs/architecture.pdf).

## Script Library, Triggers & Actions

Everything an admin or an automated rule can run against a machine goes through the same two script types, enforced identically whether it runs over WinRM or the Agent:

- **Native Command** — one executable + argument line (e.g. `gpupdate /force`, `ipconfig /flushdns`). No shell involved at all: no pipes, no redirects, no chaining, and a hard blocklist against ever invoking a shell or script interpreter (`cmd.exe`, `powershell.exe`, `wscript`, `mshta`, …) as the target executable. This is the safe, default path for everyday one-liners.
- **Script File** — a full multi-line `.bat` or `.ps1` body, run through `cmd.exe`/`powershell.exe` on the target. This is a deliberate, narrow exception for real remediation scripts that genuinely need more than one independent command — gated to admin-only authorship, and the exact script body is written to the audit log in full on every single run.

**Triggers** turn a script into an automated rule: *when* a condition is seen (a specific Event ID appears, an Agent-transport machine goes offline past a threshold, a session logs on, a session logs off) *and* it matches a scope (specific pools, a machine-name pattern, or an AD group), run a given Script Library entry automatically. Triggers are evaluated inside the same background collector cycle that already refreshes session data, so there's no separate polling loop to run or monitor.

A **"Run now"** trigger lets an admin fire a script against every machine matching a scope on demand, as a batch — queued instantly and drained by `batch_runner.pl`'s own fast timer, so a run against hundreds of machines starts within seconds rather than waiting for the next background cycle, and never delays normal monitoring.

Every run — scripted, triggered, or batched — lands in the same audit log: who (or which trigger) ran it, against which machine, with what result.

## Remote Session — MeshCentral integration

Horizon Monitor does **not** implement remote-control itself. For a live, embedded view (or full control) of a session's actual desktop, it couples with a self-hosted **[MeshCentral](https://meshcentral.com)** server — either co-located on the same box or run separately — and only ever shells out to MeshCentral's own `meshctl` CLI, never reimplementing its protocol.

How the coupling works:

1. **One-time setup**: MeshCentral runs its own agent on each VDI machine (pushed from MeshCentral's own console, same as any MeshCentral deployment). The portal is given one scoped automation account and a Device Group to work within — nothing more.
2. **Per-session, on click**: when an admin/helpdesk user opens "Remote Session" on a live session, the portal looks the matching device up by hostname (`meshctl listdevices`), then mints a short-lived, self-contained **guest sharing link** (`meshctl devicesharing --add`) — MeshCentral decodes and validates it entirely server-side, with no separate token/cookie exchange for the portal to broker.
3. **From that point on, the portal is out of the data path entirely**: the browser loads the share link *directly* against the MeshCentral server, and the live view/control session runs purely between the browser, MeshCentral, and the MeshCentral agent on the VM.

**Consent mode** (Prompt for approval / Notify only / Silent) is a per-portal setting passed straight through to MeshCentral's own consent flag — pick whatever your privacy/works-council requirements call for. Every Remote Session start is written to the portal's own audit log (who, which machine, when) even though MeshCentral's own server-side log remains the authoritative record of the full session.

**One Instant Clone caveat worth knowing up front**: the MeshCentral agent persists a certificate-based identity on first run. If it's installed *and started* on a golden image before sealing, every clone forked from that image inherits the identical identity, and MeshCentral only ever sees one device for the whole pool. The fix is a one-line golden-image prep step (install the agent, confirm it connects, then stop it and delete its identity file before sealing) — fully documented in `README.md`'s "Instant Clone pools" section, along with a scriptable per-machine remediation for pools that are already provisioned.

## Multi-Environment support

One portal can monitor more than one independent Horizon deployment — a second pod, a DR site, a separate customer/tenant — switchable from a colored-dot dropdown in the header. Every environment carries its own Connection Server, AD/WinRM credentials, DEM archive share, vCenter, data-source choice, and Agent token, fully isolated from every other environment configured on the same portal.

## Security

- Role-based access (admin / helpdesk / auditor), enforced server-side on every request, not just hidden in the UI.
- Optional TOTP-based two-factor authentication, with admin-enforceable "MFA required" per account and one-time recovery codes.
- CSRF protection on every state-changing request; login rate-limiting with lockout.
- Command/script validation that blocks shell metacharacters and known interpreter binaries outside the one deliberate Script File exception (see above).
- A complete, append-only audit trail of every action, script run, and Remote Session start.

## Installation

```bash
git clone https://github.com/mohammadsarmadian/Horizon-Management-System.git
cd Horizon-Management-System
tar -xzf horizon-monitor-web-v1.44.0.tar.gz
cd horizon-monitor-web
sudo bash install.sh
```

`install.sh` sets up Apache, MariaDB (schema in `schema.sql`), the systemd timers for the background collector and batch runner, and (optionally) a co-located MeshCentral server. See [`README.md`](README.md) for full prerequisites, upgrade instructions (`update.sh`), and configuration reference.

## License

Released under the [MIT License](LICENSE) — free to use, modify, and deploy, commercially or otherwise, with no warranty. See [`LICENSE`](LICENSE) for the full text.

---

Built and maintained by [Campus Computer Systeme GmbH](https://github.com/<your-org>). Issues and pull requests welcome.

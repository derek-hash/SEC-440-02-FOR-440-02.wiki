<html>
<body>
<!--StartFragment--><html><head></head><body>&lt;div align="center"&gt;
<h1>🏰 Preparing the Kingdom</h1>
<h3>FORSEC-440 — Threat Simulation and Hunting | Lab 1</h3>
<p><img src="https://img.shields.io/badge/Status-In%20Progress-yellow?style=for-the-badge" alt="Status">
<img src="https://img.shields.io/badge/Sysmon-Deployed-success?style=for-the-badge&amp;logo=windows" alt="Sysmon">
<img src="https://img.shields.io/badge/Velociraptor-Server%20Online-success?style=for-the-badge" alt="Velociraptor">
<img src="https://img.shields.io/badge/Agents-Troubleshooting-orange?style=for-the-badge" alt="Agents"></p>
<p><strong>Author:</strong> Derek Aquino · <strong>Class:</strong> FA26 · <strong>Environment:</strong> GOAD (Game of Active Directory)</p>
&lt;/div&gt;
<hr>
<h2>📖 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#%EF%B8%8F-environment-overview">🗺️ Environment Overview</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-1--vm-access-verification">✅ Part 1 — VM Access Verification</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#%EF%B8%8F-part-2--sysmon-deployment">🛰️ Part 2 — Sysmon Deployment</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-3--velociraptor-server">🦖 Part 3 — Velociraptor Server</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-4--agent-deployment">🤖 Part 4 — Agent Deployment</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-command-cheat-sheet">🧰 Command Cheat Sheet</a></li>
<li><a href="https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-gotchas--lessons-learned">🐛 Gotchas &amp; Lessons Learned</a></li>
</ul>
<hr>
<h2>🗺️ Environment Overview</h2>

Node | Role | Hostname | IP Address | OS
-- | -- | -- | -- | --
df-1 / DC01 | Domain Controller | KINGSLANDING | 10.3.10.179 | Server 2022
df-1 / DC02 | Domain Controller | WINTERFELL | 10.2.10.11 | Server 2019
df-2 / DC03 | Domain Controller | MEEREEN | 10.2.10.12 | Server 2016
df-1 / SRV02 | Member Server | CASTELBLACK | 10.3.10.110 | Server 2022
df-2 / SRV03 | Member Server | BRAAVOS | 10.2.10.23 | Server 2019
df-1 / Win11 | Client | DESKTOP-VOERISD | 10.2.10.227 | Windows 11
df-2 / Router | Gateway | GOAD-router | — | Debian 11
df-3 / Ubuntu | Velociraptor Server | ubuntu | 10.2.10.137 | Ubuntu
df-4 / Kali | Threat Actor | GOAD-kali | 10.2.10.193 | Kali Linux


<hr>
&lt;div align="center"&gt;
<p><em>Lab journal — FORSEC-440, Fall 2026</em></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html><div align="center">

# 🏰 Preparing the Kingdom
### FORSEC-440 — Threat Simulation and Hunting | Lab 1

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow?style=for-the-badge)
![Sysmon](https://img.shields.io/badge/Sysmon-Deployed-success?style=for-the-badge&logo=windows)
![Velociraptor](https://img.shields.io/badge/Velociraptor-Server%20Online-success?style=for-the-badge)
![Agents](https://img.shields.io/badge/Agents-Troubleshooting-orange?style=for-the-badge)

**Author:** Derek Aquino · **Class:** FA26 · **Environment:** GOAD (Game of Active Directory)

</div>

---

## 📖 Table of Contents

- [[🗺️ Environment Overview](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#%EF%B8%8F-environment-overview)](#️-environment-overview)
- [[✅ Part 1 — VM Access Verification](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-1--vm-access-verification)](#-part-1--vm-access-verification)
- [[🛰️ Part 2 — Sysmon Deployment](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#%EF%B8%8F-part-2--sysmon-deployment)](#️-part-2--sysmon-deployment)
- [[🦖 Part 3 — Velociraptor Server](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-3--velociraptor-server)](#-part-3--velociraptor-server)
- [[🤖 Part 4 — Agent Deployment](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-part-4--agent-deployment)](#-part-4--agent-deployment)
- [[🧰 Command Cheat Sheet](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-command-cheat-sheet)](#-command-cheat-sheet)
- [[🐛 Gotchas & Lessons Learned](https://claude.ai/chat/1bd620fe-22f2-4f7c-b267-9a416e206fdc#-gotchas--lessons-learned)](#-gotchas--lessons-learned)

---

## 🗺️ Environment Overview

| Node | Role | Hostname | IP Address | OS |
|---|---|---|---|---|
| df-1 / DC01 | Domain Controller | `KINGSLANDING` | `10.3.10.179` | Server 2022 |
| df-1 / DC02 | Domain Controller | `WINTERFELL` | `10.2.10.11` | Server 2019 |
| df-2 / DC03 | Domain Controller | `MEEREEN` | `10.2.10.12` | Server 2016 |
| df-1 / SRV02 | Member Server | `CASTELBLACK` | `10.3.10.110` | Server 2022 |
| df-2 / SRV03 | Member Server | `BRAAVOS` | `10.2.10.23` | Server 2019 |
| df-1 / Win11 | Client | `DESKTOP-VOERISD` | `10.2.10.227` | Windows 11 |
| df-2 / Router | Gateway | `GOAD-router` | — | Debian 11 |
| df-3 / Ubuntu | **Velociraptor Server** | `ubuntu` | `10.2.10.137` | Ubuntu |
| df-4 / Kali | Threat Actor | `GOAD-kali` | `10.2.10.193` | Kali Linux |

> 🔑 Note to future self: never found the router's login creds. Didn't need to touch it, so — not a problem, just an open loop.

---

## ✅ Part 1 — VM Access Verification

<details>
<summary><strong>Click to expand — what was verified</strong></summary>

- [x] Logged into Proxmox, confirmed all 5 GOAD node groups (df-1 → df-5) online
- [x] Verified Windows 11 client access — `whoami` → `desktop-voerisd\user1`
- [x] Verified Kali access — confirmed `ifconfig` output, on-net at `10.2.10.193`
- [x] Verified Ubuntu access — confirmed `ifconfig` output, on-net at `10.2.10.137`
- [x] Verified all Domain Controllers (DC01, DC02, DC03) and member servers (SRV02, SRV03) via console info screens

**Deliverable #1: ✔️ Complete**

</details>

---

## 🛰️ Part 2 — Sysmon Deployment

<details open>
<summary><strong>Install steps (per Windows VM)</strong></summary>

```powershell
# Force TLS 1.2 — Sysinternals' site rejects older default protocols
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

mkdir C:\Tools\Sysmon
cd C:\Tools\Sysmon

Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive -Path "Sysmon.zip" -DestinationPath "."

# Correct config URL (the lab doc had a typo'd domain — use raw.githubusercontent.com)
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "sysmonconfig.xml"

# Install
.\Sysmon64.exe -accepteula -i sysmonconfig.xml

# Verify service (NOT `-c`, which dumps 1000s of lines of the MITRE ruleset)
Get-Service Sysmon64
```

</details>

<details>
<summary>🔧 <strong>Troubleshooting — SSL/TLS error on download</strong></summary>

**Error:**
```
Invoke-WebRequest : The request was aborted: Could not create SSL/TLS secure channel.
```

**Cause:** Older Windows Server builds default to an outdated `.NET` security protocol that doesn't include TLS 1.2 — and Sysinternals' download site requires it, so the handshake gets rejected before the file transfer even starts.

**Fix:** run this one-liner *before* any `Invoke-WebRequest` call in the session (it only lasts for that PowerShell session, so re-run it if you open a new window):

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
```

**Full corrected command block:**

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
mkdir C:\Tools\Sysmon
cd C:\Tools\Sysmon
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "Sysmon.zip"
Expand-Archive -Path "Sysmon.zip" -DestinationPath "."
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml" -OutFile "sysmonconfig.xml"
```

</details>

<details>
<summary><strong>Generating & verifying log activity</strong></summary>

```powershell
notepad.exe
ping goog.com
```

Then check: `Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`

Confirmed working on:

| VM | Events Logged | Sample Rule Hit |
|---|---|---|
| Win11 | 367 | `T1571` — Non-Standard Port |
| SRV03 (Braavos) | 397 | `T1574.010` — Services File Permissions Weakness |
| DC03 (Meereen) | 288 | `T1055.001` — DLL Injection |
| DC02 (Winterfell) | 745 | `T1055` — Process Injection |
| DC01, SRV02 | ✔️ | Service confirmed running |

**Deliverable #2: ✔️ Complete**

</details>

---

## 🦖 Part 3 — Velociraptor Server

<details open>
<summary><strong>Install & configure (Ubuntu VM)</strong></summary>

```bash
cd /opt/velociraptor
wget https://github.com/Velocidex/velociraptor/releases/download/v0.77.2/velociraptor-v0.77.2-linux-amd64 -O velociraptor
chmod +x velociraptor

# Interactive config generation
sudo ./velociraptor config generate -i

# Start server (foreground — use tmux!)
tmux new -s velociraptor
./velociraptor frontend --config server.config.yaml
# Ctrl+B, D to detach
```

</details>

<details>
<summary>⚠️ <strong>The debugging saga (click to expand — worth re-reading before the next lab)</strong></summary>

This part took **way** longer than it should have. Chain of issues, in order:

1. **Blanket `sed` mistake** — ran a `sed` to rebind `127.0.0.1 → real IP` across the *whole* config file. This is wrong. Only the `GUI:` section should point to the real IP — the `API:` section is supposed to stay on `127.0.0.1` (it's an internal loopback-only connection between the GUI and API processes on the same box).
   - **Fix:** `API: bind_address` → back to `127.0.0.1`. `GUI: bind_address` → real IP. `Frontend: bind_address` (`0.0.0.0`) → untouched, that one's meant to be open for client agents.

2. **Stale tmux sessions** — killed my SSH terminal without realizing it killed the whole tmux server, meaning the Velociraptor process died silently while the browser kept showing a cached (broken) page. Lesson: always verify with `ps aux | grep velociraptor` AND `sudo ss -tlnp`, don't trust "it looks the same as before."

3. **No admin GUI user set on first config pass** — had to add one manually:
   ```bash
   ./velociraptor --config server.config.yaml user add admin --role administrator
   ```
   ⚠️ CLI changes to users **do not take effect until the frontend process is restarted.**

4. **Cobra CLI syntax** — this version uses `--config`, not `-config` (single dash throws `unexpected` errors).

</details>

**Deliverable #3: ✔️ Complete** — logged in as `admin <root>`, dashboard live at `https://10.2.10.137:8889`

---

## 🤖 Part 4 — Agent Deployment

<details open>
<summary><strong>Status: 🚧 Troubleshooting — clients not checking in yet</strong></summary>

**What was done:**
- Built Windows client MSI via GUI → **Build Windows client MSI** wizard (skip artifact selection, skip params, Launch)
- No SSH server on Windows boxes, so `scp` wasn't an option
- **Workaround:** ran a quick Python HTTP server on Ubuntu to host the MSI for browser download on each VM:
  ```bash
  cd /home/champuser/Downloads
  python3 -m http.server 8080
  ```
- Downloaded + installed MSI on all 6 Windows VMs via `msiexec`

**Root cause found (but not yet fully resolved as of last check):**
The `Frontend:` section of `server.config.yaml` had `hostname: localhost` — this value gets baked into every client's `client.config.yaml` as the `server_urls` target. Every deployed agent was trying to phone home to its own `localhost:8000` instead of the real Ubuntu server.

```bash
# The fix, server-side:
sed -i 's/hostname: localhost/hostname: 10.2.10.137/' server.config.yaml
# Then MUST restart the frontend, and MUST rebuild + redownload a fresh MSI —
# re-installing the OLD msi does nothing, since it has the old config baked in.
```

**Next steps for next session:**
- [ ] Confirm `Frontend: hostname` is `10.2.10.137` server-side
- [ ] Rebuild MSI fresh from the GUI (don't reuse an old download!)
- [ ] Reinstall clean on all 6 VMs — fully **uninstall + delete install folder** first, since MSI re-installs can silently no-op if it thinks nothing changed:
  ```powershell
  Stop-Service Velociraptor
  sc.exe delete Velociraptor
  Remove-Item -Recurse -Force "C:\Program Files\Velociraptor"
  Start-Process msiexec.exe -ArgumentList '/i C:\path\to\NEW-velo-client.msi /quiet' -Wait
  ```
- [ ] Verify `client.config.yaml` on-box shows the correct `server_urls` **before** checking the Clients page
- [ ] Confirm all 6 in Clients list, run `Generic.Client.Info` as a live test

**Deliverable #4: 🚧 Incomplete — pick up here next time**

</details>

---

## 🧰 Command Cheat Sheet

<details>
<summary><strong>Quick reference — most-used commands from this lab</strong></summary>

```bash
# --- Sysmon (Windows) ---
Get-Service Sysmon64
.\Sysmon64.exe -c | Select-Object -First 20      # short version of the huge -c dump

# --- Velociraptor server (Ubuntu) ---
ps aux | grep velociraptor
sudo ss -tlnp | grep -E '8000|8001|8889'
pkill -9 -f velociraptor
tmux new -s velociraptor
tmux attach -t velociraptor
./velociraptor frontend --config server.config.yaml     # note the DOUBLE dash

# --- Velociraptor client (Windows) ---
Get-Service Velociraptor
Get-Content "C:\Program Files\Velociraptor\client.config.yaml" | Select-String "server_urls" -Context 0,1
Test-NetConnection -ComputerName 10.2.10.137 -Port 8000

# --- Quick file hosting between VMs (no SSH needed) ---
python3 -m http.server 8080
```

</details>

---

## 🐛 Gotchas & Lessons Learned

| Issue | Root Cause | Fix |
|---|---|---|
| SSL/TLS error on `Invoke-WebRequest` | Old Windows default doesn't use TLS 1.2 | `[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12` |
| `unexpected server.config.yaml, try --help` | Single-dash flag on Cobra CLI build | Use `--config`, not `-config` |
| GUI login → `connection refused 127.0.0.1:8001` | Blanket `sed` moved the *internal* API bind address off loopback | Revert `API: bind_address` to `127.0.0.1`; only `GUI:` needs the real IP |
| "Not authorized" after `user add` | Frontend caches users in memory | Restart frontend after any `user add`/`user` CLI change |
| Agents never show up in Clients page | `Frontend: hostname: localhost` baked into every client config | Set real IP, **rebuild MSI fresh**, don't reuse old downloads |
| Terminal "hangs" after `frontend` command | Normal — no `Logging: output_directory` set = silent by design | Verify via `ps aux` / `ss -tlnp` in a second pane instead of watching for log lines |

---

<div align="center">

*Lab journal — FORSEC-440, Fall 2026*

</div>
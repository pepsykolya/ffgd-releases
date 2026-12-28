# FFGD — user manual

English · [Русский](MANUAL.ru.md)

FFGD (FreeForGem Dashboard) is a Windows app that shows and manages all your rigs running the FreeForGem (FFG) miner — HiveOS, Ubuntu and Windows. **No servers, no cloud, no accounts**: the dashboard and the rigs talk directly over their own encrypted link, and a rig lets in only your key. Mining does not depend on FFGD: close the app or lose the network and the rigs keep mining.

> Version 0.2.0-rc2 is a release candidate. Try it on one non-critical rig first.

## Contents

1. [Requirements](#1-requirements)
2. [Install and start FFGD](#2-install-and-start-ffgd)
3. [Adding rigs (workers)](#3-adding-rigs-workers)
4. [The simple path: only HiveOS and GitHub](#4-the-simple-path-only-hiveos-and-github)
5. [Using FFGD, section by section](#5-using-ffgd-section-by-section) (Telegram: §5.10, request bar: §5.11)
6. [Troubleshooting](#6-troubleshooting)
7. [Security and where data lives](#7-security-and-where-data-lives)
8. [Advanced: the ffgd-rigd rig agent and FFGD.Agent](#8-advanced)

## 1. Requirements

| Where | What |
|---|---|
| Dashboard PC | Windows 10/11 64-bit (.NET Framework 4.8 is built into Windows 10 1903+ and 11). |
| Every rig | **FFG 1.8.4 or newer** — the FFGD link is built into the miner. Nothing else to install. |
| Network | The PC must reach the rig over TCP (port **47881** by default): same LAN, a private VPN (Tailscale, ZeroTier) or a port forward on the rig's router. |

FFGD needs no HiveOS account. For HiveOS rigs you edit the flight sheet once; after that FFGD talks to the rig directly.

## 2. Install and start FFGD

1. From the **FreeForGem GitHub release** page (FFGD ships there, next to the FFG packages) download `FFGD-<version>-windows-dashboard.zip` and `SHA256SUMS.txt`.
2. **Verify the archive** before running it: in PowerShell `Get-FileHash .\FFGD-<version>-windows-dashboard.zip -Algorithm SHA256` must match the line in `SHA256SUMS.txt`.
3. Unzip anywhere (e.g. `C:\FFGD`) and run `FFGD.exe`. If Windows SmartScreen warns about an unknown publisher: "More info" → "Run anyway".
4. Language: the button at the top right (English, Русский, 中文, 한국어); the choice is remembered.
5. On the first start FFGD creates the **dashboard key** `%LocalAppData%\FFGD\link.key`. It is your passport: rigs let in only this key. Never share the file and keep a backup — without it you would have to re-pin a new key on every rig.

Later updates of FFGD come from the app itself — **Updates** (§5.7).

## 3. Adding rigs (workers)

Everything starts at the green **+ Add a rig** button. It is in three places: at the top of **Rigs & GPUs**, on the empty **Overview** («No rig selected»), and in the rig switcher (click the rig name on the Overview → **+ Add a rig…**).

### 3.0 Add a rig in a minute (farm key)

The **Add a rig** guide has a tab for each system: **HiveOS / Linux / Windows / macOS**. Each tab gives numbered steps with **Copy** buttons:

- **The current release.** FFGD reads the newest FreeForGem release from the public GitHub repo `pepsykolya/FreeForGem` (no account, 8 s timeout) and shows its version and the right file per system: `freeforgem-<version>_hiveos.tar.gz` (HiveOS Installation URL), `freeforgem-<version>-linux-x86_64.tar.gz`, `freeforgem-<version>-windows-x64.zip`. The last answer is kept in `%LocalAppData%\FFGD\ffg-release-latest.json`: without internet the guide shows that one, marked with its date; with nothing saved it shows the releases page `https://github.com/pepsykolya/FreeForGem/releases`. **Test versions** shows the newest pre-release instead, marked «TEST VERSION». If the version shown is older than **1.8.4**, a yellow note says so: `--ffgd` needs FFG 1.8.4 or newer.
- **The farm key** is never shown in the guide: the steps say `--ffgd <farm key>`, and only **Copy with the key** puts the real key into the clipboard (cleared after 60 s).
- **HiveOS**: wallet → new flight sheet (Pool: *Configure in miner*, Miner: *Custom*) → the Custom miner fields one by one: Miner name `freeforgem`, Installation URL (the link above), Hash algorithm `pearlhash` (or `----`), Wallet and worker template `%WAL%.%WORKER_NAME%`, Pool URL (your pool), Pass empty, **Extra config arguments `--ffgd <farm key>`** → Apply. Already mining FFG 1.8.4+ on HiveOS: only add `--ffgd …` to Extra config arguments.
- **Linux**: `wget` + `tar xzf` + `cd`, then `./freeforgem --pool … --wallet … --worker rig1 --ffgd <farm key>`; for autostart a ready systemd unit (`/etc/systemd/system/freeforgem.service`, `chmod 600` because it holds the key) and `systemctl enable --now freeforgem`; with ufw `sudo ufw allow 47881`.
- **Windows**: download the zip, extract to `C:\` (→ `C:\freeforgem`), in your `start-….bat` set your `WALLET` and replace `set "EXTRA="` with `set "EXTRA=--ffgd <farm key>"`. **Firewall**: when Windows asks about `freeforgem.exe`, press **Allow** (private networks). If the prompt is closed or not answered, Windows silently creates *block* rules — the rig mines, but FFGD cannot reach it. The guide gives the lines for an administrator Command Prompt (the first removes old rules, since a block beats an allow):
  ```
  netsh advfirewall firewall delete rule name=all program="C:\freeforgem\freeforgem.exe"
  netsh advfirewall firewall add rule name="FreeForGem FFGD TCP" dir=in action=allow protocol=TCP localport=47881 program="C:\freeforgem\freeforgem.exe"
  netsh advfirewall firewall add rule name="FreeForGem FFGD UDP" dir=in action=allow protocol=UDP localport=47881 program="C:\freeforgem\freeforgem.exe"
  ```
  Autostart: a shortcut to the `.bat` in `shell:startup`, or `schtasks /create /tn "FreeForGem" /tr "C:\freeforgem\start.bat" /sc onlogon /rl highest /f`.
- **macOS**: there is no FFG for Mac — FFG's GPU mining needs NVIDIA CUDA, which macOS lacks. FFGD is Windows-only for now: manage the rigs from a Windows PC. A CPU-miner package for Mac is planned.

**Check the connection**: after starting the miner press it; FFGD shows «Waiting for the rig…» and, when the rig adds itself (LAN beacon, farm PEX or the DHT), «Rig myrig5 found and added» with **Open** — it opens on the Overview like a pick in the rig switcher. After 3 minutes without a rig it lists what to check: the key is not in the miner's arguments (or FFG is older than 1.8.4); the firewall (on the rig, and UDP 47893 for FFGD on this PC); the rig is on another network — it appears through the DHT within up to 6 hours (or through the farm node once there is one); **Search the internet now** runs that search at once. **Add by address** (at the bottom of the guide) is the manual way, §3.1–3.3.

In short:

1. **+ Add a rig** → your system's tab → follow the steps; **Copy with the key** for the `--ffgd …` line (or **Settings → Farm key → Copy**: one line `--ffgd ffgd1…`, 90 characters, the same for all your rigs).
2. Start the miner.
3. Within a minute, on the same network, the rig appears in **Rigs** by itself, named after its worker, with the notice «New rig: myrig5 added» (**Remove** if it is not yours). No address, no key to compare.

The rig listens on TCP 47881 (change with `--ffgd-listen`), pins your dashboard key and announces itself on the LAN with a proof that it was started with YOUR farm key — the key itself never travels on the network. Different networks (VPN, internet): add the rig by address (§3.1–3.3) until internet discovery (stage 3) arrives. The old way (`--ffgd-listen … --ffgd-peer …`) keeps working. Rigs with the same farm key tell each other their addresses (hourly, in memory only). If you want the rig's router to open the port for access from the internet, add `--ffgd-upnp` (HiveOS agent: `upnp = on`) — off by default. **Rigs on other networks**: a rig reachable from outside (router port mapping or a public address) leaves an encrypted record in the public BitTorrent DHT under an address only farm-key holders know; FFGD reads it every 6 hours and adds such a rig by itself — but only after connecting to it and the rig answering with its key. HiveOS agents are never added this way. Turn it off: `--ffgd-no-dht` (HiveOS agent: `dht = off`).

**What is added by itself**: only a rig that beacons FROM a private/LAN/VPN address it lists itself, at most 8 per 10 minutes and at most 64 waiting for your OK (the rest waits in "found in the network"). All of them come in ONE notice («New rigs: 3 — myrig5, myrig7, rig08», **OK** / **Remove all**). An ffgd-rigd agent is attached by itself only to a rig that was itself added by the farm key, from the same address; anything else asks you. A rig you remove (notice or **Remove**) is not added again by itself; "found in the network" → **Add by itself again** undoes that.

**If the farm key leaks** — others can make rigs appear in your list (you see the notice and can remove them), but they can never control or read your rigs and never take over an agent of a rig you added by hand: that still needs your dashboard's private key (`link.key`). The clipboard is cleared 60 s after **Copy** (Windows clipboard history may keep a copy). `link.key` and `farm.secret` are readable by your Windows user only. On HiveOS / Linux prefer `ffgd = …` in `rigd.conf` over `--ffgd` on the command line (the process list shows arguments). **Settings → Farm key → Change the key…** makes a new one: rigs already added keep working; give the new line to new rigs. The farm secret is stored in `farm.secret` next to `link.key` and is never logged.

### 3.1 HiveOS rig

1. In FFGD: **+ Add a rig** → **Add by address** at the bottom → **Copy** next to the line. You get a line like
   ```
   --ffgd-listen 0.0.0.0:47881 --ffgd-peer 8B3CD0D3…AB5F29
   ```
2. In HiveOS open the rig's FFG flight sheet (or create one, see `HIVEOS.md` in the FFG release):
   - Miner: **Custom** → **Setup Miner Config**;
   - **Installation URL** — the `freeforgem-<version>_hiveos.tar.gz` link of **FFG 1.8.4 or newer**;
   - **Extra config arguments** — append the copied line after a space, keep everything already there;
   - **Apply changes** → **Update** the flight sheet → apply it to the rig.
3. HiveOS restarts the miner. On the first start the rig creates its own link key (`/hive-config/freeforgem/ffgd-link.key`) and listens on port 47881.
4. Back in the wizard: **Name** (anything), **Rig IP** (LAN IP from the HiveOS worker page, or the VPN IP), port `47881` → **Save rig**.
5. Select it in the rig list and press **Connect**. Within seconds the status turns ONLINE with hashrate, GPUs and the terminal.

### 3.2 Windows rig

1. Copy the same line: **+ Add a rig** → **Add by address** → **Copy**.
2. Open your `start-….bat` of FFG 1.8.4+ and append the line to the end of the miner command (after pool, wallet, etc.).
3. Allow the link in Windows Firewall (once, as administrator; TCP **and** UDP — FFG 1.8.4-rc5+ also listens on UDP for QUIC). Without these rules Windows asks on the rig the first time and, while nobody answers, blocks the miner completely:
   ```
   netsh advfirewall firewall add rule name="FFG link TCP" dir=in action=allow protocol=TCP localport=47881 program="C:\FFG\freeforgem\freeforgem.exe"
   netsh advfirewall firewall add rule name="FFG link UDP" dir=in action=allow protocol=UDP localport=47881 program="C:\FFG\freeforgem\freeforgem.exe"
   ```
   (`program=` = the path of your `freeforgem.exe`; an update from FFGD keeps that path.) If the link went silent right after an update, look at the rig: click **Allow** in Windows' firewall question.
4. Start the `.bat` as usual. FFG's `start.ps1` restarts the miner by itself after FFGD applies settings.
5. In the wizard: name, rig IP, port 47881 → **Save rig** → **Connect**.

### 3.3 How the PC reaches the rig

- **Same network** (home, farm): the rig's LAN IP, e.g. `192.168.1.50`.
- **Different places**: install Tailscale or ZeroTier on the PC and the rigs and use the rig's VPN IP. No ports need to be opened.
- **Port forward** of TCP 47881 on the rig's router also works: the link is encrypted and accepts only your key, but an open port is visible from the internet — prefer a VPN.

### 3.4 Many rigs

Repeat §3.1/§3.2 per rig — the dashboard key is the same. Rigs sharing one HiveOS flight sheet need the line only once: every rig of that sheet comes up, you just save their IPs in FFGD.

### 3.5 Routes: auto or a pinned address

> **New in this version:** rigs you saved earlier are switched to **Auto** automatically (their address stays as the first choice). If a rig must be reached only through the address you typed, select it in **Rigs** → **Pin address…**.

A rig often has several addresses (LAN, Tailscale/ZeroTier, a port forward). FFGD finds them by itself and uses the fastest one that works:

- **Auto** (default): the rig tells FFGD its addresses in a record signed with its key (only over the encrypted link), and announces itself on the local network. FFGD tries them (a short connect + handshake, at most 3 at once: at start, after a failure and every 12 minutes) and sends every request over the fastest working one. If a route fails before a request is sent, the next one is used; a request already sent is **never sent again** over another route. Every address must answer with the pinned rig key — an address that answers with another key is simply not used.
- **Pinned**: exactly the address you set, nothing else is tried (the old behaviour). In **Rigs** select the rig → **Pin address…** (prefilled with the address in use); **Route: auto** switches back. "Manage rig" has the same button for the ffgd-rigd agent.

The **Route** column shows `address · RTT · auto/pinned · alternatives`. Working addresses FFGD learned are saved in `rigs.json` (only when they change, at most every 5 minutes).

**Found in the network, not added**: a rig on your LAN started with your dashboard key but not yet saved in FFGD appears above the table. **Add the found rig…** shows its key — compare it with the key the rig prints at start (miner log `ffgd: secure dashboard link on …, rig key …`), tick the box, and the rig is saved with that key pinned. An announcement alone is never trusted.

**Rigs of other farms** appear in their own list "Rigs of other farms on the network (not yours, not trusted)" — never mixed with yours. **Request management…** sends their owner a signed request (your name, the role you ask for, a message up to 200 bytes). Nothing is granted until the owner approves it; FFGD checks for the answer every 2 minutes while «Rigs» is open; an approval is accepted only from the owner of the farm the rig announced, and FFGD then asks you (owner fingerprint and rig key shown) before adding the rig. As an owner you see requests to your rigs under "Access requests to your rigs": **Approve…** shows the requester's full key (compare it with what the person tells you) and lets you pick the role (viewer by default) for that rig; if the person is already a member, the window shows their role and rigs now and after, and you choose whether to keep their role or give the new one on all their rigs; **Reject** refuses. A rig keeps requests only in memory (at most 16, 24 h) and only if it accepts team members. If you are a member of several farms, each rig receives only the certificate of its own owner (FFGD learns the owner from the rig itself); your own rigs receive none. Details: `docs/TEAM.md`.

**Windows Firewall**: to receive LAN announcements FFGD listens on **UDP 47893** while it runs (it never answers). Windows asks once whether FFGD may communicate on private networks — allow *private* only. Or add the rule yourself (as administrator):
```
netsh advfirewall firewall add rule name="FFGD LAN discovery" dir=in action=allow protocol=UDP localport=47893 profile=private program="%LocalAppData%\FFGD\FFGD.exe"
```
(adjust `program=` to where FFGD.exe is). Without the rule everything else works; only LAN discovery is missing.

**Rig side**: announcements go out only from private (LAN) addresses, one ~350-byte packet every 60–80 seconds (never more often than once a minute, even when addresses change); a rig on a public address announces nothing. Turn it off with `--no-beacon` (ffgd-link serve), `beacon=off` in `rigd.conf` (ffgd-rigd), or the miner's corresponding option. `--advertise HOST[:PORT]` adds an address the rig cannot see itself (a router port forward, a DNS name). Ports: link 47881/47884, ffgd-rigd 47891 (TCP), announcements 47893 (UDP).

## 4. The simple path: only HiveOS and GitHub

No agents, no servers, no scripts of your own. You have a HiveOS account with rigs and the GitHub release page.

```
 GitHub (release page)                 Windows PC                         HiveOS (web)                    Rig
 ─────────────────────                 ──────────                         ────────────                    ───
 1. FFGD-…-dashboard.zip ───────────▶  2. check SHA-256, unzip,
    + SHA256SUMS.txt                      run FFGD.exe
                                       3. Rigs & GPUs → Add a rig…
                                          → "Copy" the line
                                            --ffgd-listen … --ffgd-peer <key>
 4. link freeforgem-…_hiveos.tar.gz ────────────────────────────────▶  5. flight sheet:
    (FFG 1.8.4+)                                                          Custom miner freeforgem,
                                                                          Installation URL = link,
                                                                          Extra config += the line
                                                                       6. Apply ───────────────────▶  7. miner restarts,
                                                                                                         link listens
                                                                                                         on 47881
                                       8. wizard: name + rig IP
                                          → Save → Connect ◀─────────── encrypted link ─────────────── rig
                                       9. FFGD shows hashrate, GPUs,
                                          terminal; "Miner settings"
                                          change parameters with
                                          automatic rollback
```

Worth knowing:

- **HiveOS is needed once** — to add two arguments to the flight sheet. After that FFGD works with the rig directly, even when HiveOS is unreachable.
- **Settings applied from FFGD** (pool, worker, clocks, temperature limit…) are stored on the rig and used on every miner restart. If you later **change the flight sheet in HiveOS**, the rig treats it as the owner's decision: FFGD settings are dropped and the flight sheet rules again. FFGD's "Reset to .bat / flight sheet" does the same by hand.
- **Updating FFG**: from FFGD's Updates section (§5.7), or the usual way — the new release link in the HiveOS flight sheet (keep the `--ffgd-…` line).

## 5. Using FFGD, section by section

### One window or separate windows (Settings)

**Settings** at the bottom of the section list holds the language and **"How sections open"**. The choice is stored in `%LocalAppData%\FFGD\settings.json`. It applies right away to sections opened after the change; no restart needed.

- **In one window (default)**: the buttons on the left switch the main window's content, and the current section is highlighted. **Overview** is the rig dashboard; **Terminal** is the terminal at full height. Rigs, Wallets, Updates, Team and Miner settings open as pages and stay alive while you look at another section. Each open **"Manage rig"** page is a line under the buttons (rig name, ✕ to close). Closing a page while an upload or update runs only hides it: the work goes on, and "Rigs" / "Updates" say "working" / "running". "Manage rig…" for the same rig brings the same page back.
- **In separate windows**: as in earlier versions, each section in its own window. **Overview** brings the main window to the front. **Terminal** moves the live terminal into a window of its own; closing that window puts the terminal back on the dashboard.

### 5.1 Overview

The connected rig: hashrate, power, **efficiency per watt** (TH/W, MH/W…), accepted/rejected shares with trends; worker, uptime, hardware; GPU table (model, hashrate, temperature, fan, power, clocks, efficiency); the live miner terminal.

Status: **ONLINE**, **STALE** (the rig has not answered for a while — last data shown), **DEGRADED** (with the reason). On a slow link FFGD polls less often and says "slow link: refresh every N s".

### 5.2 Rigs & GPUs — farm overview

All saved rigs at once: status, miner, coin, hashrate, GPUs, power, efficiency, max temperature, shares, uptime, latency, and farm totals. Buttons: **Add a rig…**, **Connect** (open the rig in the main window; or double-click), **Manage rig…** (only for rigs running the ffgd-rigd agent, §8), **Remove**.

### 5.3 Terminal

The live miner output with colours: pause scrolling without stopping the stream, copy, clear view. There is no input — it is not a remote shell.

### 5.4 Miner settings

Changes the parameters the miner itself declares: pool, wallet, worker, temperature limit, core/memory clock locks, auto-uv, extra arguments.

1. Edit fields → **Apply**.
2. The rig restarts the miner with the new parameters and **waits up to 90 seconds for hashrate**. Hashrate → "confirmed". None → the rig **rolls back by itself**. The window shows the real result from the rig.
3. **Reset to .bat / flight sheet** returns to the owner's original settings.

An empty optional field removes that parameter. The NEB/Ting coin and `--split` cannot be changed from FFGD. Every apply restarts the miner — about 20–40 seconds without hashing.

### 5.5 Wallets

Your wallet book (name, coin, address or pool login, pool). Pearl/NEB/CMFD addresses are checked including the checksum.

- **Where used** — which wallet each rig mines to (rigs report it masked, `prl1pc…8ufg`); unknown ones can be imported.
- **Assign to rigs** — shows "old → new" per rig, asks for confirmation and applies like Miner settings, with the real result per rig. Editing a book entry **never changes rigs by itself** — rigs are marked "≠ differs" until you assign again.
- **Balances** (Kryptex, LuckyPool) are off by default and enabled per wallet: the address is sent to that pool.
- **HiveOS rigs**: the wallet can be changed from FFGD, but only after a warning and a separate checkbox — the HiveOS flight sheet puts its own wallet back the next time it is applied. The durable HiveOS way is to change the wallet in the flight sheet.

### 5.6 Team

Shared farm management without shared passwords.

| Role | Can |
|---|---|
| Viewer | see rigs, settings (wallets masked), telemetry, terminal |
| Operator | + restart the miner and return it to the owner's settings |
| Manager | + change miner settings and overclocking, update the miner |
| Wallet manager (1.8.8) | + pool and wallet on the chosen rigs (for a trusted bot that switches coins); still no team, Telegram or dashboard updates |
| Owner (you) | + wallets and pools, team members |

1. Owner: **Team → Create invite…** — role, scope (whole farm or chosen rigs), validity → **Sign invite** → give the code to the member.
2. Member: **Team → Farms I joined → Join a farm (paste invite)…** — FFGD shows the rights granted → **Copy join request** and send it to the owner.
3. Owner: **Accept join request…** → **Copy certificate** and send it back; the member does **Import certificate…**.
4. Revoking: **Revoke** → **Push revocations to rigs** — the next request of the revoked member is refused. **Check rigs** shows whether a rig supports members.

**The rig itself enforces the rights** on every request. Needs FFG with team support (1.8.4-rc3+); on the older link a rig admits only the owner, and the window says so.

### 5.7 Updates

- **Sources…** — a folder, a file or the HTTPS address of a release manifest; channel stable or beta. With no source FFGD downloads nothing.
- Every package is **signed with the release key**; FFGD checks the signature, size and SHA-256 **before** installing.
- **FFGD**: **Install** → the new version is installed side by side and FFGD restarts. If the new version does not open its window within 60 seconds, the previous one comes back automatically. **Roll back** by hand at any time.
- **FFG on rigs**: tick rigs → **Update selected (canary first)**. The first ticked rig is the canary: the others update only after it confirms. Each rig checks for hashrate within 90 seconds, otherwise it restores the previous version.
- On HiveOS an update made from FFGD lasts until the flight sheet is applied again; the durable HiveOS way is the new release link in the flight sheet.
- **You never pick a file.** Each rig tells FFGD what it runs on (system, NVIDIA driver); FFGD takes the build of the release that fits that rig. If no build fits, nothing is sent and the rig shows **not suitable** with one plain sentence, e.g. *This version does not fit the rig: it needs a newer system (glibc 2.39, the rig has 2.35). The rig stays on its current version.* Such rigs are skipped in **Update selected**. Before switching, the rig also starts the new version once with `--version`; if it cannot start there, nothing is installed.
- **Update over the local network (0.4.2 / FFG 1.8.9).** FFGD groups rigs that sit in one LAN. In each group ONE rig (the one with the best link) gets the package from this PC and, once it has confirmed hashrate, the other rigs of the group fetch the same package from it over the LAN: the internet and this PC's uplink carry it once per group, not once per rig. Nothing is trusted on the way: every rig checks the manifest signature, the size and the SHA-256 itself, so a neighbour cannot hand over anything else. If the neighbour is not reachable the rig falls back to the normal upload from this PC. The update history says for each rig which way it went.
- **A batch does not stop on one bad rig.** A rig that rolled back with «no connection to the pool», went away or made no progress for 15 minutes is listed at the end («Did not finish: …»); the other rigs go on. A rig that disappears mid-upload is waited for and the upload resumes where it stopped.
- **«Reinstall…»** (same version again) fetches and verifies the release manifest once more before it asks.
- **CPU miner (the ffg-cpu package)**: with no address of your own in **Sources… → CPU miner**, FFGD looks for it by itself — first the mirrors of a signed mirror list, then `https://direct.kasplay.online/ffg-cpu/`, then GitHub `cocicka123/cpu-miner-addon` (release `ffg-cpu`). If one address does not answer or gives a bad file, the next one is used; the line in Updates says which was skipped and why. The signature, size and SHA-256 are checked whatever the address.

### 5.8 Tray

The FFGD tray icon shows the connected rig's state in its tooltip.

### 5.9 AI-agent control: managing rigs from AI agents and scripts

**Run `ffgd-link` from your own copy, not from FFGD's `app-rc` folder.** An FFGD update (`FFGD.exe --update-from <folder>`) replaces that folder and refuses while a program that FFGD did not start still runs from it (`ffgd-link busy: PID ...`). Copy `ffgd-link.exe` somewhere of your own and run it from there. `FFGD.exe --update-from` may be started from `app-rc` itself: it hands over to a copy of itself and exits at once (prints `{"started":true,"result_file":...}`); the outcome (`result`, `exit_code`) is the `--result` file, which is deleted at the start so that a stale one is never read.

**What it is.** Everything FFGD does to a rig's miner settings (switch algorithm / coin, pool, wallet, clocks, power) is an open, small HTTP API behind the Secure Channel: `GET /ffgd/v1/capabilities`, `GET /ffgd/v1/config`, `POST /ffgd/v1/apply`, `GET /ffgd/v1/apply/<id>`. `ffgd-link` wraps it in four commands, so an AI agent (Claude Code, a scripted bot, any tool that can run a command) can change a rig **without HiveOS, without SSH, and without hand-written JSON**. Every command prints one JSON document; **parse the last line of stdout** (route diagnostics may be printed above it).

| Command | Does |
|---|---|
| `ffgd-link capabilities` | what this miner can change (algorithms, keys, ranges) |
| `ffgd-link config` | current settings and their **fingerprint** (wallets masked) |
| `ffgd-link apply --set algo=neb --set pool=… [--wait 150]` | fetches config and fingerprint, builds the request, sends it, polls until **confirmed** or **rolled-back**; exit code 0 confirmed, 2 refused or rolled back, 3 still pending, 1 error |
| `ffgd-link access-request --role manager|wallet-manager` | headless request for rights (below) |
| `ffgd-link rigs export` | the owner's saved rigs as JSON for a bot: name, **full rig key**, remote (never the farm key, secret or certificates) |

Common flags: `--identity FILE` (the agent's own key, created on first use), `--remote HOST:PORT` or `--remote signal`, `--expect-peer <the rig's full 64-hex key>` (see §3.0: it is printed in the miner log, `ffgd: secure dashboard link on …, rig key <64 hex>`), and for `--remote signal` also `--farm-secret-file FILE`. `--set key=value` takes the kind from the rig (`key:kind=value` to force it).

**Security model.**
- **Rights are a certificate, not a password.** The agent has its own key; the Owner approves it once in FFGD (§5.6) as **Manager**, scoped to chosen rigs (or the farm), with an expiry. The rig itself checks the certificate on every request. **Revoke** → **Push revocations to rigs** cuts the agent off at its next request.
- **Keys stay local.** The agent's key (`link.key`), the farm key and the farm secret never leave the machine that holds them and are never sent to a model; give the agent *commands*, not those files. A **Manager** cannot see wallets in clear and **cannot change pool or wallet**: the rig refuses it with `needs: edit-wallets`. For a bot that must switch coins, approve it as **Wallet manager** (`--role wallet-manager`): a Manager plus pool and wallet, and nothing of the Owner's team rights; it is scoped to the rigs you choose and revocable like any member.
- **The rig verifies every change.** The request carries the fingerprint of the config it was made against (a stale one is refused: nobody overwrites a change they did not see), a validity window and a one-time id (a replay is refused). Values are checked against the miner's own capabilities (type, range, allowed keys).
- **Automatic rollback in 90 s.** After an apply the rig restarts the miner and waits for hashrate. None within 90 s (or more than two starts without confirmation) and the rig **returns to the previous settings by itself**, whatever the agent does or whether the link is up.

**What an agent can change, by role.** Every `apply` is checked twice: by the rig's role check (below) and against the miner's own value ranges (`ffgd-link capabilities` lists them). A value outside its range is refused with `rejected` and nothing restarts (example: `temp-limit` below 50).

| Role | May change |
|---|---|
| **Wallet manager** (or the Owner) | everything that decides **where the hashes are paid**: `pool`, `wallet`, the pool `password` (some pools take a payout address there), all of NEB's second coin (`alt-pool`, `alt-wallet`, `alt-worker`, `alt-password`, `alt-args`), and any `extra-args` that mention a pool, wallet, `--user`, `--pass`, `--login` or `--alt-*`. The rig refuses these to a plain Manager with `403 needs: edit-wallets` |
| **Manager** | everything else the miner declares, **including the coin key `algo`** (a coin switched without its pool and wallet simply does not mine and the rig rolls it back in 90 s), notably the overclock and safety keys: `lock-cclock`, `lock-mclock`, `moffset`, `table-mclock`, `pl`, `auto-uv`, `uv-offset`, `uv-min`, `uv-max`, `auto-lock`, `temp-limit`, `temp-stop`; also `worker`, `devices`, `idle`, `extra-args` |
| Operator, Viewer | nothing (read only, or restart / reset to the owner's settings) |

`extra-args` (Manager) is free text with three limits, so it cannot be used to get around the wallet rule: no flag that has its own key (`--pool`, `--wallet`, `--algo` / `--coin`, `--lock-cclock` … are changed through that key, not here); no agent-owned flags (`--ffgd-*`, `--api-port`, `--api-bind`, `--ui`); no quotes. Per-GPU keys take a comma list in PCI order (`--set lock-cclock=1500,1500,1205`). An empty value removes an optional key (the miner's default applies).

Example, a Manager tuning clocks and power: `ffgd-link apply … --set lock-cclock=1500 --set pl=200 --wait 150`. Every apply restarts the miner, and **the rig confirms it only at the first hashrate within 90 s; otherwise it rolls the settings back by itself.** A confirmed change stays until the flight sheet / `.bat` arguments change or the owner presses Reset.

**Example: switch a rig between NEB and Pearl.**
1. Once: the agent asks for rights. `ffgd-link access-request --identity agent.key --remote signal --farm-secret-file farm.secret --expect-peer <rig key> --role manager --name my-bot --wait 600`. The Owner opens FFGD → Rigs → access requests → **Approve** (role Manager, or Wallet manager when the bot must change pool and wallet; scope this rig; validity). The agent's command stores the certificate in `team-certs` next to `agent.key` and prints `{"state":"approved",…}`.
2. Look: `ffgd-link config …` → `algo` is `pearl`, fingerprint `a1b2…`.
3. Switch: `ffgd-link apply … --set algo=neb --wait 150`. Prints `{"status":"confirmed",…}` (exit 0) once the rig hashes with the new algorithm, or `{"status":"rolled-back","reason":"health check timeout (no hashrate)",…}` (exit 2) after the automatic return.
4. If the target coin needs another pool or wallet (e.g. `prl1•••` ↔ `neb1•••`), approve the bot as **Wallet manager** and send them together in one apply: `ffgd-link apply … --set algo=neb --set pool=stratum+tcp://… --set wallet=neb1••• `. A plain Manager gets `403 needs: edit-wallets`. Ready-made coin presets (one name switches algo, pool and wallet) are coming in the next release.
5. Verify, do not assume: re-read `config` after `confirmed`, and make one change at a time.

**Persistence.** A confirmed apply is saved by the rig (`ffgd-apply.json` in the miner's state directory) and **replaces the flight-sheet / .bat arguments at every start** until you press **Reset to .bat / flight sheet** (or change the flight sheet's arguments). It survives miner restarts, HiveOS agent restarts and reboots. The agent's certificate is stored on the agent's machine and keeps working until it expires or is revoked.

**Skill for AI agents.** `skills/ffgd-rig-control/` in the FFGD repository is a ready Agent Skill (SKILL.md and a README on installing it into Claude Code or any other agent) that teaches an agent exactly this workflow and its safety rules.

### 5.10 Telegram: notices and approvals

FFGD can tell you in Telegram when an access request is waiting, a rig goes offline or an apply is rolled back, and let you answer with a button. It talks to Telegram from this PC only: **nothing is delivered while FFGD is not running**. The owner key never leaves FFGD; a button press is signed here, and the bot never sees a key.

1. **Your own bot.** In Telegram write to @BotFather → `/newbot`, copy the token. Use a separate bot for FFGD: two programs polling one bot take updates from each other (Telegram error **409 Conflict**; FFGD then says so on the page and retries after 15 s, growing to 5 minutes).
2. **Settings → Telegram:** paste the token → **Save token**. The token is kept in Windows protected storage, never in a file you could send by accident.
3. **Pair:** press **Pair…**. You get `/pair CODE` (valid 10 minutes, once). Use **Copy**, then **Open bot** and send it. From then on only that chat is accepted; everyone else is ignored. **Test message** checks the way.
4. **Approvals.** A request arrives as a card with buttons: the role (a role that widens power asks one more tap; the shell role is not offered in Telegram), the validity and «keep the old role». A request already decided on the PC, or the other way round, is marked «decided elsewhere» and the buttons go.
5. **What to send** (switches), quiet hours (access requests still come through), Russian messages.
6. **Russia / blocked Bot API.** Either a VPN or an HTTP proxy (**Proxy**) on this PC, or **Bot API address**: the address of a relay that speaks the Bot API on your own network (for example a small relay in front of your existing bot, reachable only inside your VPN). Token and paths stay as in the real API. With an own address the page shows «via the relay <address>» instead of the VPN and 409 hints. Leave the field empty for api.telegram.org.

### 5.11 The access-request bar

A new access request to one of your rigs is shown from every section: an accent bar across the top of the window — «Access request: NAME asks ROLE on N rigs» with **Open** (goes to Rigs & GPUs, selects and lights the request) and **Approve…** (the same approval window). The taskbar button flashes while the window is not active, and a tray notice opens the request when clicked. The bar goes by itself once the request is decided anywhere, on the PC or in Telegram. The Rigs & GPUs button carries a round badge with the number of waiting requests.

## 6. Troubleshooting

| You see | Do |
|---|---|
| "No connection" / connection refused | Is the miner started with `--ffgd-listen`? Is port 47881 open in the firewall? Right IP (LAN or VPN)? |
| Connects, then the handshake is refused | The rig pins another key in `--ffgd-peer` (e.g. FFGD was reinstalled and created a new `link.key`). Copy the key from the wizard again, or restore the old `link.key`. |
| No "Miner settings" / 404 | The rig runs FFG older than 1.8.4-rc2 — update the miner. |
| FFGD settings "disappeared" on HiveOS | The flight sheet was changed in HiveOS — that resets FFGD settings (§4). |
| "Slow link" | Poor internet at the rig: FFGD polls less often, that's expected. |
| An apply "rolled back" | The miner showed no hashrate within 90 seconds with the new parameters (wrong pool or wallet, too aggressive clocks). The rig restored the previous settings itself. |
| "The rig's key changed" | The rig was reinstalled, or someone is impersonating it. Compare the key in the miner log, and only then "Trust the new key". |
| The rig works but the Route column shows a slow address | Auto mode re-checks every 12 minutes; or pin the fast address. A LAN address is only used if the rig reports it (new FFG / ffgd-rigd) or announces it (UDP 47893 allowed in the firewall). |
| A rig is not in "found in the network" | It must be on the same LAN, started with your dashboard key, with announcements on; FFGD must be running and allowed UDP 47893 (private network). |

## 7. Security and where data lives

- Link: Ed25519 mutual authentication, X25519 key exchange, ChaCha20-Poly1305 encryption. A rig admits only the pinned dashboard key (and team members with a certificate).
- The miner API stays on the rig's `127.0.0.1`; only the link port is exposed.
- Every change is a single-use, expiring request checked against what the miner declares. Coin, `--split` and infrastructure arguments cannot be changed from FFGD.
- Updates: signed packages only, SHA-256 checked.

| File (`%LocalAppData%\FFGD\`) | What |
|---|---|
| `link.key` | the **secret** dashboard key — keep a backup, never share |
| `farm.secret` | the secret part of the farm key (`--ffgd ffgd1…`); `farm.dismissed` — rigs you removed after they added themselves |
| `rigs.json` | saved rigs, their pinned keys, owner (farm id), route mode and learned addresses |
| `wallets.json` | wallet book |
| `team\team.json`, `team-certs\` | team, certificates |
| `updates.json`, `update-history.log` | update sources and history |
| `app-…` | FFGD versions installed by self-update |

## 8. Advanced

- **ffgd-rigd** — a separate agent for Linux/HiveOS rigs: full system telemetry, miner start/stop, logs, overclocking, reboot and third-party miners from signed packages — **without a HiveOS account**. Installed as a systemd service (`crates/ffgd-rigd/deploy/install.sh`); in FFGD use "Manage rig…". Reboot and overclocking are off by default in the rig's config.
- **Installing FFG on HiveOS through ffgd-rigd** — "Manage rig… → FFG → Install signed package…": pick the `.manifest.json` (with its `.sig` and the `hiveos` tar.gz next to it). FFGD checks the file's size and SHA-256, the rig checks the signature against its pinned FFG key; after two confirmations the package is uploaded in chunks, the miner restarts, and without hashrate within 90 s the previous version comes back by itself. The package replaces the flight sheet's package and survives reboots; a flight sheet with another package URL always wins (FFGD shows "superseded by the flight sheet"). "Roll back to previous" restores the kept version. Needs the Manager role. Details: `docs/RIGD.md`.
- **FFGD.Agent** (Windows) — the pre-built-in-link way: the agent starts FFG and serves the link on port 47884. Not needed with FFG 1.8.4+.
- Protocol details: `docs/ARCHITECTURE.md`, `docs/TEAM.md`, `docs/UPDATES.md`, `docs/PACKAGE-MANIFEST.md`.

### Lending one package download to a rig (`ffgd-link delegate`)

A team member whose certificate holds update-fetch on a neighbour rig can let another rig fetch ONE package from it: `ffgd-link delegate --identity FILE --source-rig NEIGHBOUR_HEX --target-rig HEX --sha256 HEX [--minutes 20]` prints a delegation code. Put it as `"delegation"` (with the neighbour's LAN `"remote"` and `"key"`) into `"peer"` of `POST /ffgd/v1/update` on the target. The neighbour admits the target for `GET /ffgd/v1/update/package/<that sha256>` only, for at most 30 minutes, while the member's certificate is valid and not revoked; no right is created. Needs FFG with the 0.4.3 rig code on both rigs.

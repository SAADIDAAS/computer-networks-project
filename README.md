# CS-3001 Computer Networks — Local Mail System (Project 12)

A local two-domain email system (`alpha.lab` and `beta.lab`) running in Docker across a routed network (2 routers, 3 subnets, static routes). Everything runs locally on your machine with no internet or paid services required.

## 1. How the Network is Laid Out

```text
  [Alpha LAN: 10.12.1.0/24]                     [Transit: 10.12.12.0/29]                 [Beta LAN: 10.12.2.0/24]
  -------------------------                     ------------------------                 ------------------------
  client-alpha (.20) ---+
  spoofer      (.99) ---+--- R1 (.1.1 | .12.1) ======[ tc netem delay ]====== R2 (.12.2 | .2.1) ---+--- beta-mail   (.10)
  dns          (.53) ---+                                                                          +--- client-beta (.20)
  alpha-mail   (.10) ---+
```

| Node | IP Address | What it does | Ports |
|---|---|---|---|
| **r1** | `10.12.1.1` / `10.12.12.1` | Router between Alpha LAN and Transit; routes `10.12.2.0/24` via `10.12.12.2` | – |
| **r2** | `10.12.12.2` / `10.12.2.1` | Router between Transit and Beta LAN; routes `10.12.1.0/24` via `10.12.12.1` | – |
| **dns** | `10.12.1.53` | Local DNS server (`dnsmasq`) with `MX`, `A`, `SPF`, and `DKIM` records | UDP/TCP `53` |
| **alpha-mail** | `10.12.1.10` | Postfix + Dovecot + OpenDKIM + SPF for `alpha.lab` | `25`, `143`, `993` |
| **beta-mail** | `10.12.2.10` | Postfix + Dovecot + OpenDKIM + SPF for `beta.lab` | `25`, `143`, `993` |
| **client-alpha** | `10.12.1.20` | Alpha sender client, experiment runner, and Web UI (`:8081`) | `8080` |
| **spoofer** | `10.12.1.99` | Unauthorized host used to test spoofing (not in `alpha.lab` SPF) | – |
| **client-beta** | `10.12.2.20` | Beta receiver client and Web UI (`:8082`) | `8080` |

> **Note on `/29` transit subnet:** Docker reserves one IP on each bridge network for its own gateway (`10.12.12.6`), so a `/30` does not leave enough addresses for both routers. Using `10.12.12.0/29` solves this cleanly.

**How an email travels:**
1. `client-alpha` hands the email to `alpha-mail` over SMTP (port `25`) using our raw-socket Python client (`client/smtp_client.py`).
2. `alpha-mail` signs the message with **OpenDKIM**, asks `dns` (`10.12.1.53`) for `beta.lab`'s `MX` and `A` records, and connects to `beta-mail` through `r1` and `r2` using encrypted **STARTTLS**.
3. `beta-mail` checks **SPF** (is the sender IP allowed for `alpha.lab`?) and **DKIM** (is the signature valid?), adds `Received-SPF` and `Authentication-Results` headers, and saves the email to `bob`'s mailbox.
4. `client-beta` reads the email from Dovecot over **IMAP** (`143` + STARTTLS or `993` SSL).

Test accounts on both mail servers: `alice` and `bob` (password: `labpass`).

---

## 2. Requirements & Quick Start

- **OS:** Windows (Docker Desktop with WSL 2 + Git Bash) or Linux (Docker Engine + Compose v2)
- **Tools:** `openssl`, Python 3 (`pip install matplotlib` if you want auto-generated graphs), Wireshark (for `.pcapng` traces)

```bash
# 1. Generate DKIM keys and DNS TXT records
bash scripts/gen_keys.sh

# 2. Build and start all 8 containers, then wait until mail ports are open
docker compose up -d --build
bash scripts/wait_ready.sh

# 3. Verify routing, traceroute, DNS records, and STARTTLS -> results/verify.txt
bash scripts/verify.sh

# 4. Run the live demo + packet captures -> results/pcaps/*.pcapng
bash scripts/poc.sh

# 5. Run all RTT experiments (0 / 50 / 100 ms x 3 runs) -> results/summary.md
bash scripts/run_all.sh
```

To stop the lab:
```bash
docker compose down      # stop containers (keeps mailboxes)
docker compose down -v   # stop containers and clear mailboxes
```

---

## 3. Webmail UIs & Network Simulator

Once the containers are running, two separate web apps are available:

- **Alpha Mailbox (`alice@alpha.lab`):** http://localhost:8081/
  - **Simulator & Logs:** http://localhost:8081/simulator
- **Beta Mailbox (`bob@beta.lab`):** http://localhost:8082/
  - **Simulator & Logs:** http://localhost:8082/simulator

The mailboxes handle sending and receiving emails (using `smtp_client.py` and `imaplib` under the hood), while `/simulator` provides an interactive topology map, step-by-step packet walkthrough, live `ping` / `traceroute` / `dig` / `STARTTLS` checks, `tc netem` delay controls, raw SMTP logs, and spoof/tamper test buttons.

---

## 4. Two-PC Mode (Over Wi-Fi / Hotspot)

To run `alpha.lab` on **PC 1** and `beta.lab` on **PC 2** with real traffic crossing Wi-Fi through a VXLAN `r1 ↔ r2` tunnel (`10.12.12.0/29`):

1. Connect **both laptops to the same Wi-Fi or mobile hotspot** and note each laptop's Wi-Fi IP (`ipconfig` / `ip a`).
2. On Windows, run `.\scripts\open-firewall.ps1` in an Administrator PowerShell on **both PCs** (allows UDP `4789` and TCP `8080`).
3. On **PC 1 (Alpha)**, generate keys and start the Alpha stack:
   ```bash
   bash scripts/gen_keys.sh
   bash scripts/start_alpha.sh <PC2_WIFI_IP>
   ```
   Copy `keys/` and `dns/dkim.conf` to **PC 2** so both servers share the same DKIM keys.
4. On **PC 2 (Beta)**, start the Beta stack:
   ```bash
   bash scripts/start_beta.sh <PC1_WIFI_IP>
   ```
5. Open `http://localhost:8080/` on **PC 1** (Alpha) and `http://localhost:8080/` on **PC 2** (Beta).

---

## 5. Project Layout & Metrics

| What | Where |
|---|---|
| Routed lab, containers, static routes | `docker-compose.yml`, `docker/node.sh`, `docker/mail-start.sh` |
| DNS records (`MX`, `A`, `TXT` SPF/DKIM) | `dns/dnsmasq.conf`, `scripts/gen_keys.sh` |
| Raw-socket SMTP client (`STARTTLS` + timings) | `client/smtp_client.py` |
| IMAP mailbox reader | `client/imap_check.py` |
| Webmail UIs & Topology Simulator | `ui/app.py`, `ui/static/` |
| Experiment runner & analysis | `client/experiments.py`, `client/analyze.py`, `scripts/run_all.sh` |
| Network delay injection (`tc netem`) | `scripts/set_rtt.sh` |

**How metrics are measured:**
- **Delivery latency:** Time from sending end-of-DATA to `alpha-mail` until the file appears in `bob`'s Maildir on `beta-mail` (20 messages per run).
- **SMTP command RTT:** Time for each SMTP command (`EHLO`, `STARTTLS`, `MAIL`, `RCPT`, `DATA`, `QUIT`) sent from `client-alpha` to `beta-mail` across both routers (10 transactions per run).
- **Load test:** 1,000 messages sent across 4 parallel workers; measures delivered messages/sec and mean/p95 latency.
- **STARTTLS overhead:** Compares plain vs. STARTTLS transactions interleaved, counting exact TLS handshake time and encrypted bytes via `ssl.MemoryBIO`.
- **SPF / DKIM rates:** Compares `legit` (`alice@alpha.lab` via `alpha-mail`), `spoof` (`ceo@alpha.lab` from `10.12.1.99`), and `tampered` (modified body with original DKIM signature). SPF is recorded in headers (`Mail_From_reject = False`) so pass/fail counts can be measured.

---

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| `wait_ready.sh` times out | `docker logs alpha-mail` or `docker logs beta-mail` |
| `tc: RTNETLINK ... No such file` | On Linux, run `sudo modprobe sch_netem` |
| Cross-LAN ping fails | `docker exec r1 sysctl net.ipv4.ip_forward` (should be `1`); run `bash scripts/verify.sh` |
| Mail stuck in queue | `docker exec alpha-mail postqueue -p` and `docker exec alpha-mail dig +short MX beta.lab` |
| `dkim=fail` on legitimate mail | Ensure `keys/` and `dns/dkim.conf` match (`bash scripts/gen_keys.sh` then restart containers) |
| Permission denied deleting `results/` | On Linux, run `make own` (`sudo chown -R $(id -u):$(id -g) results`) |

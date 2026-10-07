# VPS SETUP RUNBOOK — AWS + OpenCode + OpenChamber + OpenRouter

> **STATUS: ACTIVE** — The complete setup for the always-on agent box. Work through top to bottom; each step depends on the last. Pairs with AGENTS.md (the folder this VPS will run).
> **Stack:** AWS EC2 (Ubuntu) → OpenCode (agent) → OpenChamber (browser UI, PWA) → OpenRouter (models) → Caddy (HTTPS + password) → DuckDNS (domain) → cron (daily engine).

---

## 0. AWS-specific layer (instead of a plain VPS firewall)

**Instance:** Ubuntu 24.04 LTS. t3.small (2GB) recommended; t2.micro (1GB free tier) works but add a swapfile (step 0.4).

**0.1 Security Group (the AWS firewall — this is the real one):**
| Port | Source | Why |
|------|--------|-----|
| 22 (SSH) | your IP if possible, else 0.0.0.0/0 with key-only login | phone access via Termux |
| 80 (HTTP) | 0.0.0.0/0 | Let's Encrypt cert challenge |
| 443 (HTTPS) | 0.0.0.0/0 | the app, via Caddy |
| 3000 | **CLOSED — never open** | OpenChamber stays behind Caddy |

**0.2 Key pair:** download the `.pem` once. From Termux: move it to `~/.ssh/`, then `chmod 400 shipandsell.pem`.

**0.3 Elastic IP:** allocate one and attach — otherwise the public IP changes on every stop/start and the DuckDNS record breaks.

**0.4 If 1GB RAM:** create swap before installing Node:
```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**0.5 Connect from the phone (Termux):**
```bash
ssh -i ~/.ssh/shipandsell.pem ubuntu@<elastic-ip>
```

**0.6 First-login hardening (non-negotiable):**
```bash
sudo apt update && sudo apt upgrade -y
sudo adduser akaka && sudo usermod -aG sudo akaka
# copy ~/.ssh/authorized_keys to the new user, then in /etc/ssh/sshd_config:
#   PasswordAuthentication no
#   PermitRootLogin no
sudo systemctl restart ssh
# ufw as the inner layer (SG stays the outer):
sudo ufw allow OpenSSH && sudo ufw allow 80 && sudo ufw allow 443 && sudo ufw enable
```
⚠️ Never enable ufw before allowing OpenSSH — that's how people lock themselves out.

---

## 1. Node + OpenCode + OpenRouter

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo bash -
sudo apt install -y nodejs git
sudo npm install -g opencode-ai
opencode auth login        # → OpenRouter → paste key
```
Model picks on OpenRouter (switchable per session): Claude Sonnet for diagnosis/writing quality · GLM for cheaper volume work · Gemini Flash for bulk logging.

## 2. The folder

```bash
git clone https://github.com/akakafavour/ship-and-sell.git
cd ship-and-sell
opencode            # session opens HERE — AGENTS.md auto-loads the whole system
```

## 3. OpenChamber (the browser UI) + keep-alive

```bash
sudo npm install -g openchamber pm2
pm2 start "openchamber" --name chamber
pm2 save && pm2 startup
```
Serves on `localhost:3000` — only Caddy talks to it. Works as a PWA on the phone.

## 4. Caddy + DuckDNS (HTTPS + password)

```bash
sudo apt install -y caddy
```
`/etc/caddy/Caddyfile`:
```
yourname.duckdns.org {
    basic_auth {
        akaka <hash from: caddy hash-password>
    }
    reverse_proxy localhost:3000
}
```
```bash
sudo systemctl reload caddy
```
- Point DuckDNS at the Elastic IP (or run DuckDNS's update cron on the box as backup).
- Caddy auto-issues the HTTPS cert. If the HTTP challenge fails for DuckDNS, switch Caddy to the `duckdns` DNS module using the DuckDNS token.
- **Rule: the world reaches this app only through 443 + password. Port 3000 stays closed at the Security Group forever.**

---

## 5. MCP on a remote host — the rules

- MCP servers run on the host where the agent runs → on this VPS.
- **Fine remotely:** API-based MCPs (Gmail API, fetch, search). The Gmail MCP (BURNER inbox only) installs here and the daily inbox sweep runs on cron.
- **Won't exist remotely:** anything needing the local PC — its browser, its filesystem. The VPS copy of the folder IS the filesystem.
- Browser automation on the VPS = install a headless browser on the VPS itself, never point it at a local machine.

## 6. The daily engine (cron on the VPS)

- Morning: prospect sweep prep + "DMs due today" from leads-tracker (day-3/4 contacts).
- Once Gmail MCP is live: collect new prospect emails → group into `/ProductName - FounderHandle/02-email-log.md` → flag analysis-ready prospects.
- Night: tracker/log check.
- **Constant: the agent drafts, Akaka sends. AI never sends.**

## 7. Troubleshooting notes

- Caddy won't get a cert → DNS not pointed at Elastic IP, or SG blocks 80. Check both before touching Caddyfile.
- OpenChamber won't start on 1GB → the swapfile was skipped. Do step 0.4.
- Locked out of SSH → use EC2 Instance Connect from the AWS console to fix sshd_config.
- IP changed after stop/start → Elastic IP isn't attached. Attach it, update DuckDNS.

## 8. Order of operations reminder

The box serves the business, not instead of it. GATE 0 (profiles, payment, first founder logged) comes before this setup. Timebox the build to one evening.

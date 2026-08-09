Created using generative AI

# Minecraft Server Access via FRP Tunnel (No Port Forwarding)

Reference notes for exposing a home-hosted Minecraft server to the internet using a free Oracle Cloud VPS, FRP (Fast Reverse Proxy), and a Cloudflare-managed domain.

## Why this approach

- No port forwarding possible on the home router/ISP (e.g. CGNAT).
- Needed ~15GB/month of bandwidth — ruled out ngrok's free tier (1GB/month cap).
- Needed a custom domain without paying — ruled out playit.gg's paid tier requirement for custom domains.
- Considered Tailscale Funnel, but it only exposes ports 443/8443/10000 with mandatory TLS termination — incompatible with Minecraft's raw TCP protocol.
- **Solution:** a free VPS (Oracle Cloud "Always Free" tier) running `frps` as a public relay, with `frpc` on the home machine tunneling out to it. Full raw TCP support, no arbitrary bandwidth caps, free custom domain via Cloudflare DNS.

## Architecture

```
Minecraft Client → play.yourdomain.com:25565 (Cloudflare DNS, A record, DNS-only)
                  → Oracle VPS public IP:25565 (frps)
                  → frp tunnel (outbound from home, no port forward needed)
                  → Home machine:25565 (frpc → local Minecraft server)
```

---

## 1. Provision the VPS

1. Sign up at [oracle.com/cloud/free](https://oracle.com/cloud/free).
2. Create a Compute Instance:
   - Image: **Ubuntu 24.04**
   - Shape: any "Always Free" eligible shape (E2.1.Micro or Ampere A1)
   - Attach your SSH key
3. Note the instance's **public IP address**.

## 2. Open the firewall (two layers on Oracle)

**A. Oracle Security List / Network Security Group** (check both — instances can be gated by either):
- Ingress rule: source `0.0.0.0/0`, port `25565` TCP (Minecraft)
- Ingress rule: source `0.0.0.0/0`, port `7000` TCP (frp control channel)

**B. OS-level firewall (iptables on Ubuntu):**
```bash
sudo iptables -I INPUT -p tcp --dport 25565 -j ACCEPT
sudo iptables -I INPUT -p tcp --dport 7000 -j ACCEPT
sudo apt install iptables-persistent -y   # if not already installed
sudo netfilter-persistent save
```

## 3. Install and configure frps (server, on the VPS)

```bash
cd ~
wget https://github.com/fatedier/frp/releases/download/v0.68.0/frp_0.68.0_linux_amd64.tar.gz
tar -xzf frp_0.68.0_linux_amd64.tar.gz
cd frp_0.68.0_linux_amd64
```
*(Check the [releases page](https://github.com/fatedier/frp/releases) for the current version; use `linux_arm64` if on an Ampere/ARM shape.)*

`frps.toml`:
```toml
bindPort = 7000
auth.method = "token"
auth.token = "choose-a-long-random-password-here"
```

Install as a systemd service:
```bash
sudo mkdir -p /etc/frp
sudo cp frps.toml /etc/frp/
sudo cp frps /usr/local/bin/
```

`/etc/systemd/system/frps.service`:
```ini
[Unit]
Description=frp server
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/frps -c /etc/frp/frps.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now frps
sudo systemctl status frps
```

## 4. Install and configure frpc (client, on the home machine)

Download the matching build from the [releases page](https://github.com/fatedier/frp/releases) (Windows: `frp_x.x.x_windows_amd64.zip`; Linux: `linux_amd64`).

`frpc.toml`:
```toml
serverAddr = "YOUR_VPS_PUBLIC_IP"
serverPort = 7000
auth.method = "token"
auth.token = "same-long-random-password-as-frps"

[[proxies]]
name = "minecraft"
type = "tcp"
localIP = "127.0.0.1"
localPort = 25565
remotePort = 25565
```

Run:
- **Linux:** `./frpc -c ./frpc.toml`, or wrap in a systemd service like frps above.
- **Windows:** run `frpc.exe -c frpc.toml` to test, then use Task Scheduler (run at startup / run whether logged in or not) or NSSM for a persistent background service.

## 5. DNS record in Cloudflare

| Type | Name | Content | Proxy status | TTL |
|------|------|---------|---------------|-----|
| A | `play` (subdomain only, not full domain) | `YOUR_VPS_PUBLIC_IP` | **DNS only** (grey cloud) | Auto |

Must be **grey cloud** — Cloudflare's proxy doesn't relay raw TCP like Minecraft's protocol.

No SRV record needed since the default port (25565) is used — SRV is only required for portless connection strings when running on a non-standard port.

## 6. Test

From another network (e.g. mobile data): connect in Minecraft to `play.yourdomain.com:25565`.

---

## Troubleshooting log (issues actually hit, in order)

### Symptom: frpc/frps both show connected, but Minecraft can't connect
Checked in this order:
1. **Port 25565 open on VPS?** (`sudo ss -tlnp | grep 25565` on VPS; also re-check Oracle Security List / NSG — separate from port 7000)
2. **Raw TCP reachability test**, bypassing Minecraft entirely:
   ```powershell
   Test-NetConnection play.yourdomain.com -Port 25565
   ```
   - Refused → nothing listening on VPS side
   - Timeout → firewall/Security List dropping packets
   - Success → tunnel is fine, check Minecraft server config itself
3. **`server.properties`** — `server-ip=` should be blank (not `127.0.0.1` or a specific LAN IP) so it listens on all interfaces.
4. **Local firewall** on the home machine (Windows Defender Firewall / ufw) blocking port 25565 even for localhost traffic to the Minecraft process.

### Symptom: `Test-NetConnection` works via public IP, fails by domain name ("Name resolution failed")
- Verified the Cloudflare A record was correct: subdomain only in the Name field (not the full domain), correct public IP, type A, **grey cloud**.
- Verified resolution directly against Cloudflare's resolver: `nslookup play.yourdomain.com 1.1.1.1` — this worked, confirming Cloudflare's side was fine.
- Narrowed the fault to the local machine's default DNS resolution path.

### Symptom: default `nslookup` still fails, resolver shown as Tailscale MagicDNS
- Environment used a Tailscale tailnet routing all DNS through a self-hosted Pi-hole, which then forwarded to 1.1.1.1/1.0.0.1.
- Checked Pi-hole's Query Log for the domain — request showed as **allowed but served from cache**, i.e. a stale `NXDOMAIN` cached from an earlier lookup (made before the Cloudflare record existed).

### Fix: flush Pi-hole's DNS cache
Via GUI (Pi-hole v6): **Settings → System → Actions**, or **Tools → Flush DNS cache** — click "Flush FTL's DNS cache".

Fallback via CLI/SSH if the GUI option is missing or greyed out:
```bash
pihole restartdns
```

Result: fresh lookup returned the correct IP, connection succeeded. ✅

---

## Key lessons for next time

- Playit.gg / ngrok / Tailscale Funnel are quick options but each have a hard limit that ruled them out here (paid custom domain, 1GB/month cap, TLS-only ports respectively) — a self-hosted FRP relay on a free VPS avoids all three.
- When "works on IP, fails on domain name," the fault is DNS resolution somewhere between the client and the authoritative DNS — work outward from the client's resolver rather than re-checking the DNS provider first.
- Split-horizon/relayed DNS setups (Tailscale MagicDNS → Pi-hole → upstream) add an extra caching layer that can serve stale negative results even after the record is fixed upstream — worth flushing that cache specifically when troubleshooting "it should work now but doesn't."

# Adding SemanticLift to the buildwithai-datacrew instance, from the AWS console

This guide adds [SemanticLift](https://github.com/CloudKatasani/SemanticLift) to the EC2 instance
that already runs DataCrew- BuildWithAI (ADEF), behind the same Caddy, at:

**https://semanticlift.13-61-11-253.sslip.io**

If you attached an Elastic IP, the address uses that IP instead. Step 7 prints the exact address.

```
Internet ──443──▶ Caddy ─┬─▶ buildwithai-datacrew.<ip>.sslip.io ──▶ ADEF          127.0.0.1:8200  (unchanged)
  (80 for the            └─▶ semanticlift.<ip>.sslip.io         ──▶ SemanticLift  127.0.0.1:8300
   certificates)                                                     └─▶ /var/lib/semanticlift (projects, decisions, audit trail)
```

SemanticLift is a Python API plus a React web UI. The UI is built once with Node.js, and the Python
process then serves both. It listens on `127.0.0.1:8300` only, so only Caddy is reachable from
outside, and ADEF keeps port 8200.

As with the ADEF guide, everything happens in your web browser: you open the instance's terminal
from the AWS console, then paste one block at a time. Each step says what you should see.

**Time:** about 20 minutes, most of it waiting for installs and the UI build.

**Why not SemanticLift's own Docker guide?** SemanticLift's repository has its own EC2 guide
(`docs/DEPLOY_AWS_EC2.md`), which starts a Caddy container on ports 80 and 443. This instance
already runs Caddy on those ports for ADEF, so the two would clash. This guide runs SemanticLift
directly instead, the same way ADEF runs, behind the Caddy that's already there.

---

## Before you start

- **ADEF is set up.** You've completed [deploy-aws-ec2.md](deploy-aws-ec2.md) on `buildwithai-datacrew`:
  Python 3.11 or later, git and Caddy are installed, and ports 80 and 443 are open.
- **Recommended: the instance has an Elastic IP** ([deploy-aws-ec2.md](deploy-aws-ec2.md), step 2).
  Without one, both apps' addresses change every time the instance is stopped and started.
- **Memory.** A `t3.large` (8 GB) runs both apps comfortably.

> **Read this first: SemanticLift has no sign-in by default.** This guide keeps its default
> *open access* mode, which suits demos and reviews:
> - **Every visitor is an administrator.** They can see every project, upload, run, change
>   decisions, archive projects and download packages. The audit trail shows every user as `local`.
> - **The address isn't secret.** Every HTTPS certificate is published in public
>   certificate logs within minutes, and scanners watch them. Expect strangers to find the site.
> - **Upload only sample or non-confidential exports.** Don't upload a client's real Cognos estate
>   to an open instance.
> - **To keep strangers out without passwords**, use the network allowlist in
>   [Optional: only let your networks in](#optional-only-let-your-networks-in). For client work,
>   turn on sign-in ([Optional: sign-in with personal tokens](#optional-sign-in-with-personal-tokens)).

---

## 1. Open a terminal on the instance

1. Sign in at https://console.aws.amazon.com, region **Europe (Stockholm) eu-north-1**.
2. Open **EC2 → Instances**, select `buildwithai-datacrew`, and click **Connect**.
3. Use the **Session Manager** tab, or **EC2 Instance Connect** if Session Manager is greyed out.
   See [deploy-aws-ec2.md](deploy-aws-ec2.md), step 4, for details and for paste shortcuts.
4. Switch to the administrator account:

```bash
sudo -i
```

---

## 2. Check the instance

Paste this block:

```bash
echo "--- ADEF and Caddy running?"; systemctl is-active adef caddy
echo "--- Python:"; python3.11 --version 2>/dev/null || python3 --version
echo "--- Node.js:"; node --version 2>/dev/null || echo "not installed"
echo "--- Port 8300 in use? (empty = free):"; ss -ltn | grep -E ':8300\b'
echo "--- Names already taken? (empty = free):"; ls -d /opt/semanticlift /var/lib/semanticlift 2>/dev/null; id semlift 2>/dev/null
echo "--- Caddy layout:"; cat /etc/caddy/Caddyfile; ls /etc/caddy/sites 2>/dev/null
```

What to look for:

| Line | Good | If not |
|---|---|---|
| ADEF and Caddy | `active` twice | Finish [deploy-aws-ec2.md](deploy-aws-ec2.md) first |
| Python | **3.11 or later** | See step 6 of the ADEF guide |
| Node.js | `v20` or later | Step 3 installs it |
| Port 8300 | Nothing printed | Pick another port, and change every `8300` in this guide |
| Names | Nothing printed | SemanticLift is already (partly) installed. Every step can be pasted again safely |
| Caddy layout | Either a site block for `buildwithai-datacrew...`, or `import /etc/caddy/sites/*.caddy` | Either is fine: step 7 handles both |

---

## 3. Install Node.js (needed once, to build the web UI)

Skip this step if step 2 showed Node.js `v20` or later. Otherwise paste only the block for your
operating system. Both use the official NodeSource packages for Node.js 22.

**Amazon Linux 2023:**

```bash
curl -fsSL https://rpm.nodesource.com/setup_22.x | bash - && dnf install -y nodejs
node --version
```

**Ubuntu:**

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && apt-get install -y nodejs
node --version
```

The last line should show `v22...`.

---

## 4. Get the code, install it, and build the UI

Paste the whole block. It takes 3 to 6 minutes, and prints a lot of `Collecting...`, `added ...
packages` and `vite` lines:

```bash
PY=$(command -v python3.11 || command -v python3.12 || command -v python3)
echo "Using $PY ($($PY --version))"
id semlift >/dev/null 2>&1 || useradd --system --home-dir /var/lib/semanticlift --shell /usr/sbin/nologin semlift
if [ -d /opt/semanticlift/.git ]; then git -C /opt/semanticlift pull --ff-only; else git clone --depth 1 https://github.com/CloudKatasani/SemanticLift.git /opt/semanticlift; fi
cd /opt/semanticlift
[ -x .venv/bin/python ] || $PY -m venv .venv
.venv/bin/pip install -q --upgrade pip
.venv/bin/pip install -q ".[ai]" && echo "== PYTHON INSTALL OK"
cd ui && npm ci --no-audit --no-fund && npm run build && cd .. && ls ui/dist/index.html && echo "== UI BUILD OK"
```

The block should print **`== PYTHON INSTALL OK`**, then **`== UI BUILD OK`** near the end.

- If `Using ...` shows Python 3.9 or 3.10, install Python 3.11 first ([deploy-aws-ec2.md](deploy-aws-ec2.md), step 6).
- If the UI build is killed or runs out of memory, check `free -h`, add swap
  ([deploy-aws-ec2.md](deploy-aws-ec2.md), step 6), and paste this block again.

`.[ai]` installs the Anthropic SDK, which **Run with AI** uses. The Snowflake connector is left out:
its browser-based sign-in can't work on a server, so live Snowflake checks run in CI instead.

As with ADEF, the code, the Python environment and the built UI stay owned by root, so the service
can read them but not change them. Everything SemanticLift writes at runtime goes to
`/var/lib/semanticlift`.

---

## 5. Settings

Paste this block. It writes the settings file only if there isn't one already:

```bash
umask 077
[ -f /opt/semanticlift/semanticlift.env ] || cat > /opt/semanticlift/semanticlift.env <<'EOF'
SEMLIFT_ENV=production
SEMLIFT_HOME=/var/lib/semanticlift/home
SEMLIFT_CONFIG_DIR=/opt/semanticlift/config
SEMLIFT_UI_DIST=/opt/semanticlift/ui/dist
SEMLIFT_MAX_CONCURRENT_RUNS=2
# Sign-in: none of SEMLIFT_USERS_FILE, SEMLIFT_TRUST_PROXY_HEADERS or SEMLIFT_API_TOKEN set = open access.
EOF
chmod 600 /opt/semanticlift/semanticlift.env
grep -E '^(SEMLIFT_USERS_FILE|SEMLIFT_TRUST_PROXY_HEADERS|SEMLIFT_API_TOKEN)=' /opt/semanticlift/semanticlift.env || echo "== OPEN ACCESS (no sign-in)"
```

The last line should be **`== OPEN ACCESS (no sign-in)`**.

The estate configurations offered in the UI's drop-down are the YAML files in
`/opt/semanticlift/config` (energy, telco and a template).

**Optional, think twice: a server-side model key.** Without one, **Run with AI** asks for an API
key on each run, uses it for that run only, and never stores it. That's the safer choice in open
access mode. If you add a server-side key, every visitor can run AI with it, so do this only
together with the allowlist or sign-in below, and with a spend limit set in the Anthropic Console:

```bash
echo 'ANTHROPIC_API_KEY=your-key' >> /opt/semanticlift/semanticlift.env
```

---

## 6. Start SemanticLift as a service

Paste the whole block:

```bash
cat > /etc/systemd/system/semanticlift.service <<'EOF'
[Unit]
Description=SemanticLift
After=network-online.target
Wants=network-online.target

[Service]
User=semlift
WorkingDirectory=/opt/semanticlift
EnvironmentFile=/opt/semanticlift/semanticlift.env
Environment=PYTHONUNBUFFERED=1
ExecStart=/opt/semanticlift/.venv/bin/semlift serve --host 127.0.0.1 --port 8300
Restart=always
StateDirectory=semanticlift
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now semanticlift
sleep 10
systemctl is-active semanticlift
curl -s http://127.0.0.1:8300/api/health; echo
curl -s -o /dev/null -w "web UI: %{http_code} (expect 200)\n" http://127.0.0.1:8300/
```

You should see **`active`**, then a line containing `"status":"ok"` and `"auth_mode":"open"`, then
**`web UI: 200`**.

- `StateDirectory=semanticlift` creates `/var/lib/semanticlift`, owned by `semlift`. Projects live in
  `/var/lib/semanticlift/home`.
- The service starts by itself whenever the instance restarts.
- If the web UI shows `404`, the UI build in step 4 didn't finish. Paste step 4 again, then
  `systemctl restart semanticlift`.

---

## 7. Add the site to Caddy

This block reads the instance's current public address and builds the hostname from it. It then:
1. Moves Caddy to one site file per app, if that isn't done yet. If the main Caddy file still holds
   ADEF's site (from an older version of the ADEF guide), it rewrites ADEF's site as
   `/etc/caddy/sites/adef.caddy`, so ADEF keeps working.
2. Writes SemanticLift's site, `/etc/caddy/sites/semanticlift.caddy`.
3. Checks the configuration, and reloads Caddy only if the check passes. Otherwise it puts the
   previous configuration back.

Paste the whole block:

```bash
T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
IP=$(curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/public-ipv4)
D="${IP//./-}"; HOST="semanticlift.$D.sslip.io"
echo "Public IP: $IP  ->  https://$HOST"
CF=/etc/caddy/Caddyfile; BAK="/etc/caddy/backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p /etc/caddy/sites "$BAK" && cp -a "$CF" /etc/caddy/sites "$BAK"/ 2>/dev/null
if ! grep -q '^import /etc/caddy/sites/\*.caddy' "$CF" && systemctl is-enabled -q adef 2>/dev/null; then
cat > /etc/caddy/sites/adef.caddy <<EOF
# DataCrew- BuildWithAI (ADEF). Written by docs/deploy-aws-ec2.md step 9.
buildwithai-datacrew.$D.sslip.io {
    encode gzip
    reverse_proxy 127.0.0.1:8200
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Frame-Options "DENY"
    }
}
EOF
fi
cat > /etc/caddy/sites/semanticlift.caddy <<EOF
# SemanticLift. Written by docs/deploy-aws-ec2-semanticlift.md step 7.
$HOST {
    encode zstd gzip

    # Optional: only let your own networks in (no sign-in needed). See "Optional: only let your networks in".
    # @outsiders not remote_ip 203.0.113.0/24 198.51.100.10/32
    # respond @outsiders "This SemanticLift instance is not available from your network." 403

    request_body {
        max_size 500MB
    }
    reverse_proxy 127.0.0.1:8300 {
        # never let a browser supply identity headers itself
        header_up -X-Forwarded-User
        header_up -X-Forwarded-Email
        header_up -X-Forwarded-Groups
        header_up -X-Forwarded-Preferred-Username
    }
}
EOF
echo 'import /etc/caddy/sites/*.caddy' > "$CF"
if caddy validate --config "$CF" --adapter caddyfile >/dev/null 2>&1; then
  systemctl reload-or-restart caddy && echo "== CADDY RELOADED. Open: https://$HOST"
else
  echo "!! Caddy check failed. Putting the previous configuration back. Details:"
  caddy validate --config "$CF" --adapter caddyfile
  rm -f /etc/caddy/sites/semanticlift.caddy; cp -a "$BAK"/Caddyfile "$CF"; [ -d "$BAK/sites" ] && cp -a "$BAK"/sites/. /etc/caddy/sites/
fi
```

The last line should be **`== CADDY RELOADED. Open: https://semanticlift....sslip.io`**. Copy that
address. The backup of the previous configuration is in `/etc/caddy/backup-<date>/`.

Caddy gets a Let's Encrypt certificate for the new name within about a minute. Check both apps:

```bash
sleep 60
curl -s "https://$HOST/api/health"; echo
curl -s "https://buildwithai-datacrew.$D.sslip.io/api/health"; echo
```

The first line should contain `"status":"ok"` (SemanticLift), and the second `{"ok":true` (ADEF,
which keeps working as before).

If you see a certificate error, check that ports 80 and 443 are open in the security group
([deploy-aws-ec2.md](deploy-aws-ec2.md), step 3), then see *Troubleshooting*.

---

## 8. Open it

1. Go to the address step 7 printed. Without an Elastic IP, that's
   **https://semanticlift.13-61-11-253.sslip.io**.
2. There's no sign-in screen: you land on **Product overview**. The foot of the menu shows `local`
   with an **open mode** label.
3. Under **Administration → Client projects**, create a project and choose its estate
   configuration, for example `energy_estate`.
4. Download the sample export to your computer:
   [Cognos Lineage Input.zip](https://github.com/CloudKatasani/SemanticLift/raw/main/samples/Cognos%20Lineage%20Input.zip)
   (energy, 120 KB), or
   [Cognos Telco Input.zip](https://github.com/CloudKatasani/SemanticLift/raw/main/samples/Cognos%20Telco%20Input.zip)
   (telco, 1.4 MB, used with `telco_estate`).
5. On **Upload & run**, upload it and choose **Run without AI**. Then work through **Strategy &
   approach** and pages 1 to 7.
6. **Demo walkthrough**, at the bottom of the menu, plays a 4-minute narrated tour, which is useful
   for reviewers.

You can now close the terminal tab.

---

## Optional: only let your networks in

This keeps strangers out without any passwords. Only the addresses you list can open SemanticLift;
everyone else gets `403`. Certificate renewals keep working.

1. Ask each reviewer for their address. They can find it at https://checkip.amazonaws.com. Use
   **/32** after a single address, for example `198.51.100.10/32`, or a range from their IT team,
   for example `203.0.113.0/24`. Include your own.
2. Open a terminal (step 1) and edit the site file:

   ```bash
   nano /etc/caddy/sites/semanticlift.caddy
   ```

   On the two lines starting `# @outsiders` and `# respond @outsiders`, delete the `# ` at the
   start. On the `@outsiders` line, replace the example addresses with yours, separated by spaces.
   Save with **Ctrl+O**, **Enter**, then exit with **Ctrl+X**.
3. Check and apply:

   ```bash
   caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && systemctl reload caddy && echo "== ALLOWLIST ON"
   ```

The allowlist applies only to SemanticLift. ADEF is protected by its own access token. Pasting
step 7 again rewrites the site file without the allowlist, so repeat this section afterwards.

## Optional: sign-in with personal tokens

For client work, give each person a personal token. Decisions and the audit trail then carry real
names.

1. Create a token for each person. Run this once per person, and note both values it prints (the
   token for the person, and its hash for the file below):

   ```bash
   /opt/semanticlift/.venv/bin/semlift token
   ```

2. Create the users file. Replace the names and `<hash>` values:

   ```bash
   nano /var/lib/semanticlift/users.yaml
   ```

   ```yaml
   users:
     - name: Priya Shah
       token_sha256: <hash>
       roles: [admin]
     - name: Sam Steward
       token_sha256: <hash>
       projects: {"acme-*": [steward, analyst]}
   ```

3. Lock the file down, turn sign-in on, and restart:

   ```bash
   chown semlift:semlift /var/lib/semanticlift/users.yaml && chmod 600 /var/lib/semanticlift/users.yaml
   echo 'SEMLIFT_USERS_FILE=/var/lib/semanticlift/users.yaml' >> /opt/semanticlift/semanticlift.env
   systemctl restart semanticlift && sleep 5 && curl -s http://127.0.0.1:8300/api/health; echo
   ```

   The health line should now show `"auth_mode":"users"`. Each person pastes their own token on the
   sign-in screen.

To go back to open access, delete the `SEMLIFT_USERS_FILE` line from
`/opt/semanticlift/semanticlift.env` and run `systemctl restart semanticlift`. For single sign-on
(Entra ID, Okta and others) and the full list of roles, see SemanticLift's `docs/DEPLOY_AWS_EC2.md`
(step 12) and `docs/OPERATIONS.md`.

---

## Stopping and starting the instance

SemanticLift, ADEF and Caddy all start by themselves when the instance starts.

- **With an Elastic IP:** both addresses stay the same. Nothing to do.
- **Without one:** the instance gets a new public address. Open a terminal, run `sudo -i`, and
  paste ADEF's step 9 ([deploy-aws-ec2.md](deploy-aws-ec2.md)) and then step 7 of this guide.
  Use the new addresses they print.

## Updating to a new version

Open a terminal (step 1), run `sudo -i`, then:

```bash
cd /opt/semanticlift && git pull --ff-only && .venv/bin/pip install -q ".[ai]" && (cd ui && npm ci --no-audit --no-fund && npm run build) && systemctl restart semanticlift && sleep 10 && systemctl is-active semanticlift
```

The last line should say `active`. Projects in `/var/lib/semanticlift` aren't touched. Take an EBS
snapshot first if the release notes mention changes to stored data.

## Removing SemanticLift

ADEF keeps running. Paste:

```bash
systemctl disable --now semanticlift && rm /etc/systemd/system/semanticlift.service && systemctl daemon-reload
rm /etc/caddy/sites/semanticlift.caddy && caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && systemctl reload caddy
rm -rf /opt/semanticlift /var/lib/semanticlift && userdel semlift
```

This deletes all SemanticLift projects. Take an EBS snapshot first if you want to keep them.

---

## Troubleshooting

Run these in the terminal (after `sudo -i`) to see what's wrong:

```bash
systemctl status semanticlift --no-pager; journalctl -u semanticlift -n 50 --no-pager
```

```bash
journalctl -u caddy -n 50 --no-pager
```

| Symptom | Check |
|---|---|
| `502 Bad Gateway` on the SemanticLift address | Caddy is up but SemanticLift isn't. Run the first troubleshooting command. |
| A blank page or `404` at `/` | The UI wasn't built. Paste step 4 again, then `systemctl restart semanticlift`. |
| Service fails with `ModuleNotFoundError` or a syntax error | The Python environment was made with Python older than 3.11. Run `rm -rf /opt/semanticlift/.venv`, then paste step 4 again. |
| Service fails with `Permission denied` | Something tried to write outside `/var/lib/semanticlift`. Check that `SEMLIFT_HOME=/var/lib/semanticlift/home` is in `/opt/semanticlift/semanticlift.env`, then `systemctl restart semanticlift`. |
| An estate configuration is missing from the drop-down | Copy the YAML file into `/opt/semanticlift/config` and run `systemctl restart semanticlift`. |
| Upload fails with `413` | The site allows 500 MB. Raise `max_size` in `/etc/caddy/sites/semanticlift.caddy`, then `systemctl reload caddy`. |
| A sign-in screen appears although you want open access | One of `SEMLIFT_USERS_FILE`, `SEMLIFT_TRUST_PROXY_HEADERS` or `SEMLIFT_API_TOKEN` is set in `/opt/semanticlift/semanticlift.env`. Remove it, then `systemctl restart semanticlift`. |
| You get `403` from your own network | Your address isn't in the allowlist. Check it at https://checkip.amazonaws.com and update the `@outsiders` line. |
| HTTPS certificate error | `journalctl -u caddy -n 50 --no-pager` shows the Let's Encrypt error. Usually port 80 or 443 is closed in the security group. |
| ADEF stopped working after step 7 | Restore the backup: `ls -d /etc/caddy/backup-*` shows the backups. Copy the newest one back with `cp -a /etc/caddy/backup-<date>/Caddyfile /etc/caddy/Caddyfile`, then `systemctl reload caddy`, and tell whoever supports you. |
| Both apps' addresses stopped working after a restart | The public IP changed. See *Stopping and starting the instance*. |

To watch the logs live, run `journalctl -fu semanticlift -u caddy`, and press **Ctrl+C** to stop.

---

## Notes

- **Backups:** SemanticLift's state is the directory `/var/lib/semanticlift` (projects, decisions,
  audit trails, generated packages). An EBS snapshot of the instance's volume covers it, together
  with ADEF's `/var/lib/adef`.
- **Deploying generated objects to Git:** **Deploy & validate** writes approved objects to a Git
  branch on the instance. To push from the instance, see SemanticLift's `docs/DEPLOY_AWS_EC2.md`
  (step 13). The service account's home is `/var/lib/semanticlift`, so the `.ssh` folder goes there.
- **Live Snowflake checks** use a browser-based sign-in that can't work on a server. Leave
  `SEMLIFT_SNOWFLAKE_*` unset and run those checks in CI.

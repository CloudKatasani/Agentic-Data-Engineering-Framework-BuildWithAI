# Deploying DataCrew- BuildWithAI (ADEF) on AWS EC2 with Caddy, from the AWS console

ADEF runs on the existing EC2 instance at **13.49.239.78**, next to the apps already served there,
at:

**https://agentic-data-engineering-framework.13-49-239-78.sslip.io**

Everything in this guide happens in your web browser. You open the instance's terminal from the
AWS console, then paste one block of commands at a time. Each step says what you should see.
You don't need SSH, a key file, or the AWS command line on your laptop.

It follows the same pattern as the other apps on this instance
(`https://fractional-ai-architecture-office.13-49-239-78.sslip.io`,
`https://enterprise-ai-readiness-navigator.13-49-239-78.sslip.io`): one Caddy on the instance serves
every app on its own sslip.io hostname, each with its own HTTPS certificate.
[sslip.io](https://sslip.io) is a free DNS service that resolves any name containing an IP address to
that address, so you don't need a domain or a DNS record.

```
Internet ──443──▶ Caddy ─┬─▶ fractional-ai-architecture-office…    (existing, unchanged)
                         ├─▶ enterprise-ai-readiness-navigator…    (existing, unchanged)
                         └─▶ agentic-data-engineering-framework…  ──▶ ADEF 127.0.0.1:8200
                                                                      (console + API, one process)
                                                                      └─▶ /var/lib/adef (runs, settings, vault)
```

ADEF is a single Python process that serves both the console and the API. It uses port **8200**,
bound to `127.0.0.1` only. That keeps it clear of 3000/8000 (the existing app) and 3100/8100
(EAIRN). Only Caddy is reachable from outside. No Docker and no Node.js are needed.

**Time:** about 20 minutes, most of it waiting for installs.

> **The access token is not optional here.** ADEF only insists on `ADEF_API_TOKEN` when it listens
> on a public interface. Behind Caddy it listens on `127.0.0.1`, so it would start without one, and
> the console and API would then be open to anyone who has the URL. Step 5 sets the token, and
> step 6 checks it. Don't skip either.

---

## 1. Find the instance in the AWS console

1. Sign in at https://console.aws.amazon.com.
2. In the search box at the top, type **EC2** and open it.
3. Check the **region** at the top right, next to your account name. An address starting with
   `13.49.` is normally in **Europe (Stockholm) eu-north-1**. If the instance isn't listed in step 4,
   switch region and look again.
4. In the left menu, click **Instances**. In the filter box above the list, type `13.49.239.78` and
   press **Enter**. One instance should be listed.
5. Click the **Instance ID** to open its page, and note:
   - **Details** tab: the **Platform** or **AMI name** (Amazon Linux or Ubuntu). You'll need it in step 3.
   - **Security** tab → **Inbound rules**: there should already be rules for ports **80** and **443**,
     because the existing apps use them. You don't need to change anything here.

**Check that the IP address is fixed.** The web address contains `13-49-239-78`, so it breaks if the
address changes. In the left menu, open **Elastic IPs** and look for `13.49.239.78`.
- If it's listed and associated with this instance, it's fixed. Go on.
- If it isn't listed, the address will change the next time the instance is stopped and started.
  The existing apps already depend on it too, so tell the owner of the instance. You can carry on
  with this guide.

---

## 2. Open a terminal on the instance, from the console

On the instance page, click **Connect** at the top right. You'll see several tabs. Use whichever
of these two works.

### Option A: Session Manager (try this first)

1. Open the **Session Manager** tab and click **Connect**.
2. A new browser tab opens with a black terminal. It logs you in as `ssm-user`, and the prompt
   looks like `sh-5.2$`.

If the **Connect** button is greyed out with a message such as *SSM Agent is not online* or *no IAM
role*, the instance isn't set up for Session Manager. Use option B.

### Option B: EC2 Instance Connect

1. Open the **EC2 Instance Connect** tab.
2. Choose **Connect using EC2 Instance Connect** (public IP).
3. The user name is filled in: `ec2-user` on Amazon Linux, `ubuntu` on Ubuntu. Leave it as it is.
4. Click **Connect**. A terminal opens in a new browser tab.

If it fails with *Failed to connect to your instance*, the security group doesn't allow the browser
terminal on port 22. To add that:
1. Back on the instance page, open **Security** → click the security group link (`sg-...`) →
   **Edit inbound rules** → **Add rule**.
2. Set **Type** to **SSH** and **Source** to **Custom**. In the box, type `ec2-instance-connect`
   and choose the list named `com.amazonaws.<region>.ec2-instance-connect`. This lets in only
   AWS's browser terminal, not the whole internet.
3. Click **Save rules**, then try **Connect** again.

### Using the browser terminal

- **Paste:** **Ctrl+Shift+V** on Windows or Linux, **Cmd+V** on Mac. You can also right-click →
  **Paste**. A pasted block runs line by line. If the last line doesn't run, press **Enter**.
- **Copy:** select text with the mouse, then **Ctrl+Shift+C** or **Cmd+C**.
- **Idle disconnects:** the terminal disconnects after about 20 minutes of inactivity. If that
  happens, click **Connect** again, run `sudo -i` (step 3), and carry on from the step you were on.
  Every step can be run again safely.

---

## 3. Become root and check the instance

Switch to the administrator account, so you can paste the rest without `sudo`:

```bash
sudo -i
```

The prompt now ends with `#`. Paste this block:

```bash
echo "--- OS:"; head -2 /etc/os-release
echo "--- Python, git, Caddy:"; python3 --version; python3.11 --version 2>/dev/null; git --version; caddy version
echo "--- Memory:"; free -h
echo "--- Port 8200 in use? (empty = free):"; ss -ltn | grep -E ':8200\b'
echo "--- Names already taken? (empty = free):"; ls -d /opt/adef /var/lib/adef 2>/dev/null; id adef 2>/dev/null
echo "--- Caddy config file:"; systemctl cat caddy | grep -o -- '--config [^ ]*'
```

What to look for:

| Line | Good | If not |
|---|---|---|
| OS | `Amazon Linux 2023` or `Ubuntu 24.04` | Ubuntu 22.04: see step 4 |
| Python | Any line showing **3.11 or later** | Step 4 installs it |
| git | A version number | Step 4 installs it |
| Caddy | A version number | Caddy isn't running here. Stop and check with the owner of the instance |
| Memory | `total` of 4 GB or more under *Mem*, or any *Swap* | Step 4 adds swap |
| Port 8200 | Nothing printed | Pick another port, and change every `8200` in this guide |
| Names | Nothing printed | Use `adef-build` in place of `adef` everywhere in this guide |
| Caddy config | `--config /etc/caddy/Caddyfile` | Use the path it shows in step 7 |

---

## 4. Install what's missing

Paste only the block for your operating system. Each block installs only what's missing, so it's
safe to paste even if some of it is already installed.

**Amazon Linux 2023.** The default `python3` is 3.9, which is too old, so this installs 3.11:

```bash
dnf install -y python3.11 git
```

**Ubuntu 24.04:**

```bash
apt-get update && apt-get install -y python3 python3-venv git
```

**Ubuntu 22.04.** The default Python is 3.10, which is too old:

```bash
apt-get update && apt-get install -y software-properties-common git
add-apt-repository -y ppa:deadsnakes/ppa && apt-get update && apt-get install -y python3.11 python3.11-venv
```

**Swap**, only if step 3 showed less than 4 GB of total memory and no swap. ADEF needs about 1 GB
while it rehearses the pipelines, on top of the apps already running:

```bash
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -h
```

The *Swap* line should now show `2.0Gi`.

---

## 5. Get the code, install it, and create the access token

Paste the whole block. It picks the right Python by itself, and takes 2 to 4 minutes, printing a
lot of `Collecting...` and `Installing...` lines:

```bash
PY=$(command -v python3.11 || command -v python3.12 || command -v python3)
echo "Using $PY ($($PY --version))"
id adef >/dev/null 2>&1 || useradd --system --home-dir /var/lib/adef --shell /usr/sbin/nologin adef
[ -d /opt/adef/.git ] || git clone --depth 1 https://github.com/CloudKatasani/Agentic-Data-Engineering-Framework-BuildWithAI.git /opt/adef
cd /opt/adef
[ -x .venv/bin/python ] || $PY -m venv .venv
.venv/bin/pip install -q --upgrade pip
.venv/bin/pip install -q -r requirements.txt && echo "== INSTALL OK"
umask 077
grep -qs '^ADEF_API_TOKEN=' /opt/adef/.env || echo "ADEF_API_TOKEN=$(openssl rand -hex 24)" >> /opt/adef/.env
chmod 600 /opt/adef/.env && echo "== TOKEN OK"
```

The last two lines should be **`== INSTALL OK`** and **`== TOKEN OK`**.

- If `Using ...` shows Python 3.9 or 3.10, go back to step 4.
- If the repository is private, `git clone` asks for a username and password. Use your GitHub
  username, and a [personal access token](https://github.com/settings/tokens) with read-only
  "Contents" access as the password.

The code and the Python environment stay owned by root, so the service can read them but not
change them. Everything ADEF writes at runtime goes to `/var/lib/adef`.

**Show the access token** (the password the console asks for) and copy it somewhere safe:

```bash
grep ADEF_API_TOKEN /opt/adef/.env
```

Select the long code after `=` and copy it (**Ctrl+Shift+C** / **Cmd+C**).

### Optional: a model key and branding

Without a model key, every agent runs on the offline **Demo Simulator**, and the console says so.
To use Claude, add your key. Replace `your-key` and keep the single quotes:

```bash
echo 'ANTHROPIC_API_KEY=your-key' >> /opt/adef/.env
```

Other names work the same way: `OPENAI_API_KEY`, `GEMINI_API_KEY`, `AZURE_OPENAI_API_KEY` +
`AZURE_OPENAI_ENDPOINT`, `AWS_BEARER_TOKEN_BEDROCK` + `AWS_REGION`. The agent team is chosen from
the keys present (Anthropic only → all-Claude). Instead of putting keys in this file, you can also
add them later in the console under **Providers & API keys**. They're encrypted with a key that ADEF
creates in `/var/lib/adef/master.key`.

For a client audience, you can set the name and tagline shown in the header:

```bash
echo 'ADEF_BRAND_NAME=DataCrew- BuildWithAI' >> /opt/adef/.env
echo 'ADEF_BRAND_TAGLINE=Agentic Data Engineering' >> /opt/adef/.env
```

---

## 6. Start ADEF as a service

Paste the whole block:

```bash
cat > /etc/systemd/system/adef.service <<'EOF'
[Unit]
Description=DataCrew- BuildWithAI (ADEF)
After=network-online.target
Wants=network-online.target

[Service]
User=adef
WorkingDirectory=/opt/adef
EnvironmentFile=/opt/adef/.env
Environment=ADEF_HOME=/var/lib/adef
Environment=PYTHONUNBUFFERED=1
ExecStart=/opt/adef/.venv/bin/python -m adef serve --host 127.0.0.1 --port 8200
Restart=always
StateDirectory=adef
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
systemctl enable --now adef
sleep 10
systemctl is-active adef
```

The last line should say **`active`**. The service also starts by itself whenever the instance
restarts. `StateDirectory=adef` creates `/var/lib/adef`, owned by `adef`, and
`ProtectSystem=strict` keeps the rest of the file system read-only for the service.

Now check that ADEF answers, and that it refuses anyone without the token:

```bash
curl -s http://127.0.0.1:8200/api/health; echo
curl -s -o /dev/null -w "without token: %{http_code} (must be 401)\n" http://127.0.0.1:8200/api/settings
curl -s -o /dev/null -w "with token: %{http_code} (must be 200)\n" -H "Authorization: Bearer $(grep '^ADEF_API_TOKEN=' /opt/adef/.env | cut -d= -f2-)" http://127.0.0.1:8200/api/settings
```

You should see a line starting with `{"ok":true`, then **401**, then **200**.

- If the first line is empty, or the status is `000`, see *Troubleshooting*.
- **If "without token" shows 200, stop.** The token isn't set. Check that
  `grep ADEF_API_TOKEN /opt/adef/.env` prints a line, then run `systemctl restart adef` and check
  again. Don't go on to step 7 until it shows 401.

---

## 7. Add the site to Caddy

The Caddy file already holds the existing apps' sites, so this **adds** a site and doesn't replace
anything. If step 3 showed a different config path, change `/etc/caddy/Caddyfile` on the first line
to that path.

Paste the whole block. It takes a backup, adds the site once, checks the file, and only reloads
Caddy if the check passes:

```bash
CF=/etc/caddy/Caddyfile
cp "$CF" "$CF.bak-$(date +%Y%m%d-%H%M%S)"
grep -q 'agentic-data-engineering-framework.13-49-239-78.sslip.io' "$CF" || cat >> "$CF" <<'EOF'

agentic-data-engineering-framework.13-49-239-78.sslip.io {
    encode gzip
    reverse_proxy 127.0.0.1:8200
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Frame-Options "DENY"
    }
}
EOF
if caddy validate --config "$CF" --adapter caddyfile; then
  systemctl reload caddy && echo "== CADDY RELOADED"
else
  echo "!! Caddyfile check failed. Nothing was reloaded. Restore the backup with:"
  ls -t "$CF".bak-* | head -1 | sed "s|^|   cp |; s|\$| $CF|"
fi
```

The last line should be **`== CADDY RELOADED`**. `reload` applies the change without interrupting the
existing sites.

If you see `!! Caddyfile check failed`, run the `cp` command it prints to put the backup back. The
existing sites keep working, because Caddy wasn't reloaded.

Caddy gets a Let's Encrypt certificate for the new name by itself, within about a minute. Check:

```bash
sleep 60; curl -s https://agentic-data-engineering-framework.13-49-239-78.sslip.io/api/health; echo
```

You should see the same `{"ok":true` line as in step 6, now over HTTPS.

---

## 8. Open it

In a new browser tab, go to:

**https://agentic-data-engineering-framework.13-49-239-78.sslip.io**

Paste the access token from step 5 when the console asks for it. The browser remembers it, so each
browser asks once. Then rehearse:

- **Guardrails → Run suite**: every scenario should pass.
- **New run** → pick an industry → *Use sample export* (Jira) → stack **Local lakehouse** → launch
  and approve the gates. The **Lakehouse** tab shows the data moving through each layer.
- If you added a model key, open **Agents & models** and check that the agents show the expected
  provider rather than "simulated".

For the client walkthrough, follow [DEMO_SCRIPT.md](DEMO_SCRIPT.md).

Also open the other two sites to confirm they still work.

You can now close the terminal tab. If you used option B and added an SSH rule for it in step 2,
you can leave that rule: it lets in only AWS's browser terminal.

---

## Updating to a new version

Open a terminal as in step 2, then:

```bash
sudo -i
```

```bash
cd /opt/adef && git pull && .venv/bin/pip install -q -r requirements.txt && systemctl restart adef && sleep 10 && systemctl is-active adef
```

Runs, settings and saved keys live in `/var/lib/adef`, and an update doesn't touch them.

To start from a clean demo (this deletes all runs, but keeps settings and keys):

```bash
systemctl stop adef && rm -rf /var/lib/adef/runs && systemctl start adef
```

Deleting the whole of `/var/lib/adef` also deletes keys saved in the console, and the vault key
that decrypts them.

## Removing it

```bash
systemctl disable --now adef && rm /etc/systemd/system/adef.service && systemctl daemon-reload
```

Then remove the `agentic-data-engineering-framework...` block from the Caddy file. Edit it with
`nano /etc/caddy/Caddyfile`, then save with **Ctrl+O**, **Enter**, and exit with **Ctrl+X**. Then run
`caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && systemctl reload caddy`.
Finally, delete the files: `rm -rf /opt/adef /var/lib/adef && userdel adef`.

---

## Troubleshooting

Run these in the terminal (after `sudo -i`) to see what's wrong:

```bash
systemctl status adef --no-pager; journalctl -u adef -n 50 --no-pager
```

```bash
journalctl -u caddy -n 50 --no-pager
```

| Symptom | Check |
|---|---|
| **Connect** → Session Manager is greyed out | The instance has no Session Manager role. Use option B in step 2. |
| **Connect** → EC2 Instance Connect fails | Add the SSH rule for `ec2-instance-connect` (step 2, option B). |
| `502 Bad Gateway` in the browser | Caddy is up but ADEF isn't. Run the first troubleshooting command. |
| Service fails with `ModuleNotFoundError` or a syntax error | The Python environment was made with Python older than 3.11. Run `rm -rf /opt/adef/.venv`, finish step 4, then repeat step 5. |
| Service fails with `Permission denied` | Something tried to write outside `/var/lib/adef`. Check that `ADEF_HOME=/var/lib/adef` is in the unit file (step 6), then `systemctl daemon-reload && systemctl restart adef`. |
| The console never asks for a token | `ADEF_API_TOKEN` is missing from `/opt/adef/.env`. Fix it now, because the console is open to anyone: repeat step 5, then `systemctl restart adef`. |
| The console rejects the token | Copy it again with `grep ADEF_API_TOKEN /opt/adef/.env`. In the browser, clearing site data for the URL makes the console ask again. |
| Agents show "simulated" | No key for that provider, or the key failed. Check **Providers & API keys → Test**, or the key line in `/opt/adef/.env`, then `systemctl restart adef`. |
| HTTPS certificate error | The second troubleshooting command shows the Let's Encrypt error. Check that ports 80 and 443 are open in the security group (step 1). |
| The service was killed during a run (the log shows `oom-kill`) | Add swap (step 4). |
| The existing apps broke after step 7 | Run `ls -t /etc/caddy/Caddyfile.bak-* \| head -1` to find the newest backup, then `cp <that file> /etc/caddy/Caddyfile && systemctl reload caddy`. |

To watch the logs live, run `journalctl -fu adef -u caddy`, and press **Ctrl+C** to stop.

---

## Notes

- **One shared access token protects the console.** Treat it like a password, and share it only
  with the demo audience. To rotate it, edit the `ADEF_API_TOKEN` line in `/opt/adef/.env`
  (`nano /opt/adef/.env`), then run `systemctl restart adef`. Every browser is then asked for the
  new one.
- **Backups:** the whole state is the directory `/var/lib/adef` (runs, settings, the encrypted
  vault and its key). An EBS snapshot covers it: in the console, go to **EC2 → Volumes**, select
  the instance's volume, then **Actions → Create snapshot**. Old run archives are not removed
  automatically, so check `du -sh /var/lib/adef` now and then.
- **Synthetic Oracle or Db2 source databases** need Docker and several GB of memory. They are not
  part of this setup. The built-in SQLite sources cover the demo. See
  [deploy/ec2/README.md](../deploy/ec2/README.md) for a dedicated instance with Docker.
- **A dedicated instance instead of a shared one:** see
  [deploy/ec2/FIRST_TIME_DEMO_GUIDE.md](../deploy/ec2/FIRST_TIME_DEMO_GUIDE.md) (browser only) or
  [deploy/ec2/README.md](../deploy/ec2/README.md) (Docker, SSM Parameter Store).

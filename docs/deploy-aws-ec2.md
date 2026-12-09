# Deploying DataCrew- BuildWithAI (ADEF) on AWS EC2 with Caddy

ADEF runs on the existing EC2 instance at **13.49.239.78**, next to the apps already served there,
at:

**https://agentic-data-engineering-framework.13-49-239-78.sslip.io**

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

All commands are run in a **Session Manager** shell on the instance.

> **The access token is not optional here.** ADEF only insists on `ADEF_API_TOKEN` when it listens
> on a public interface. Behind Caddy it listens on `127.0.0.1`, so it would start without one, and
> the console and API would then be open to anyone who has the URL. Step 3 sets the token. Don't
> skip it.

---

## 0. Check the instance

Session Manager logs you in as `ssm-user` in a basic `sh` shell. Switch to root so you can paste the
rest without `sudo`:

```bash
sudo -i
```

Confirm port 8200 is free and that the names used below are not taken. This should print nothing:

```bash
ss -ltn | grep -E ':8200\b'; ls -d /opt/adef /var/lib/adef 2>/dev/null; id adef 2>/dev/null
```

If the port is taken, pick another and change every `8200` below to match. If `/opt/adef` or the
user `adef` already exist (for example from another ADEF-based app), use different names, such as
`/opt/adef-build` and `adef-build`, throughout.

Check what is already installed:

```bash
head -2 /etc/os-release
python3 --version; git --version; caddy version; free -h
```

You need **Python 3.11 or later** and **git**: the Build agent commits generated code to a
run-local git repository. Caddy is already there, since it serves the existing apps. The security
group already allows ports 80 and 443 for the same reason.

---

## 1. Install anything missing

Skip whatever step 0 showed is already installed at the right version.

**Amazon Linux 2023:** its default `python3` is 3.9, which is too old. Install 3.11 and use
`python3.11` in place of `python3` in step 2:

```bash
dnf install -y python3.11 git
```

**Ubuntu 24.04** (Python 3.12):

```bash
apt-get update && apt-get install -y python3 python3-venv git
```

On Ubuntu 22.04 the default is Python 3.10, which is too old. Install `python3.11` and
`python3.11-venv` from the deadsnakes PPA and use `python3.11` in step 2.

**Memory.** ADEF itself needs about 1 GB while it rehearses the three pipelines on the lakehouse.
With EAIRN and the existing app on the same instance, add swap if `free -h` shows less than 4 GB
of total memory and there is no swap yet:

```bash
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

---

## 2. Get the code and install it

```bash
useradd --system --home-dir /var/lib/adef --shell /usr/sbin/nologin adef
git clone --depth 1 https://github.com/CloudKatasani/Agentic-Data-Engineering-Framework-BuildWithAI.git /opt/adef
cd /opt/adef
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

The code and the virtual environment stay owned by root, so the service can read them but not
change them. Everything ADEF writes at runtime goes to `/var/lib/adef` (step 4).

If the repository is private, Git asks for a username and password: use your GitHub username and a
[personal access token](https://github.com/settings/tokens) as the password. Read-only "Contents"
access is enough.

The install takes 2 to 4 minutes. It pulls DuckDB, Delta Lake, PyIceberg and PyArrow as
pre-built wheels.

---

## 3. Settings and secrets

```bash
umask 077
cat > /opt/adef/.env <<EOF
ADEF_API_TOKEN=$(openssl rand -hex 24)
EOF
chmod 600 /opt/adef/.env
```

That token is the password the console asks for. Read it whenever you need it with:

```bash
grep ADEF_API_TOKEN /opt/adef/.env
```

*Optional:* add a model key on its own line in the same file, for example
`ANTHROPIC_API_KEY=your-key`. The agent team is chosen from the keys present (Anthropic only →
all-Claude). Other names are `OPENAI_API_KEY`, `GEMINI_API_KEY`, `AZURE_OPENAI_API_KEY` +
`AZURE_OPENAI_ENDPOINT`, `AWS_BEARER_TOKEN_BEDROCK` + `AWS_REGION` (see `.env.example`). Without a
key, every agent runs on the offline Demo Simulator, and the console says so. You can also add keys
later in the console under **Providers & API keys**. They are encrypted with a key that ADEF
generates in `/var/lib/adef/master.key` on first start.

Optional branding for a client audience: `ADEF_BRAND_NAME=...` and `ADEF_BRAND_TAGLINE=...`.

---

## 4. Run it as a service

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
```

`StateDirectory=adef` creates `/var/lib/adef`, owned by `adef`, and `ProtectSystem=strict` keeps
the rest of the file system read-only for the service.

Check that it's answering. The first command needs no token, and the second must be refused without
one:

```bash
curl -s http://127.0.0.1:8200/api/health; echo
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8200/api/settings    # expect 401
```

If the second command prints `200`, the token is not set: check `/opt/adef/.env` and run
`systemctl restart adef`.

---

## 5. Add the site to Caddy

The Caddyfile already holds the existing apps' sites, so **add to it, don't replace it**. Take a
backup, then append the new site block:

```bash
cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak

cat >> /etc/caddy/Caddyfile <<'EOF'

agentic-data-engineering-framework.13-49-239-78.sslip.io {
    encode gzip
    reverse_proxy 127.0.0.1:8200
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Frame-Options "DENY"
    }
}
EOF
```

Check the file, then reload. `reload` applies the change without dropping the existing sites:

```bash
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
systemctl reload caddy
```

If `validate` reports an error, put the backup back with
`cp /etc/caddy/Caddyfile.bak /etc/caddy/Caddyfile` and don't reload. If Caddy on this instance runs
from a different config file (`systemctl cat caddy` shows the path after `--config`), append to that
file instead.

Caddy gets a Let's Encrypt certificate for the new name on its own, within about a minute.

---

## 6. Open it

**https://agentic-data-engineering-framework.13-49-239-78.sslip.io**

Paste the access token from step 3 when the console asks for it. The browser keeps it, so you're
asked once per browser. Then:

- **Guardrails → Run suite**: every scenario should pass.
- **New run** → pick an industry → *Use sample export* (Jira) → stack **Local lakehouse** → launch
  and approve the gates. The **Lakehouse** tab shows the data moving through each layer.
- With a model key, open **Agents & models** and check that the agents show the expected provider
  rather than "simulated".

For the client walkthrough, follow [DEMO_SCRIPT.md](DEMO_SCRIPT.md).

The existing apps keep working as before.

---

## Updating to a new version

```bash
sudo -i
cd /opt/adef && git pull
.venv/bin/pip install -r requirements.txt
systemctl restart adef
```

Runs, settings and saved keys live in `/var/lib/adef` and are not touched by an update. To start
from a clean demo, run
`systemctl stop adef && rm -rf /var/lib/adef/runs && systemctl start adef`. Deleting the whole of
`/var/lib/adef` also deletes keys saved in the console and the vault key that decrypts them.

---

## Troubleshooting

| Symptom | Check |
|---|---|
| `502 Bad Gateway` | Caddy is up but ADEF isn't: `systemctl status adef`, `journalctl -u adef -n 50`. |
| Service fails with `ModuleNotFoundError` or a syntax error | The venv was made with a Python older than 3.11. Remove `/opt/adef/.venv` and repeat step 2 with `python3.11`. |
| Service fails with `Permission denied` | Something tried to write outside `/var/lib/adef`. Check that `ADEF_HOME=/var/lib/adef` is in the unit file, then `systemctl daemon-reload && systemctl restart adef`. |
| Console never asks for a token | `ADEF_API_TOKEN` is missing from `/opt/adef/.env`. Fix it now: the console is open to anyone. |
| Console rejects the token | Copy it again from `grep ADEF_API_TOKEN /opt/adef/.env`. In the browser, clearing site data for the URL makes the console ask again. |
| Agents show "simulated" | No key for that provider, or the key failed. Check **Providers & API keys → Test**, or the key line in `/opt/adef/.env` followed by `systemctl restart adef`. |
| HTTPS certificate error | `journalctl -u caddy -n 50` shows the Let's Encrypt error. |
| Service killed during a run (`journalctl` shows `oom-kill`) | Add swap (step 1). |
| Existing apps broke after step 5 | `cp /etc/caddy/Caddyfile.bak /etc/caddy/Caddyfile && systemctl reload caddy`. |

Live logs: `journalctl -fu adef -u caddy`.

---

## Notes

- **Keep the IP fixed.** The hostname contains `13-49-239-78`. If that is an Elastic IP, it never
  changes. If it isn't, the address changes every time the instance stops and starts. Attach an
  Elastic IP to avoid that.
- **One shared access token protects the console.** Treat it like a password and share it only with
  the demo audience. To rotate it, edit `/opt/adef/.env` and run `systemctl restart adef`. Every
  browser is then asked for the new one.
- **Backups:** the whole state is the directory `/var/lib/adef` (runs, settings, the encrypted
  vault and its key). An EBS snapshot of the volume covers it. Old run archives are not removed
  automatically, so check `du -sh /var/lib/adef` now and then.
- **Synthetic Oracle or Db2 source databases** need Docker and several GB of memory. They are not
  part of this setup. The built-in SQLite sources cover the demo. See
  [deploy/ec2/README.md](../deploy/ec2/README.md) for a dedicated instance with Docker.
- **A dedicated instance instead of a shared one:** see
  [deploy/ec2/FIRST_TIME_DEMO_GUIDE.md](../deploy/ec2/FIRST_TIME_DEMO_GUIDE.md) (browser only) or
  [deploy/ec2/README.md](../deploy/ec2/README.md) (Docker, SSM Parameter Store).

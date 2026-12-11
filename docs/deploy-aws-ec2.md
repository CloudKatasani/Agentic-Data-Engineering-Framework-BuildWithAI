# Deploying DataCrew- BuildWithAI (ADEF) on AWS EC2 with Caddy, from the AWS console

ADEF runs on its own EC2 instance, **buildwithai-datacrew**, at:

**https://buildwithai-datacrew.13-61-11-253.sslip.io**

| Instance | Value |
|---|---|
| Name | `buildwithai-datacrew` |
| Instance ID | `i-0466d388cee7b81bd` |
| Region / zone | Europe (Stockholm) `eu-north-1`, zone `eu-north-1b` |
| Type | `t3.large` (2 vCPU, 8 GB) |
| Public IPv4 address | `13.61.11.253` (**not** an Elastic IP yet; see step 2) |

Everything in this guide happens in your web browser. You open the instance's terminal from the
AWS console, then paste one block of commands at a time. Each step says what you should see.
You don't need SSH, a key file, or the AWS command line on your laptop.

It follows the same pattern as the other apps in this account (for example
`https://fractional-ai-architecture-office.13-49-239-78.sslip.io` on `arch-office`): Caddy serves the
app on an sslip.io hostname, with an automatic HTTPS certificate.
[sslip.io](https://sslip.io) is a free DNS service that resolves any name containing an IP address to
that address, so you don't need a domain or a DNS record.

```
Internet ──443──▶ Caddy ──▶ ADEF 127.0.0.1:8200  (console + API, one process)
  (80 for the            └─▶ /var/lib/adef      (runs, settings, encrypted vault)
   certificate)
```

ADEF is a single Python process that serves both the console and the API. It listens on
`127.0.0.1:8200` only, so only Caddy is reachable from outside. No Docker and no Node.js are needed.

**Time:** about 25 minutes, most of it waiting for installs.

> **The access token is not optional here.** ADEF only insists on `ADEF_API_TOKEN` when it listens
> on a public interface. Behind Caddy it listens on `127.0.0.1`, so it would start without one, and
> the console and API would then be open to anyone who has the URL. Step 7 sets the token, and
> step 8 checks it. Don't skip either. If you later want reviewers to open the link without a
> token, turn it off on purpose, for a limited time, as described in
> [Sharing with reviewers without a token](#sharing-with-reviewers-without-a-token).

---

## 1. Find the instance in the AWS console

1. Sign in at https://console.aws.amazon.com.
2. At the top right, set the region to **Europe (Stockholm) eu-north-1**.
3. In the search box at the top, type **EC2** and open it. In the left menu, click **Instances**.
4. Click **buildwithai-datacrew**, then its **Instance ID** (`i-0466d388cee7b81bd`). The instance's
   page opens.
5. If **Instance state** isn't **Running**, choose **Instance state → Start instance**. Wait until
   **Status check** shows **3/3 checks passed**.
6. On the **Details** tab, note the **Platform** or **AMI name** (Amazon Linux or Ubuntu). You'll need
   it in step 6.

---

## 2. Give the instance a fixed address (strongly recommended)

The web address contains the instance's IP address. `13.61.11.253` is a temporary address: AWS
gives the instance a **new** one every time it's stopped and started, and the web address then
stops working. The other demo instances in this account (`adpm-server`, `arch-office`, `TE_demo`)
use an Elastic IP for this reason.

### 2a. Create (allocate) the Elastic IP

1. Check that the region at the top right is still **Europe (Stockholm) eu-north-1**. An Elastic IP
   can only be attached to an instance in the same region.
2. In the EC2 left menu, under **Network & Security**, click **Elastic IPs**. You'll see the
   addresses already used by `adpm-server`, `arch-office` and `TE_demo`.
3. Click the orange **Allocate Elastic IP address** button at the top right.
4. On the **Allocate Elastic IP address** page:
   - **Network border group:** leave `eu-north-1`.
   - **Public IPv4 address pool:** leave **Amazon's pool of IPv4 addresses**.
   - **Tags** (optional, recommended): click **Add new tag**, set **Key** to `Name` and **Value**
     to `buildwithai-datacrew`. This makes the address easy to recognise in the list later.
5. Click **Allocate**. A green banner says *Elastic IP address allocated successfully*, and the
   new address appears in the list, with an empty **Associated instance ID**.

### 2b. Attach (associate) it to buildwithai-datacrew

1. In the green banner, click **Associate this Elastic IP address**. Or tick the new address in the
   list and choose **Actions → Associate Elastic IP address**.
2. On the **Associate Elastic IP address** page:
   - **Resource type:** **Instance**.
   - **Instance:** click the box and choose `buildwithai-datacrew` (`i-0466d388cee7b81bd`). Check
     the ID: the list also shows the other instances.
   - **Private IP address:** click the box and choose the only address shown.
   - **Allow this Elastic IP address to be reassociated:** leave it unticked.
3. Click **Associate**. A green banner says *Elastic IP address associated successfully*.

### 2c. Check it

1. In the left menu, click **Instances**. On the `buildwithai-datacrew` row, the **Elastic IP**
   column now shows the new address, and **Public IPv4 address** shows the same address.
2. Write the address down, with dots replaced by dashes. For example, `13.60.1.2` becomes
   `13-60-1-2`. Your web address will be
   `https://buildwithai-datacrew.<address-with-dashes>.sslip.io`.

What changes:
- `13.61.11.253` is released and no longer reaches this instance. Use the Elastic IP from now on.
- If a browser terminal (step 4) was already open, it may disconnect. Click **Connect** again.
- You don't need to edit any commands in this guide: they read the current address from the
  instance, and step 9 prints the exact URL.
- If you already completed step 9 with the old address, paste step 9 again to switch Caddy and the
  certificate to the new hostname.

**Cost:** an Elastic IP attached to a running instance costs about USD 3.60 a month (USD 0.005 an
hour), the same as any public IPv4 address. You're also charged at the same rate while the instance
is stopped, or if the address isn't attached to anything.

**When the project is over**, release the address, or you'll keep paying for it. In **Elastic IPs**,
tick it, then choose **Actions → Disassociate Elastic IP address** → **Disassociate**, then
**Actions → Release Elastic IP addresses** → **Release**. A released address can't be recovered.

If you skip this step, the setup still works, but after every stop and start you must repeat
step 9 and use the new URL it prints.

---

## 3. Open ports 80 and 443

Caddy needs both ports open to the internet. Port 443 serves the site, and Let's Encrypt connects
on port 80 to check the certificate request.

1. On the instance's page, open the **Security** tab and click the security group link (`sg-...`).
2. Click **Edit inbound rules**.
3. If there's no rule of type **HTTP**: click **Add rule**, set **Type** to **HTTP** and **Source**
   to **Anywhere-IPv4**.
4. If there's no rule of type **HTTPS**: click **Add rule**, set **Type** to **HTTPS** and **Source**
   to **Anywhere-IPv4**.
5. If there's a rule for port **8000** (left over from the Docker guide), you can delete it. The
   console is reached through HTTPS from now on.
6. Click **Save rules**.

Ports 80 and 443 must be open to everyone for the certificate to be issued. The access token
protects the console itself.

---

## 4. Open a terminal on the instance, from the console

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
1. Go to **Security** → the security group link → **Edit inbound rules** → **Add rule**.
2. Set **Type** to **SSH** and **Source** to **Custom**. In the box, type `ec2-instance-connect`
   and choose `com.amazonaws.eu-north-1.ec2-instance-connect`. This lets in only AWS's browser
   terminal, not the whole internet.
3. Click **Save rules**, then try **Connect** again.

### Using the browser terminal

- **Paste:** **Ctrl+Shift+V** on Windows or Linux, **Cmd+V** on Mac. You can also right-click →
  **Paste**. A pasted block runs line by line. If the last line doesn't run, press **Enter**.
- **Copy:** select text with the mouse, then **Ctrl+Shift+C** or **Cmd+C**.
- **Idle disconnects:** the terminal disconnects after about 20 minutes of inactivity. If that
  happens, click **Connect** again, run `sudo -i` (step 5), and carry on from the step you were on.
  Every step can be run again safely.

---

## 5. Become root and check the instance

Switch to the administrator account, so you can paste the rest without `sudo`:

```bash
sudo -i
```

The prompt now ends with `#`. Paste this block:

```bash
T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
echo "--- Public IP: $(curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/public-ipv4)"
echo "--- OS:"; head -2 /etc/os-release
echo "--- Python:"; python3 --version; python3.11 --version 2>/dev/null
echo "--- git:"; git --version 2>/dev/null || echo "not installed"
echo "--- Caddy:"; caddy version 2>/dev/null || echo "not installed"
echo "--- Memory:"; free -h | head -2
echo "--- Ports 80/443/8200 in use? (empty = free):"; ss -ltnp | grep -E ':(80|443|8200)\b'
echo "--- Existing ADEF install? (empty = none):"; ls -d /opt/adef /var/lib/adef 2>/dev/null; docker ps --format '{{.Names}}' 2>/dev/null
```

What to look for:

| Line | Good | If not |
|---|---|---|
| Public IP | `13.61.11.253`, or your Elastic IP from step 2 | Empty: the instance has no public address. Check step 2. |
| OS | `Amazon Linux 2023`, `Ubuntu 24.04` or `Ubuntu 22.04` | Other systems: adapt step 6 |
| Python | Any line showing **3.11 or later** | Step 6 installs it |
| git, Caddy | A version, or `not installed` | Step 6 installs what's missing |
| Ports | Nothing printed | If something is listening on 80 or 443, see the box below |
| Existing ADEF install | Nothing printed | See the box below |

> **Already set up with Docker?** If the last line shows `/opt/adef` together with a Docker
> container such as `adef-adef-1`, this instance was launched with `deploy/ec2/user-data.sh` (the
> Docker guide), and ADEF is already running. Don't continue with step 6. Instead, follow
> [Already running in Docker](#already-running-in-docker-the-short-way) at the end of this guide,
> which adds HTTPS in one paste.

---

## 6. Install Python, git and Caddy

Paste only the block for your operating system. Each block installs only what's missing, so it's
safe to paste even if some of it is already installed.

**Amazon Linux 2023.** The default `python3` is 3.9, which is too old, so this installs 3.11:

```bash
dnf install -y python3.11 git
```

**Ubuntu 24.04:**

```bash
apt-get update && apt-get install -y python3 python3-venv git curl
```

**Ubuntu 22.04.** The default Python is 3.10, which is too old:

```bash
apt-get update && apt-get install -y software-properties-common git curl
add-apt-repository -y ppa:deadsnakes/ppa && apt-get update && apt-get install -y python3.11 python3.11-venv
```

**Caddy** (every operating system). Paste the whole block. It downloads the official Caddy binary
and sets it up as a service. Caddy starts in step 9, once it has a site to serve:

```bash
if ! command -v caddy >/dev/null; then
  ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
  curl -fsSL "https://caddyserver.com/api/download?os=linux&arch=$ARCH" -o /usr/bin/caddy
  chmod 755 /usr/bin/caddy
fi
getent group caddy >/dev/null || groupadd --system caddy
id caddy >/dev/null 2>&1 || useradd --system --gid caddy --create-home --home-dir /var/lib/caddy --shell /usr/sbin/nologin caddy
mkdir -p /etc/caddy && touch /etc/caddy/Caddyfile
[ -f /etc/systemd/system/caddy.service ] || [ -f /lib/systemd/system/caddy.service ] || cat > /etc/systemd/system/caddy.service <<'EOF'
[Unit]
Description=Caddy
After=network.target network-online.target
Requires=network-online.target

[Service]
Type=notify
User=caddy
Group=caddy
ExecStart=/usr/bin/caddy run --environ --config /etc/caddy/Caddyfile
ExecReload=/usr/bin/caddy reload --config /etc/caddy/Caddyfile --force
TimeoutStopSec=5s
LimitNOFILE=1048576
PrivateTmp=true
ProtectSystem=full
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable caddy
caddy version && echo "== CADDY INSTALLED"
```

The last line should be **`== CADDY INSTALLED`**. If the download fails, open
https://caddyserver.com/download in your own browser to check that the site is up, then paste the
block again.

**Memory.** A `t3.large` has 8 GB, which is plenty, so you don't need swap. If you moved to a
smaller instance type with less than 4 GB, add swap:

```bash
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

---

## 7. Get the code, install it, and create the access token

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

- If `Using ...` shows Python 3.9 or 3.10, go back to step 6.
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

## 8. Start ADEF as a service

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
  again. Don't go on to step 9 until it shows 401.

---

## 9. Put Caddy in front with HTTPS

This block reads the instance's current public address and builds the hostname from it
(`buildwithai-datacrew.13-61-11-253.sslip.io`, or the Elastic IP from step 2). Each app on the
instance gets its own Caddy site file in `/etc/caddy/sites/`, and the main Caddy file only loads
those files. The block writes ADEF's site file, checks the configuration, and starts or reloads
Caddy only if the check passes. Paste the whole block:

```bash
T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
IP=$(curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/public-ipv4)
HOST="buildwithai-datacrew.${IP//./-}.sslip.io"
echo "Public IP: $IP  ->  https://$HOST"
CF=/etc/caddy/Caddyfile
mkdir -p /etc/caddy/sites
[ -s "$CF" ] && cp "$CF" "$CF.bak-$(date +%Y%m%d-%H%M%S)"
cat > /etc/caddy/sites/adef.caddy <<EOF
# DataCrew- BuildWithAI (ADEF). Written by docs/deploy-aws-ec2.md step 9.
$HOST {
    encode gzip
    reverse_proxy 127.0.0.1:8200
    header {
        Strict-Transport-Security "max-age=31536000"
        X-Frame-Options "DENY"
    }
}
EOF
echo 'import /etc/caddy/sites/*.caddy' > "$CF"
if caddy validate --config "$CF" --adapter caddyfile >/dev/null; then
  systemctl reload-or-restart caddy && echo "== CADDY RUNNING. Open: https://$HOST"
else
  echo "!! Caddy check failed; Caddy was not reloaded. Details:"; caddy validate --config "$CF" --adapter caddyfile
fi
```

The last line should be **`== CADDY RUNNING. Open: https://buildwithai-datacrew....sslip.io`**.
Copy that address.

This step rewrites only ADEF's own site file, so other apps' site files in `/etc/caddy/sites/` are
kept. Any earlier main Caddy file is kept as `/etc/caddy/Caddyfile.bak-<date>`. To add another app,
give it its own file in `/etc/caddy/sites/`. For example,
[deploy-aws-ec2-semanticlift.md](deploy-aws-ec2-semanticlift.md) adds SemanticLift this way.

Caddy gets a Let's Encrypt certificate for the hostname by itself, within about a minute. Check:

```bash
sleep 60; curl -s "https://$HOST/api/health"; echo
```

You should see the same `{"ok":true` line as in step 8, now over HTTPS. If you get a certificate
error, check step 3 (ports 80 and 443), then see *Troubleshooting*.

---

## 10. Open it

In a new browser tab, go to the address step 9 printed. Without an Elastic IP, that's:

**https://buildwithai-datacrew.13-61-11-253.sslip.io**

Paste the access token from step 7 when the console asks for it. The browser remembers it, so each
browser asks once. Then rehearse:

- **Guardrails → Run suite**: every scenario should pass.
- **New run** → pick an industry → *Use sample export* (Jira) → stack **Local lakehouse** → launch
  and approve the gates. The **Lakehouse** tab shows the data moving through each layer.
- If you added a model key, open **Agents & models** and check that the agents show the expected
  provider rather than "simulated".

For the client walkthrough, follow [DEMO_SCRIPT.md](DEMO_SCRIPT.md).

You can now close the terminal tab.

---

## Sharing with reviewers without a token

Everyone who opens the link is asked for the access token once per browser. To let reviewers open
the link directly, with no prompt, turn the token off. The console has no way to take the token
from the link itself, so turning it off is the only way to remove the prompt.

> **Know what this opens up.** Without the token, anyone who has the link can use the whole
> console, and the link doesn't stay private. Every HTTPS certificate is published in public
> certificate logs that automated scanners watch, so expect strangers to find the address within
> days. They could:
> - **Spend your model credits**, by starting runs with any API key saved in the console or in
>   `/opt/adef/.env`.
> - **Change the setup**: settings, agent bindings, integrations, and other people's runs.
>
> The demo data is synthetic, so nothing confidential is exposed. Model spending is the real risk.
> Keep the token off only for the review period, and take the precautions below.

### Before you turn it off

- **Cap model spending.** If you added an Anthropic key, set a monthly spend limit in the Anthropic
  Console (**Settings → Limits**). Do the same with any other provider whose key you added.
  Simpler still, run the review on the offline **Demo Simulator** by removing the key lines from
  `/opt/adef/.env` and the keys in **Providers & API keys**. The console then labels every stage
  as simulated.
- **Optional, if reviewers are on known networks: limit who can reach the site.** In the security
  group (step 3), edit the **HTTPS** rule and change **Source** from Anywhere to a reviewer's
  address, written as `x.x.x.x/32`. Reviewers can find their address at
  https://checkip.amazonaws.com. Add one HTTPS rule per reviewer, including one for yourself
  (**My IP**). Leave the **HTTP** rule open to Anywhere, so Caddy can keep renewing the certificate.
  The security group applies to every app on the instance, SemanticLift included.

### Turn the token off

Open a terminal (step 4), then:

```bash
sudo -i
```

Paste this block. It comments out the token line (so you can turn it back on with the same value),
restarts ADEF, and checks the result:

```bash
sed -i 's/^ADEF_API_TOKEN=/#ADEF_API_TOKEN=/' /opt/adef/.env
systemctl restart adef && sleep 10
curl -s -o /dev/null -w "without token: %{http_code} (expect 200 = open to reviewers)\n" http://127.0.0.1:8200/api/settings
```

The last line should show **200**. Reload the page in your browser: there's no prompt. Reviewers can
now open the link directly.

While the token is off, the step 8 check for **401** shows **200**, which is expected.

### Turn the token back on after the review

Paste this block. It restores the same token, so browsers that saved it before keep working:

```bash
sed -i 's/^#ADEF_API_TOKEN=/ADEF_API_TOKEN=/' /opt/adef/.env
systemctl restart adef && sleep 10
curl -s -o /dev/null -w "without token: %{http_code} (expect 401 = protected again)\n" http://127.0.0.1:8200/api/settings
```

The last line should show **401**. If the token was ever shared beyond the reviewers, create a new
one instead: delete the commented line with `sed -i '/^#ADEF_API_TOKEN=/d' /opt/adef/.env`, then
paste the last three lines of step 7 and run `systemctl restart adef`.

Also restore what you changed for the review: set the **HTTPS** rule's source back to Anywhere if
you limited it, and add the model keys back if you removed them.

**Docker setup:** this section applies only to the setup in this guide. The Docker setup (see
[Already running in Docker](#already-running-in-docker-the-short-way)) refuses to start without a
token, so the token can't be turned off there.

---

## Stopping and starting between demos

To stop paying for the instance between demos, open **EC2 → Instances**, select
`buildwithai-datacrew`, then **Instance state → Stop instance**. ADEF and Caddy start by themselves
when you start the instance again.

- **With an Elastic IP (step 2):** the address and URL stay the same. Nothing else to do.
- **Without one:** the instance gets a new public address. Open a terminal (step 4), run `sudo -i`,
  then paste step 9 again. Use the new URL it prints. If SemanticLift is also on this instance,
  paste its Caddy step as well
  ([deploy-aws-ec2-semanticlift.md](deploy-aws-ec2-semanticlift.md), step 7).

---

## Already running in Docker (the short way)

Use this only if step 5 showed that ADEF was installed by `deploy/ec2/user-data.sh` (Docker). The
repository's Docker setup includes Caddy, so HTTPS is one paste. Ports 80 and 443 must be open
(step 3).

```bash
T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
IP=$(curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/public-ipv4)
HOST="buildwithai-datacrew.${IP//./-}.sslip.io"
cd /opt/adef && sed -i '/^DOMAIN=/d' .env && echo "DOMAIN=$HOST" >> .env
docker compose --profile https up -d && echo "== Open: https://$HOST"
echo "Access token:"; grep ADEF_API_TOKEN /opt/adef/.env
```

Without an Elastic IP, paste this block again after every stop and start.

---

## Updating to a new version

Open a terminal (step 4), then:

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

---

## Troubleshooting

Run these in the terminal (after `sudo -i`) to see what's wrong:

```bash
systemctl status adef --no-pager; journalctl -u adef -n 50 --no-pager
```

```bash
systemctl status caddy --no-pager; journalctl -u caddy -n 50 --no-pager
```

| Symptom | Check |
|---|---|
| The URL doesn't load at all | Is the instance running? Is the URL's IP still the instance's **Public IPv4 address**? Without an Elastic IP, it changes on every start: paste step 9 again. Are ports 80 and 443 open (step 3)? |
| **Connect** → Session Manager is greyed out | The instance has no Session Manager role. Use option B in step 4. |
| **Connect** → EC2 Instance Connect fails | Add the SSH rule for `ec2-instance-connect` (step 4, option B). |
| `502 Bad Gateway` in the browser | Caddy is up but ADEF isn't. Run the first troubleshooting command. |
| HTTPS certificate error | The second troubleshooting command shows the Let's Encrypt error. Usually port 80 or 443 is closed (step 3). |
| Caddy won't start: `address already in use` | Something else is on port 80 or 443, often the Docker setup's Caddy. Run `docker ps`, and if it shows `caddy`, use [Already running in Docker](#already-running-in-docker-the-short-way) instead. |
| Service fails with `ModuleNotFoundError` or a syntax error | The Python environment was made with Python older than 3.11. Run `rm -rf /opt/adef/.venv`, finish step 6, then repeat step 7. |
| Service fails with `Permission denied` | Something tried to write outside `/var/lib/adef`. Check that `ADEF_HOME=/var/lib/adef` is in the unit file (step 8), then `systemctl daemon-reload && systemctl restart adef`. |
| The console never asks for a token | If you turned it off for a review, that's expected (see [Sharing with reviewers without a token](#sharing-with-reviewers-without-a-token)). Otherwise `ADEF_API_TOKEN` is missing from `/opt/adef/.env`. Fix it now, because the console is open to anyone: repeat step 7, then `systemctl restart adef`. |
| The console rejects the token | Copy it again with `grep ADEF_API_TOKEN /opt/adef/.env`. In the browser, clearing site data for the URL makes the console ask again. |
| Agents show "simulated" | No key for that provider, or the key failed. Check **Providers & API keys → Test**, or the key line in `/opt/adef/.env`, then `systemctl restart adef`. |

To watch the logs live, run `journalctl -fu adef -u caddy`, and press **Ctrl+C** to stop.

---

## Notes

- **One shared access token protects the console.** Treat it like a password, and share it only
  with the demo audience. To rotate it, edit the `ADEF_API_TOKEN` line in `/opt/adef/.env`
  (`nano /opt/adef/.env`, then **Ctrl+O**, **Enter**, **Ctrl+X**), then run
  `systemctl restart adef`. Every browser is then asked for the new one.
- **Backups:** the whole state is the directory `/var/lib/adef` (runs, settings, the encrypted
  vault and its key). An EBS snapshot covers it: in the console, go to **EC2 → Volumes**, select
  the volume attached to `i-0466d388cee7b81bd`, then **Actions → Create snapshot**. Old run archives
  are not removed automatically, so check `du -sh /var/lib/adef` now and then.
- **Cost:** a `t3.large` in Stockholm is roughly USD 0.09 an hour while running, plus storage and the
  public IPv4 address. Stop it between demos (see above).
- **Synthetic Oracle or Db2 source databases** need Docker and several GB of memory. They are not
  part of this setup. The built-in SQLite sources cover the demo. See
  [deploy/ec2/README.md](../deploy/ec2/README.md) for the Docker setup.
- **Other guides:** [deploy/ec2/FIRST_TIME_DEMO_GUIDE.md](../deploy/ec2/FIRST_TIME_DEMO_GUIDE.md)
  launches a new instance with Docker (browser only, plain HTTP on port 8000), and
  [deploy/ec2/README.md](../deploy/ec2/README.md) uses Docker with SSM Parameter Store.
  [deploy-aws-ec2-semanticlift.md](deploy-aws-ec2-semanticlift.md) adds SemanticLift to this
  instance, behind the same Caddy.

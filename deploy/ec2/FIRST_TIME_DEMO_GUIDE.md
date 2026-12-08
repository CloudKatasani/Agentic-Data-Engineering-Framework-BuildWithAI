# Run the DataCrew demo on AWS: first-time guide

This guide takes you from no AWS experience to the DataCrew console running on a server in
the cloud, ready for a client demo. You only need a web browser. You don't need to install
anything on your computer or use a command line on your laptop.

**Time:** about 30 minutes, plus a possible wait for a new AWS account to be activated.
**Cost:** about USD 2 per day while the server is running (USD 0.08 per hour), plus any AI model
usage. When it's switched off, storage costs about USD 2.40 per month. Part 7 shows how to switch it off.

> These steps follow the repository's setup script (`deploy/ec2/user-data.sh`). The script has
> been read and checked, but this exact walkthrough hasn't been run against a live AWS account.
> Do a full rehearsal at least a day before the client demo.

---

## Words you will see

| Word | What it means here |
|---|---|
| **AWS console** | The AWS website where you click to create things. Sign in at https://console.aws.amazon.com |
| **Region** | The city or area where your server runs, for example *US East (N. Virginia)*. It's shown at the top right of the console. Always use the same one. |
| **EC2** | The AWS service that rents you a server (a "virtual machine"). |
| **Instance** | One server you rented from EC2. |
| **Security group** | The firewall for your instance: a list of who may connect, and on which port. |
| **Public IP address** | The internet address of your instance, for example `3.91.25.140`. You type it into your browser. |
| **Port** | A numbered "door" on the server. The DataCrew console uses door **8000**. |

---

## Part 1. Create an AWS account (skip if you have one)

1. Go to https://aws.amazon.com and click **Create an AWS Account**.
2. Enter an email address and an account name, verify the email, and choose a password.
3. Choose the **Personal** or **Business** account type, and enter your contact details.
4. Enter a credit or debit card. AWS charges for what you use. The server in this guide is
   **not** covered by the free tier.
5. Verify your phone number. Then choose the **Basic support (free)** plan.
6. Sign in to https://console.aws.amazon.com as the **Root user** with your email and password.

New accounts are sometimes "being verified" for a few minutes, and occasionally for up to 24
hours. If the console says your account isn't ready yet, wait and try again later.

**Recommended:** turn on multi-factor authentication. Click your account name (top right) →
**Security credentials** → **Assign MFA device**, and follow the prompts with an authenticator
app on your phone.

### Recommended: a spending alert (5 minutes)

This emails you if your AWS bill goes over an amount you choose, so a forgotten server
doesn't surprise you.

1. In the search box at the top of the console, type **Budgets** and open it.
2. Click **Create budget** → **Use a template** → **Monthly cost budget**.
3. Set the amount, for example `50` (USD), and enter your email address. Click **Create budget**.

---

## Part 2. Choose your region

At the top right of the console, next to your account name, there's a region name. Click it
and choose one close to you or your client, for example **US East (N. Virginia) us-east-1**
or **Europe (London) eu-west-2**.

Use the same region every time you come back. If your instance seems to have "disappeared",
you're probably looking at a different region.

---

## Part 3. Copy the setup script

The setup script installs everything on the server automatically when it first starts.

1. Open this link in a new browser tab:
   https://raw.githubusercontent.com/CloudKatasani/Agentic-Data-Engineering-Framework-BuildWithAI/main/deploy/ec2/user-data.sh
2. You'll see a page of plain text that starts with `#!/bin/bash`.
3. Select all of it (**Ctrl+A** on Windows, **Cmd+A** on Mac), then copy it (**Ctrl+C** / **Cmd+C**).
   Keep the tab open in case you need to copy it again.

Don't change the script. It works as it is.

---

## Part 4. Create the server (instance)

1. In the search box at the top of the console, type **EC2** and open it.
2. Click the orange **Launch instance** button.

Fill in the page from top to bottom:

**Name and tags**
- Name: `datacrew-demo`

**Application and OS Images (Amazon Machine Image)**
- Click **Amazon Linux** under *Quick Start*.
- Make sure it says **Amazon Linux 2023 AMI** and architecture **64-bit (x86)**. These are usually
  already selected.

**Instance type**
- Click the box and choose **t3.large**. Don't pick a smaller size: the setup can run out of
  memory.

**Key pair (login)**
- Choose **Proceed without a key pair**. AWS will warn you that this isn't recommended. That's
  fine here, because you'll connect through your browser instead (Part 5).

**Network settings**
- Click **Edit** at the top right of this section.
- **Auto-assign public IP:** make sure it says **Enable**.
- **Firewall (security groups):** leave **Create security group** selected.
  - Security group name: `datacrew-demo`
- You'll see one rule already there, of type **ssh**, port 22. Set its **Source type** to
  **Anywhere**. This lets the browser terminal in Part 5 connect. You'll remove this rule
  again in Part 5, step 6.
- Click **Add security group rule**. For the new rule:
  - **Type:** Custom TCP
  - **Port range:** `8000`
  - **Source type:** **My IP**. AWS fills in your current internet address.

  Only your network can now reach the console. If the client wants to use it from their own
  office too, add another rule for port 8000 later with their address (Part 8).

**Configure storage**
- Change `8` to **`30`** GiB, and keep the volume type **gp3**.

**Advanced details** (click to expand; it's a long section)
- Scroll to the very bottom, to the box labeled **User data - optional**.
- Click inside it and paste the script you copied in Part 3 (**Ctrl+V** / **Cmd+V**).

Finally, click the orange **Launch instance** button on the right. Then click
**View all instances**.

### Wait for setup

- In the list you'll see `datacrew-demo`. Wait until **Instance state** says **Running** and
  **Status check** says **3/3 checks passed**. Click the refresh icon now and then.
- The setup script then needs about **5 to 8 more minutes** to install and build everything.
  Have a coffee.

---

## Part 5. Get your console password (access token)

The setup creates a random password, called the **access token**, that the console asks for.
You read it once, from inside the server.

1. In the instance list, tick the box next to `datacrew-demo` and click **Connect** at the top.
2. Open the **EC2 Instance Connect** tab. Leave the user name as `ec2-user` and click
   **Connect**. A black terminal window opens in a new browser tab.
3. Check that setup has finished. Type or paste the line below, then press **Enter**
   (in this window, paste with **Ctrl+Shift+V** on Windows or **Cmd+V** on Mac):

   ```bash
   sudo tail -n 5 /var/log/adef-setup.log
   ```

   - If the last lines say **`== DataCrew is running`**, setup is done. Go to step 4.
   - If you see something else, wait two minutes and run the same line again (press the
     **Up arrow** key, then **Enter**).
   - If you see `!!`, see *Troubleshooting* at the end.

4. Show the access token:

   ```bash
   sudo grep ADEF_API_TOKEN /opt/adef/.env
   ```

   You'll see a line like `ADEF_API_TOKEN=664542f8068639fd...`. Select the long code after the
   `=` and copy it (**Ctrl+Shift+C** on Windows, **Cmd+C** on Mac). Paste it into a password
   manager or a private note. **Treat it like a password.**

5. Close the terminal tab.

6. **Close the door you no longer need.** Back in EC2, click your instance → the **Security** tab
   → the security group link (`sg-...`) → **Edit inbound rules**. Click **Delete** next to the
   **SSH** rule (port 22), then **Save rules**. Keep the port 8000 rule.

   If you need the terminal again later, add the SSH rule back (Type **SSH**, Source **Anywhere**),
   use it, and delete it again.

---

## Part 6. Open the console

1. In EC2, click your instance. On the **Details** tab, copy the **Public IPv4 address**.
2. In a new browser tab, type `http://`, then the address, then `:8000`. For example:
   `http://3.91.25.140:8000`

   - Type `http://` yourself. Some browsers try `https://` on their own, which won't load.
   - The browser will say **Not secure**. That's expected for this simple setup.
3. When the console asks for the API token, paste the token from Part 5.

The console now works in **demo mode** (the *Demo Simulator*). It needs no AI keys and shows
the whole lifecycle with simulated agent answers.

### Optional: use a real AI model (Claude)

1. Get an Anthropic API key: sign in at https://console.anthropic.com → **API Keys** →
   **Create Key**, and copy it. This is billed separately by Anthropic.
2. In the DataCrew console, open **Providers & API keys** → add **Anthropic** → paste the key →
   **Save** → **Test**. The key is stored encrypted and shown only as `••••1234` from then on.
3. Open **Agents & models** and choose the **All Claude (tiered)** preset. The default preset
   uses six different AI vendors, and the agents whose vendor has no key fall back to the
   simulator.

### Rehearse

- Open **Guardrails** → **Run suite**. All scenarios should pass.
- Follow `docs/DEMO_SCRIPT.md` in the repository once from start to finish: choose the
  **Telco** industry and the **Local lakehouse** stack, then approve each gate.
- Before the demo, download the client demo kit: **Integrations** → **Demo data packs** →
  **Download all (.zip)**.

---

## Part 7. Switch it off, and delete it when you're done

### Between demos: stop it (keeps your data)

EC2 → **Instances** → tick `datacrew-demo` → **Instance state** → **Stop instance**.
You then pay only for storage (about USD 2.40 a month).

To use it again: **Instance state** → **Start instance**, and wait about two minutes.

- **The public IP address changes after every start.** Copy the new one from the **Details**
  tab. The console starts by itself, and your token and data stay the same.
- If you're on a different network than last time, update the port 8000 rule (Part 8).

### After the project: delete everything (deletes all data)

1. EC2 → **Instances** → tick `datacrew-demo` → **Instance state** → **Terminate (delete)
   instance** → confirm. Its disk is deleted with it.
2. After it shows **Terminated**, go to **Security Groups** (left menu, under *Network &
   Security*), tick `datacrew-demo` → **Actions** → **Delete security groups**. This is free,
   so it's only tidying up.
3. A day later, check **Billing and Cost Management** (search box) to confirm that the EC2
   charges have stopped.

---

## Part 8. Let someone else in, or fix "it stopped loading"

The port 8000 rule only lets in the internet address you were on when you created it. Hotel,
venue and mobile networks have different addresses.

1. EC2 → click the instance → **Security** tab → security group link → **Edit inbound rules**.
2. On the port 8000 rule, set **Source** to **My IP** again to refresh it, **or** click
   **Add rule** (Custom TCP, port `8000`, **Source type** Custom, then the client's address
   followed by `/32`, for example `203.0.113.10/32`). The client can find their address by
   visiting https://checkip.amazonaws.com
3. Click **Save rules**. The change takes effect at once.

Never set the port 8000 source to **Anywhere** (`0.0.0.0/0`).

---

## Troubleshooting

| What you see | What to do |
|---|---|
| The browser page keeps loading, then fails | Check that you typed `http://` (not `https://`) and `:8000`. Check that the address is the *current* public IP. Refresh the port 8000 rule to **My IP** (Part 8). |
| The setup log doesn't end with `DataCrew is running` yet | Setup is still working. Wait two minutes and check again. The first build can take up to 10 minutes. |
| The setup log line says `No parameters read from SSM` | That's normal for this guide. You can ignore it. |
| The setup log ends with `!! The console did not answer` | In the browser terminal, run `cd /opt/adef && sudo docker compose up -d` and wait two minutes. If that doesn't help, run `sudo docker compose logs --tail 50 adef` and send the output to whoever supports you. |
| **Connect** → EC2 Instance Connect fails | The SSH rule (port 22, Source **Anywhere**) is missing. Add it back (Part 5, step 6). |
| The console rejects the token | Copy it again from Part 5, step 4, with no spaces at the start or end. |
| Agents show "simulated" when you expected Claude | The key isn't saved or failed **Test**, or the **All Claude (tiered)** preset isn't selected. |
| **Launch instance** fails with a limit or "not verified" message | The new account isn't fully active yet. Wait a few hours, or open **Support** → **Create case** → *Account and billing*. |
| You can't find your instance | Check the region at the top right (Part 2). |

---

## What this setup is and isn't

- **It is:** one server for demos and pilots, reachable only from the addresses you allow, and
  protected by an access token.
- **It isn't:** a production deployment. It has no backup and no high availability, and it uses
  plain HTTP. For a public web address with HTTPS, a fixed IP address, or keys held in AWS
  Parameter Store, follow the full guide in `deploy/ec2/README.md`.

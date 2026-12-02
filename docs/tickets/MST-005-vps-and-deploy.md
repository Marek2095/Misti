# MST-005 · Prepare the VPS and deploy on every merge

**Epic:** Foundation · **Type:** Story · **Estimate:** 3–4 sessions
**Pattern:** Server hardening, least privilege, continuous delivery, reverse proxy
**Depends on:** MST-004

## User story

As the developer, I want a locked-down server where every merge to `main` deploys on its
own over HTTPS, so that I test Misti in a real environment and never deploy by hand.

## What you will learn

- How to lock down a fresh Linux server: SSH keys, no passwords, no root login,
  firewall, automatic updates.
- A real trap: **Docker bypasses the firewall**.
- **Reverse proxy and HTTPS** with Caddy: one public entry, automatic certificates.
- **CD (continuous delivery):** the pipeline deploys, checks, and you can roll back.

## The board

```
merge to main
   │
   ▼
GitHub Actions (ci.yml): check ──► publish ──► deploy
                                                ├─ copy compose.prod.yaml + Caddyfile to the VPS
                                                ├─ SSH as `deploy`: pull sha-<commit>, restart
                                                └─ smoke test: https://<domain>/api/health → 200

VPS (Contabo, Ubuntu 24.04)        firewall in: 22, 80, 443
 internet ──443──► caddy ──┬─ /api/* ──► api :3001   (no public port)
                           └─ /*     ──► web :3000   (no public port) ──► http://api:3001
```

```
misti/
├── deploy/
│   ├── compose.prod.yaml      the server's containers
│   └── Caddyfile              domain, HTTPS, routing
└── docs/ops/
    ├── vps.md                 runbook: how the server was set up
    └── deploy.md              how a deploy works, how to roll back
```

One domain, with the API under `/api`. Later, login cookies will thank you (interview
question 5).

## Acceptance criteria

**Server**

- [ ] You log in with an SSH key as your own user, with `sudo`. A separate `deploy` user
      exists, without `sudo`.
- [ ] SSH refuses passwords and refuses `root`.
- [ ] The firewall allows only 22, 80, and 443 inbound, and a container's published port
      cannot bypass it.
- [ ] Automatic security updates are on. Docker Engine and Compose are installed.

**Deploy**

- [ ] Every push to `main` deploys `sha-<commit>` after `publish`, and fails if
      `https://<domain>/api/health` does not answer `200`.
- [ ] `https://<domain>` shows `Misti` and `API: ok`. `http://` redirects to `https://`.
- [ ] Ports 3000 and 3001 cannot be reached from the internet.
- [ ] After a reboot, the site comes back on its own.
- [ ] `docs/ops/vps.md` and `docs/ops/deploy.md` exist, and you tried a rollback once.

**Before you start:** you need a domain or subdomain. In your DNS provider, create an
`A` record that points it (for example `misti.your-domain.com`) to the VPS's IP. A cheap
domain is worth it. Free hostname services such as sslip.io share Let's Encrypt's
certificate limits with all their users, so certificates may fail at random.

In the steps, replace `<ip>` with the VPS's IP, `<you>` with the user name you choose,
and `<domain>` with your domain.

---

# Part A · The server (once, by hand)

## Step 1 · First login and updates

Contabo gave you the root password (or the key you chose) when you ordered the VPS.

```bash
ssh root@<ip>
apt update && apt upgrade -y
```

**Why:** the image you got may be weeks old. Security fixes go in before anything else.

---

## Step 2 · Your own user, with an SSH key

On the **server** (still as root):

```bash
adduser <you>
usermod -aG sudo <you>
```

On your **laptop**:

```bash
ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -C "<you>@laptop"
ssh-copy-id <you>@<ip>
```

**Line by line**

- `adduser`: creates the user and asks for a password. You will use that password for
  `sudo`, never for SSH.
- `usermod -aG sudo`: adds it to the `sudo` group, so it can run admin commands with
  `sudo`. `-a` means *append*: without it, the user would be removed from every other
  group.
- `ssh-keygen -t ed25519`: creates a key pair, if you do not have one. The **private**
  key never leaves your laptop. The **public** key goes on the servers you want to
  enter.
- `ssh-copy-id`: copies your public key into `/home/<you>/.ssh/authorized_keys` on the
  server.

**Check:** in a **new** terminal, `ssh <you>@<ip>` logs in without asking for the SSH
password, and `sudo whoami` prints `root`.

**Keep the root session open** until Step 3 is checked. If something goes wrong, it is
your way back in. If you get locked out anyway, look in your Contabo panel for a
VNC/console option.

---

## Step 3 · Lock down SSH

**File (on the server):** `/etc/ssh/sshd_config.d/10-hardening.conf`

```bash
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

**Line by line**

- `PasswordAuthentication no` + `KbdInteractiveAuthentication no`: SSH accepts **keys
  only**. Bots that guess passwords all day get nowhere.
- `PermitRootLogin no`: nobody logs in as `root`. Admins log in as themselves and use
  `sudo`, so every admin action is tied to a person.
- **Why a file in `sshd_config.d/` and why `10-`:** Ubuntu's main config includes every
  `.conf` file in that folder, in alphabetical order, and for each setting **the first
  value found wins**. Some cloud images ship a `50-cloud-init.conf` that turns passwords
  back on. `10-` is read first, so your values win.
- `sshd -t`: checks the configuration for errors **before** restarting. A broken config
  plus a restart can lock you out.
- `sshd -T | grep`: prints the settings SSH really uses. All three must say `no`.

**Check:** from your laptop, `ssh root@<ip>` is refused, and
`ssh -o PubkeyAuthentication=no <you>@<ip>` is refused without asking for a password.
Your normal `ssh <you>@<ip>` still works. Now you can close the root session.

---

## Step 4 · Firewall

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp
sudo ufw enable
sudo ufw status verbose
```

**Line by line**

- `default deny incoming`: everything coming in is blocked, unless a rule allows it.
- `allow OpenSSH` **before** `enable`: otherwise you cut off your own session.
- `80/tcp`: HTTP. Caddy needs it to obtain certificates and to redirect to HTTPS.
- `443/tcp` and `443/udp`: HTTPS. UDP is for HTTP/3, which Caddy supports.

---

## Step 5 · Automatic security updates

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl status unattended-upgrades --no-pager
```

**Why:** Ubuntu 24.04 installs and enables `unattended-upgrades` by default. It installs
security updates every day. Check it, do not assume it. The file must contain:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

If it is missing: `sudo apt install unattended-upgrades` and
`sudo dpkg-reconfigure -plow unattended-upgrades` (answer *Yes*).

---

## Step 6 · Docker

These are the commands from Docker's
[official guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/). If one
fails, compare it with the guide, which is the source of truth.

```bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world
```

**Block by block**

- The GPG key and the `.sources` file add **Docker's own** package repository. Ubuntu's
  `docker.io` package exists, but it lags behind.
- `Signed-By`: apt only accepts packages signed with that key. Nobody can slip you a
  fake Docker.
- `hello-world`: downloads a tiny image and runs it. If you see "Hello from Docker!",
  everything works.

---

## Step 7 · The `deploy` user and its key

On your **laptop**, create a key used **only** by the pipeline:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/misti_deploy -N "" -C "misti-deploy"
```

On the **server**:

```bash
sudo useradd --create-home --shell /bin/bash --groups docker deploy
sudo install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
sudo nano /home/deploy/.ssh/authorized_keys     # paste the content of ~/.ssh/misti_deploy.pub
sudo chown deploy:deploy /home/deploy/.ssh/authorized_keys
sudo chmod 600 /home/deploy/.ssh/authorized_keys
sudo install -d -m 750 -o deploy -g deploy /opt/misti
```

**Line by line**

- A **separate key** for the pipeline: if it ever leaks, you delete one line from
  `authorized_keys`, and your personal key stays safe.
- `-N ""`: no passphrase, because a machine (GitHub Actions) uses it and nobody can type
  one.
- `--groups docker`: `deploy` can run Docker without `sudo`. Be honest about what that
  means: **the docker group is equivalent to root**, because a container can mount the
  host's disk. Docker's docs say it plainly. `deploy` has no `sudo`, but whoever holds
  its key controls the server, which is one more reason to keep that key only in GitHub
  secrets.
- `chmod 700` / `600`: SSH refuses keys in folders or files that other users can read.
- `/opt/misti`: the folder where the production files will live, owned by `deploy`.

**Check:** from your laptop, `ssh -i ~/.ssh/misti_deploy deploy@<ip> docker ps` prints
an empty table.

---

## Step 8 · The trap: Docker bypasses the firewall

```bash
sudo docker run -d --rm --name porttest -p 8080:80 nginx:alpine
```

From your **laptop**: `curl -m 5 http://<ip>:8080`. It answers with the nginx welcome
page, **even though `ufw` does not allow port 8080**.

```bash
sudo docker stop porttest
```

**Why:** Docker writes its own firewall rules for published ports, and they run
**before** ufw's. Docker's documentation says: "when you expose container ports using
Docker, these ports bypass your firewall rules"
([source](https://docs.docker.com/engine/network/packet-filtering-firewalls/)).

**The rule that follows:** on this server, only Caddy publishes ports (80 and 443). The
API and the web app publish **nothing**: Caddy reaches them over Docker's internal
network. If you ever need a port for yourself, publish it as `127.0.0.1:PORT:PORT`, so
that only the server itself can reach it. You will see this rule in Step 10.

---

## Step 9 · Server configuration: `/opt/misti/.env`

As `deploy` on the server (`ssh -i ~/.ssh/misti_deploy deploy@<ip>`):

```bash
cd /opt/misti
nano .env
chmod 600 .env
```

```bash
DOMAIN=<domain>
IMAGE_PREFIX=ghcr.io/<you-lowercase>/<repo-lowercase>
IMAGE_TAG=none
```

**Line by line**

- This file is the server's configuration. It lives **only** on the server, never in
  Git. Compose reads it automatically to fill the `${...}` values in
  `compose.prod.yaml`.
- `IMAGE_PREFIX`: the images' address without the `-api` / `-web` suffix, **in
  lowercase** (GHCR names are lowercase; MST-004 published them that way).
- `IMAGE_TAG=none`: a placeholder. Every deploy writes the real `sha-…` here.
- `chmod 600`: only `deploy` can read it. When secrets arrive (MST-007's database
  password), they go here.

---

# Part B · The repository

## Step 10 · `deploy/compose.prod.yaml`

**Branch first:**

```bash
git switch main
git pull
git switch -c feat/MST-005-vps-and-deploy
```

**File:** `deploy/compose.prod.yaml`

**Why this file exists:** it describes the server's containers. It is versioned in Git,
so every change to production goes through a pull request, and the pipeline copies it to
the server on every deploy.

```yaml
services:
  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      DOMAIN: ${DOMAIN}
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - web

  api:
    image: ${IMAGE_PREFIX}-api:${IMAGE_TAG}
    restart: unless-stopped
    environment:
      PORT: "3001"
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3001/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s

  web:
    image: ${IMAGE_PREFIX}-web:${IMAGE_TAG}
    restart: unless-stopped
    environment:
      API_URL: http://api:3001
    depends_on:
      api:
        condition: service_healthy

volumes:
  caddy_data:
  caddy_config:
```

**Block by block**

- `image:` instead of `build:`: the server **never builds**. It downloads the exact images
  that CI built and tested. Same bytes, everywhere.
- `${IMAGE_PREFIX}-api:${IMAGE_TAG}`: filled from `/opt/misti/.env` (Step 9).
- `restart: unless-stopped`: if a container crashes, or the server reboots, Docker
  starts it again, unless you stopped it yourself.
- **Only `caddy` has `ports`.** `api` and `web` have none, which is the rule from Step 8.
- `./Caddyfile:/etc/caddy/Caddyfile:ro`: Caddy's configuration, mounted read-only.
- `caddy_data:/data`: Caddy stores its HTTPS certificates there. It is a **volume**, so
  the certificates survive restarts and redeploys. Without it, every deploy would ask
  Let's Encrypt for a new certificate, and you would hit their limits.
- Same health check and `depends_on` as `compose.yaml` (MST-003).

---

## Step 11 · `deploy/Caddyfile`

**File:** `deploy/Caddyfile`

**Why this file exists:** Caddy is the only door to the internet. It obtains and renews
HTTPS certificates **on its own**, redirects HTTP to HTTPS, and routes each request to
the right container.

```
{$DOMAIN} {
	encode zstd gzip

	handle_path /api/* {
		reverse_proxy api:3001
	}

	handle {
		reverse_proxy web:3000
	}
}
```

**Block by block**

- `{$DOMAIN}`: reads the `DOMAIN` environment variable (set in Step 10). The same file
  works for any domain.
- A site block with a domain name turns on **automatic HTTPS**: Caddy proves to Let's
  Encrypt that it controls the domain (through port 80), gets a certificate, and renews
  it before it expires.
- `encode zstd gzip`: compresses answers, so pages load faster.
- `handle_path /api/*`: requests under `/api/` go to the API, and the `/api` prefix is
  **removed**. `https://<domain>/api/health` reaches the API as `/health`, so the API's
  code does not care where it is mounted.
- `handle { ... }`: everything else goes to the web app. Only the first matching
  `handle` runs, so `/api/...` never reaches the web app.
- `api:3001`, `web:3000`: service names on Compose's internal network.
- The file uses **tabs** for indentation, as Caddy's documentation does.

---

## Step 12 · Secrets and variables in GitHub

The pipeline needs to know where the server is and how to enter it. First, get the
server's **host key** and check it:

```bash
# On the server: the real fingerprint
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub

# On your laptop: what the network says
ssh-keyscan -t ed25519 <ip> > /tmp/misti_known_hosts
ssh-keygen -lf /tmp/misti_known_hosts
```

**Both fingerprints must be identical.** Then the line in `/tmp/misti_known_hosts` is
safe to trust.

**Why:** the host key is the server's identity. Checking it is what stops an attacker
from posing as your server and receiving your deploys (a *man-in-the-middle* attack). The
pipeline will refuse any server whose key does not match.

In GitHub: repository → Settings → Secrets and variables → Actions.

| Kind     | Name                 | Value                                       |
| -------- | -------------------- | ------------------------------------------- |
| Secret   | `DEPLOY_SSH_KEY`     | the content of `~/.ssh/misti_deploy`        |
| Secret   | `DEPLOY_KNOWN_HOSTS` | the content of `/tmp/misti_known_hosts`     |
| Variable | `DEPLOY_HOST`        | `<ip>`                                      |
| Variable | `DEPLOY_DOMAIN`      | `<domain>`                                  |

**Secret or variable:** secrets are encrypted and hidden in logs. The private key is a
secret. The IP and the domain are not secret, and variables can be read in logs, which
helps when you debug.

---

## Step 13 · The deploy job

**File:** `.github/workflows/ci.yml`: add this job at the end, after `publish`:

```yaml
  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: publish
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: read
    env:
      DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
    steps:
      - uses: actions/checkout@v7

      - name: Set up SSH
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          KNOWN_HOSTS: ${{ secrets.DEPLOY_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$SSH_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts

      - name: Copy the deploy files
        run: scp deploy/compose.prod.yaml deploy/Caddyfile "deploy@$DEPLOY_HOST:/opt/misti/"

      - name: Start the new version
        env:
          TAG: sha-${{ github.sha }}
          GHCR_USER: ${{ github.actor }}
          GHCR_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          ssh "deploy@$DEPLOY_HOST" bash -s <<EOF
          set -euo pipefail
          cd /opt/misti
          echo "$GHCR_TOKEN" | docker login ghcr.io --username "$GHCR_USER" --password-stdin
          sed -i "s/^IMAGE_TAG=.*/IMAGE_TAG=$TAG/" .env
          docker compose -f compose.prod.yaml pull
          docker compose -f compose.prod.yaml up -d --remove-orphans
          docker logout ghcr.io
          docker image prune -f
          EOF

      - name: Smoke test
        run: >
          curl --fail --silent --show-error
          --retry 10 --retry-delay 5 --retry-all-errors
          "https://${{ vars.DEPLOY_DOMAIN }}/api/health"
```

**Block by block**

- `needs: publish`: the deploy starts only when **both** images were published, and
  those images only exist if `check` passed (MST-004). The chain is
  check → publish → deploy, and a failure anywhere stops what follows.
- `permissions: packages: read`: this job may only *read* images, enough for the server
  to pull them.
- Secrets go through `env:` and are used as `"$SSH_KEY"`, never written as
  `${{ secrets.X }}` inside the script. That way the shell never parses their content as
  code.
- `known_hosts` from the secret: `ssh` checks the server's identity (Step 12) and
  refuses to connect if it does not match. Never turn that check off.
- `scp ...`: the server always gets the Compose file and Caddyfile from the commit being
  deployed. Production is defined by Git, not by hand edits on the server.
- `bash -s <<EOF ... EOF`: sends a small script over SSH and runs it on the server.
  Because `EOF` is not quoted, `$TAG`, `$GHCR_TOKEN`, and `$GHCR_USER` are filled in
  **before** the script leaves GitHub.
- `set -euo pipefail`: the script stops at the first failing command, and the job turns
  red.
- `docker login` with `GITHUB_TOKEN`: the images are private. The token only lives as
  long as this run, so no long-lived password is stored on the server.
  `docker logout` cleans it up.
- `sed -i "s/^IMAGE_TAG=.*/..."`: writes the new tag into `/opt/misti/.env`. The file
  always says which version is running, even after a reboot.
- `pull` then `up -d`: downloads the new images, then recreates only the containers whose
  image changed. `--remove-orphans` removes containers of services you deleted from the
  file.
- `docker image prune -f`: deletes **untagged** images only. Earlier `sha-…` images stay,
  and they are what a rollback uses.
- **Smoke test:** the last word belongs to the real URL, over the internet, through
  Caddy and HTTPS. `--retry`: the first deploy can take a minute while Caddy gets its
  certificate.
- Two merges never deploy at the same time: the workflow's `concurrency` (MST-004) queues
  runs on `main` and never cancels one halfway.

---

## Step 14 · The docs

**File:** `docs/ops/vps.md`

**Why this file exists:** if the VPS disappeared tomorrow, this runbook rebuilds it. Write
down Part A as you **actually** did it, in order, with placeholders instead of real
values: `<ip>`, `<you>`, `<domain>`. Add how many failed SSH logins the server logged on
its first day: `sudo journalctl -u ssh --since "24 hours ago" | grep -c "Failed\|Invalid user"`.
**No passwords, no private keys, no tokens.**

**File:** `docs/ops/deploy.md`

**Why this file exists:** on the day something breaks in production, nobody wants to
reinvent the rollback under pressure. Write it down now, while it is calm:

```markdown
# Deploy

Every merge to `main` runs `.github/workflows/ci.yml`: check → publish → deploy.
The server runs the images tagged `sha-<commit>`; `/opt/misti/.env` says which one.

## Roll back

1. On the server, as `deploy`:

       cd /opt/misti
       docker images --format '{{.Repository}}:{{.Tag}}  {{.CreatedSince}}' | grep sha-
       sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=sha-<previous commit>/' .env
       docker compose -f compose.prod.yaml up -d

2. Check https://<domain>/api/health.
3. In Git, `git revert` the bad commit and open a pull request. When it merges, the
   pipeline deploys the fixed version, and the server is back in sync with `main`.
```

**Why step 3:** a rollback on the server is temporary. The next merge deploys `main`
again, bad commit included, unless you revert it in Git.

---

## Step 15 · Merge and verify

```bash
git add deploy docs/ops .github/workflows/ci.yml
git commit -m "feat: deploy to the VPS on every merge to main"
git push -u origin feat/MST-005-vps-and-deploy
```

Open the pull request. Only `check` runs on it. Merge (Squash and merge), then watch
**Actions**: `check` → `publish` → `deploy`, all green.

**Checks:**

1. `https://<domain>` shows `Misti` and `API: ok`, with a valid padlock.
2. `curl -I http://<domain>` answers a redirect (`308`) to `https://`.
3. From your laptop: `curl -m 5 http://<ip>:3000` and `curl -m 5 http://<ip>:3001` both
   fail (timeout or refused).
4. `ssh <you>@<ip> sudo reboot`, wait a minute, reload the site: it is back.
5. **Rollback drill:** follow `docs/ops/deploy.md` with any earlier `sha-…`. If this is
   the first deploy and there is no earlier image, do this check after your next merge.

---

## Out of scope

Database and backups (MST-007), separate staging and production, zero-downtime deploys,
monitoring and alerts, Tailscale (see the open decision "Exposure" in `docs/spec.md`).

## After finishing: interview questions

1. Why turn off SSH passwords when your password is strong?
2. Being in the `docker` group is equivalent to which privilege? Why?
3. Docker and the firewall: what did you find, and what rule did you adopt?
4. Why does the server pull images built by CI instead of building them itself?
5. Why one domain with `/api` instead of a separate `api.` subdomain? Think about
   cookies and CORS.
6. A deploy broke production. Walk through your rollback, and explain why the Git revert
   is still needed.

# Dev environment on a VPS

Move development to an always-on Ubuntu server, so agents keep working while the laptop is off and you can check in from a laptop or phone.

**How it fits together:** T3 Code (`t3`) runs on the server and gives you remote access and a streamed browser. OpenCode V2 is the coding agent inside it. The app, its local Supabase database, and the tests all run on the same server. This is only the dev environment; production is covered by [Deployment](../README.md#deployment).

| Phase | Who | Result |
| --- | --- | --- |
| [Phase 1](#phase-1-set-up-the-server-by-hand) | You, over SSH | A locked-down server you can reach from T3 Code, plus a snapshot |
| [Phase 2](#phase-2-set-up-the-app-with-the-agent) | The agent on the server | The app running and its tests passing |

Do the steps in order. Each ends with a **Check**; don't continue until it passes. If one fails, see [Troubleshooting](#troubleshooting).

## Before you start

- [ ] This guide is merged to `main`. The server clones `main`, and the agent reads this file from that clone.
- [ ] The server exists: Hetzner **CX23** (`vakyas-factory`, Falkenstein), **Ubuntu 24.04 x64**, 4 GB RAM, 2 cores, 40 GB disk. This guide assumes x64, so don't use the ARM plans (CAX).
- [ ] Your SSH key was added when the server was created, and `ssh root@SERVER_IP` works.
- [ ] You can sign in to Hetzner Console, your T3 account, GitHub as **vakya-sutra**, and your AI model provider.
- [ ] T3 Code is installed on your laptop and phone.

**Attach a Hetzner Cloud Firewall now.** In Hetzner Console, open **Firewalls → Create Firewall**, then:

- Inbound: allow **TCP 22** from any IPv4 and IPv6. Remove any other inbound rule.
- Outbound: leave empty, which allows everything.
- Apply it to `vakyas-factory`.

> **Why this is required:** Docker's published ports [bypass `ufw`](https://docs.docker.com/engine/install/ubuntu/#firewall-limitations). Local Supabase publishes its database on all network interfaces with a well-known default password, so `ufw` alone would leave it open to the internet. Hetzner's firewall sits outside the server, where Docker can't bypass it.

## Phase 1: Set up the server by hand

Replace `SERVER_IP` with the server's address throughout.

### 1. Create your user

From your laptop, run `ssh root@SERVER_IP`. Then, on the server:

```bash
adduser vakya     # choose a strong password and save it: it is your way in if SSH breaks
```

```bash
usermod -aG sudo vakya
install -d -m 700 -o vakya -g vakya /home/vakya/.ssh
install -m 600 -o vakya -g vakya /root/.ssh/authorized_keys /home/vakya/.ssh/authorized_keys
echo 'vakya ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/90-vakya
chmod 440 /etc/sudoers.d/90-vakya
visudo -cf /etc/sudoers.d/90-vakya
```

**Check:** the last line says `parsed OK`. **Keep this root session open until step 2 is finished.**

> **Risk you are accepting:** passwordless `sudo` lets the agent install packages unattended, and it means the agent controls this whole server. The `docker` group in step 5 grants the same power anyway. Keep nothing here that you wouldn't give the agent: no production secrets and no unrelated projects. `main` stays protected because it only accepts reviewed pull requests.

### 2. Turn off password logins

In a **second** laptop terminal, run `ssh vakya@SERVER_IP`. It must log in with your key. Then:

```bash
sudo -n true && echo "sudo OK"
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t && sudo systemctl reload-or-restart ssh
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

The `00-` prefix matters: SSH uses the first value it finds, and Ubuntu cloud images can ship a `50-cloud-init.conf` that turns passwords back on.

**Check:**

- It printed `sudo OK`, and all three settings show `no`.
- From a **third** laptop terminal, `ssh vakya@SERVER_IP` still works.
- `ssh -o PubkeyAuthentication=no vakya@SERVER_IP` is refused with `Permission denied (publickey)`.

Now close the root session. Everything from here runs as `vakya`.

### 3. Update, add swap, and turn on the firewall

```bash
sudo apt-get update
sudo env DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a apt-get upgrade -y
sudo apt-get install -y ca-certificates curl git unzip gh ufw
sudo timedatectl set-ntp true

# 2 GB swap (safe to run again)
if ! sudo swapon --show=NAME --noheadings | grep -qx /swapfile; then
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
fi
grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw --force enable
```

**Check:** `sudo swapon --show` lists `/swapfile` at 2G, and `sudo ufw status verbose` says `deny (incoming), allow (outgoing)`.

Never open app ports such as 3000. You reach the app through T3 Code.

### 4. Install Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Check:** `node -v` prints `v24`, and `command -v node` prints `/usr/bin/node`.

Don't use `nvm`: the background service needs Node at a fixed system path.

### 5. Install Docker, then reboot

The `daemon.json` file is a second layer behind the Hetzner firewall: it makes containers publish their ports to this server only.

```bash
sudo install -d -m 755 /etc/docker /etc/apt/keyrings
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "ip": "127.0.0.1",
  "default-network-opts": {
    "bridge": { "com.docker.network.bridge.host_binding_ipv4": "127.0.0.1" }
  }
}
EOF

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"

# Put the tools from step 6 on your PATH
grep -q '.opencode/bin' ~/.profile || echo 'export PATH="$HOME/.local/bin:$HOME/.opencode/bin:$PATH"' >> ~/.profile
```

If that finished without errors, run `sudo reboot`. The reboot applies the updates, your `docker` group membership, and the new `PATH` together. Wait a minute, reconnect with `ssh vakya@SERVER_IP`, and run:

```bash
docker run --rm hello-world
docker network create bindtest
docker run -d --rm --name bindtest --network bindtest -p 8099:80 nginx:alpine
docker port bindtest
docker stop bindtest && docker network rm bindtest
```

**Check:** `hello-world` works without `sudo`, and `docker port` shows only `127.0.0.1:8099`. If it shows `0.0.0.0` or `[::]`, stop and fix `daemon.json`.

### 6. Install T3 Code and OpenCode, and sign in

Install both tools:

```bash
curl -fsSL https://t3.codes/install.sh | sh
sudo "$HOME/.local/bin/t3" browser setup     # full path: sudo doesn't see ~/.local/bin
curl -fsSL https://opencode.ai/v2/install | bash
```

Only `t3 browser setup` uses `sudo`. Never run the T3 server itself as root.

Sign in, one command at a time:

```bash
opencode auth login     # your AI model provider
```

```bash
gh auth login --hostname github.com --git-protocol https --web     # as vakya-sutra
```

`gh` prints a code to enter at `github.com/login/device` on any device. Then get the repo:

```bash
gh auth setup-git
git config --global user.name "Vakya"
git config --global user.email "vakya@adlakhas.com"
git clone https://github.com/radlakha/tasks-app.git ~/tasks-app
```

**Check:**

```bash
t3 --version
opencode --version                  # 2.0.18 or newer, not 1.x
opencode auth list                  # shows your provider
gh api user --jq .login             # vakya-sutra
ls ~/tasks-app/docs/VPS-SETUP.md    # this guide is in the clone
```

### 7. Start T3 Code and connect your devices

On the server, one command at a time:

```bash
sudo loginctl enable-linger "$USER"   # keep running after you log out
t3 up --connect --no-lan              # open the printed link on any device and sign in
t3 project add ~/tasks-app
t3 service protect                    # protects T3 Code if memory runs out; review and confirm
t3 service restart
```

`t3 up` also installs the background service, so there is no separate install step.

**Check on the server:** `t3 service status` reports no problems, and `t3 connect status` says other devices can reach this machine. (`t3 status` only prints settings; it doesn't test the connection.)

**Then, in T3 Code on your laptop,** signed in to the same T3 account:

1. In **Settings → Environments**, confirm the server is listed and connected.
2. In **Settings → Providers**, select the server and enable **OpenCode**. If it isn't detected, choose **Refresh provider status**.
3. Start a thread in **tasks-app** on the server with OpenCode, and ask it to run `uname -a`.

**On your phone,** sign in to the same account and open that thread.

**Last, lock it down:** for the server, turn on **Settings → Sharing & access → Require approval for new devices**. Without it, anyone who gets into your T3 account controls this server.

**Check:** the thread answers on both laptop and phone.

<details>
<summary>If you can't sign in with the <code>t3 up</code> link</summary>

On the server, run `t3 connect --for YOUR_T3_ACCOUNT_EMAIL` and save the code it prints. Check the address carefully, because its owner gets control of this server. In the T3 Code desktop app, open the account menu → **T3 Connect**, confirm the code matches, and select **Add machine**. Then continue from `t3 project add`.

</details>

### 8. Take a snapshot and test a restart

1. Run `sudo poweroff` on the server.
2. In Hetzner Console, take a snapshot named `phase-1-done`. It contains your login tokens, so don't share it.
3. Power the server on. **Don't SSH in.**

**Check:** within a few minutes the server is connected again in T3 Code and a thread answers. That proves it recovers from a restart by itself.

Phase 1 is done. If anything goes wrong later, you can restore this snapshot.

## Phase 2: Set up the app with the agent

In T3 Code, start a thread with:

- Project: **tasks-app**, on the server
- Workspace: the **main checkout**, not **New worktree**
- Agent: **OpenCode**
- Permissions: **Full access**

Paste this prompt:

```text
Set up this repo's dev environment on this server. Follow "Phase 2" in
docs/VPS-SETUP.md, steps 1 to 6, in order. Run every Check. If a Check fails
and the Troubleshooting section doesn't fix it, stop and tell me what you saw.

Rules:
- Never log out my user session, restart the T3 service, or reboot. Any of
  those ends this thread. If you need one, ask me.
- Never open firewall ports or change the Docker or SSH configuration.
- Never switch the GitHub account. It must be vakya-sutra.
- Ask me before any hosted Supabase command, tag, release, or production deploy.
- Don't change tracked files. This is setup only.

Finish with the report described in step 6.
```

The steps below are for the agent.

### 1. Check the server

```bash
cd ~/tasks-app
gh api user --jq .login                   # must be vakya-sutra
sudo -n true && echo "sudo OK"
docker run --rm hello-world               # must work without sudo
free -h && df -h /                        # about 2 GB swap; at least 15 GB free disk
git status --short --branch               # clean, on main
```

**Check:** every line matches its comment. If not, stop and ask.

### 2. Install dependencies

```bash
npm ci
npx playwright install --with-deps chromium
```

`npm ci` installs exactly what the lockfile lists. Playwright comes second so its browser matches the repo's version.

**Check:** both commands succeed, and `git status --short` prints nothing.

### 3. Start the local database

```bash
npx supabase start     # the first run downloads several large images
ss -tlnH | awk '{print $4}' | grep -E ':543[0-9][0-9]$'
```

**Check:** the second command prints at least one line, and every line starts with `127.0.0.1:`. If any starts with `0.0.0.0`, `*` or `[::]`, run `npx supabase stop` and tell the developer: the database is listening on public interfaces.

### 4. Create `.env.local`

```bash
npx supabase status -o env | sed -n \
  -e 's/^API_URL=/NEXT_PUBLIC_SUPABASE_URL=/p' \
  -e 's/^ANON_KEY=/NEXT_PUBLIC_SUPABASE_ANON_KEY=/p' > .env.local
cut -d= -f1 .env.local
grep -q '127.0.0.1:54321' .env.local && echo "local URL OK"
```

**Check:** it prints both variable names, then `local URL OK`. No secrets are copied from the laptop.

### 5. Run the tests

`npm run dev` must not be running. The tests start their own copy of the app on port 3100, and Next.js refuses to run two dev servers from one folder.

```bash
npm run test:e2e -- --workers=1
```

One worker keeps memory use low. Keep the `npm run` form: calling `npx playwright test` directly skips the step that starts Supabase.

**Check:** all tests pass. A test that passes on its automatic retry counts, but name it in the report.

### 6. Run the app and report

Start the dev server in the background or in a thread terminal. It keeps running, so don't wait for it to exit:

```bash
npm run dev
```

Open `http://localhost:3000` in a T3 Code browser tab with the `preview_*` tools. Sign up with a throwaway account, add a task, and take a screenshot. Leave the app and Supabase running for the developer to check.

**Report:**

- Versions: `node -v`, `t3 --version`, `opencode --version`, `docker --version`
- Test results, including any retried tests, and where the report is (`playwright-report/`)
- The screenshot of the running app
- `free -h` and `df -h /`
- Anything that differed from this guide

**Final check (the developer):** open the app in the thread's browser tab from both laptop and phone. When you're happy, tell the agent to stop the dev server and run `npx supabase stop`.

## Day-to-day use

**Save memory.** With 4 GB, run one heavy thing at a time:

- Stop `npm run dev` before running tests.
- Run tests in one thread at a time. They all share port 3100 and one database, so parallel runs can test the wrong code.
- Run `npx supabase stop` when you finish. The test commands start it again automatically.
- Still short on memory? Start a smaller stack before the tests: `npx supabase start -x studio,postgres-meta,logflare,vector,realtime,edge-runtime,imgproxy`. This leaves `supabase/config.toml` unchanged. If it causes errors, go back to plain `npx supabase start`.

**New worktrees start without dependencies or settings.** In a **New worktree** thread, first run `npm ci && cp ~/tasks-app/.env.local .`

**After a restart,** T3 Code comes back by itself, but the dev server doesn't. Run `npx supabase start` before you need the database.

**Full regression run** (before releases; wipes the local database first): `npm run test:e2e:regression -- --workers=1`

**What the agent may do alone:** push short-lived branches and open pull requests, which get Vercel previews automatically.

**What needs your approval every time:** hosted Supabase changes (`supabase db push`), tags and releases, and production deploys. Sign in to hosted Supabase (`npx supabase login`) only when a task needs it, and run `npx supabase logout` afterwards.

**Updates:** when no agent is working, run `sudo apt-get update && sudo apt-get upgrade`, `t3 update`, and `opencode upgrade` over SSH. `t3 update` restarts the service, which stops running agents.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Locked out of SSH | Open the server's console in Hetzner Console, log in as `vakya` with the password from step 1, and check `/etc/ssh/sshd_config.d/`. |
| `passwordauthentication yes` after step 2 | Run `sudo grep -ri passwordauthentication /etc/ssh/` to find what overrides it. The hardening file must sort first. |
| `fallocate` or `swapon` fails | Create the file with `sudo dd if=/dev/zero of=/swapfile bs=1M count=2048`, then run the `chmod`, `mkswap`, and `swapon` lines. |
| `t3` or `opencode`: command not found | Run `source ~/.profile`, or log in again. |
| Docker: `permission denied` | Run `id -nG`. If `docker` is missing, rerun the `usermod` line from step 5 and reboot. |
| T3 Code can't find OpenCode | Check `opencode --version` over SSH, run `t3 service restart`, then refresh the provider. You can also set its **Command** to `/home/vakya/.opencode/bin/opencode`. |
| Server offline in T3 Code | Run `t3 connect status` and `t3 service status`. Both devices need the same T3 account and a correct clock (`timedatectl`). The server needs outbound TCP and UDP port 7844. See [T3 Connect troubleshooting](https://github.com/pingdotgg/t3code/blob/main/docs/user/t3-connect-troubleshooting.md). |
| "Machine limit reached" | Free T3 Connect accounts allow 3 host machines. Remove one you don't use. |
| Browser tab won't open, or reports missing libraries | Rerun `sudo "$HOME/.local/bin/t3" browser setup`. It can only detect missing libraries after the first tab has downloaded the browser. Don't turn off the browser sandbox. |
| Tests: another `next dev` server is already running | Stop `npm run dev`, then retry. |
| Processes get killed, or everything is slow | Run `free -h`, then follow **Save memory** above. If it keeps happening, move to a Hetzner x64 plan with 8 GB RAM. |
| Disk is full | Check `docker system df`. `docker image prune` removes only dangling images. Don't prune volumes: they hold the local database. |

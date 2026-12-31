# Tasks

A small task-tracking app built with Next.js. Tasks and app preferences are stored in Supabase (Postgres). Use it to add, edit, complete, and archive tasks, with a light/dark theme.

## Prerequisites

- Node.js >= 20.9.0
- npm
- Docker (required for local Supabase)
- A Supabase project, either local (via the Supabase CLI) or hosted

## Getting Started

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` from `.env.example` and fill in the Supabase values:

   ```bash
   cp .env.example .env.local
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Local Supabase

The local database runs with the Supabase CLI on Docker:

```bash
npx supabase start    # start the local stack (migrations + seed applied)
npx supabase status   # show the local URLs and keys
npx supabase stop     # stop the local stack
```

Copy the local API URL (e.g. `http://127.0.0.1:54321`) and the anon/publishable key into the two variables in `.env.local`.

## Dev environment on a VPS (headless Linux)

Set up the dev environment on a fresh Ubuntu box so it runs unattended while the developer's laptop is off. Supabase and the dev server both run on this one box. T3 Code (`t3`) owns remote access, control, and the streamed browser; OpenCode V2 is the coding-agent provider running inside it. Two phases: a short bootstrap you do by hand, then the agent on the box (in T3 Code Full access mode, with sudo) runs everything after that.

Tentative box: **Hetzner CAX11** (Ubuntu 24.04 LTS, 4 GB RAM / 2 cores / 40 GB NVMe + 2 GB swap). The provider and plan may change based on prevailing rates and availability; the requirements are >= 4 GB RAM, 2 cores, >= 40 GB SSD, and 2 GB swap. Keep the local Supabase stack stopped (`npx supabase stop`) between test runs on a small box.

### Phase 1 — Bootstrap (by hand)

Provision the box, harden SSH (disable password auth), and land an interactive session as a normal user with sudo. Then:

1. Lock down inbound traffic and sync the clock. Keep outbound TCP/UDP **7844** open — T3 Connect's `cloudflared` tunnel uses it (normal web traffic still works when it is blocked):

   ```bash
   sudo timedatectl set-ntp true
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow OpenSSH
   sudo ufw enable
   ```

   Do **not** open inbound app ports (e.g. 3000). Reach the dev server from your laptop or phone through T3 Code's streamed browser tabs or forwarded ports over T3 Connect.

2. Install Node.js >= 20.9.0 from NodeSource apt (`/usr/bin/node`, no nvm — non-interactive systemd services need a system PATH), and put the CLI install directories on the user systemd `PATH`:

   ```bash
   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
   sudo apt update && sudo apt install -y nodejs curl git unzip ufw gh
   echo "PATH=$HOME/.local/bin:$HOME/.opencode/bin:$PATH" > ~/.config/environment.d/50-path.conf
   systemctl --user daemon-reload
   node -v   # v20.9.0 or newer
   ```

3. Install the T3 Code CLI and both browsers: `sudo t3 browser setup` for T3 Code's streamed tabs, and Playwright's Chromium for the e2e suite (`devices["Desktop Chrome"]` maps to Chromium):

   ```bash
   curl -fsSL https://t3.codes/install.sh | sh
   sudo t3 browser setup
   npx playwright install --with-deps chromium
   ```

   `sudo t3 browser setup` is a one-time root step on Ubuntu 23.10+ / minimal images: it installs the AppArmor profile for Chrome's sandbox plus missing libraries and fonts. The first streamed browser tab then downloads ~120 MB headless Chromium on the host (separate from Playwright's Chromium). **Never run the T3 server as root** (Chrome's sandbox rejects root); if sandboxing is impossible on the host, set `T3CODE_SERVER_BROWSER_SANDBOX=0` in `~/.t3/service.env` and run `t3 service restart`.

4. Install the latest OpenCode V2 (`@opencode/cli`, >= 2.0.18 — not the 1.x `opencode-ai` package) and authenticate it plus GitHub as Vakya (the repo's git identity):

   ```bash
   curl -fsSL https://opencode.ai/v2/install | bash   # or: npm install -g @opencode/cli
   opencode auth login
   gh auth login                # device flow; sign in as vakya-sutra
   gh auth setup-git
   git config --global user.name "Vakya"
   git config --global user.email "vakya@adlakhas.com"
   ```

   Vercel deploys through its GitHub integration (no Vercel CLI on the VPS). Hosted Supabase access is added on demand, with `supabase login` + `supabase link --project-ref vlnfrmutlsayaohrloqa` (or `SUPABASE_ACCESS_TOKEN`), and is approval-gated — never push hosted migrations automatically.

5. Enable user lingering, turn on T3 Connect, and install the background service so the environment survives SSH logout and reboots:

   ```bash
   sudo loginctl enable-linger "$USER"
   t3 up                        # primary: complete the printed sign-in link on any device
   t3 service install           # installs and starts the background service
   t3 service protect           # optional: OOM-killer protection on a small box
   t3 status                    # reachability of this host
   t3 connect status            # T3 Connect tunnel status
   ```

   **Acceptance check for Phase 1 — run these checks explicitly:**
   1. On the VPS (over SSH), run `t3 status --json` and `t3 connect status`. Confirm the T3 Connect tunnel is up and the host is listed as reachable. If the tunnel is offline, confirm outbound TCP/UDP 7844 is allowed (`sudo ufw status verbose` should show `Default: outgoing Allow`, or explicit 7844 allow-out rules) and that automatic date/time is on (`timedatectl status`).
   2. On your laptop, sign in to the same T3 Connect account in the T3 Code desktop app (or at `app.t3.codes`), open **Settings → Environments**, and confirm the VPS environment appears. Select it, start a thread, and run a harmless command such as `uname -a` to confirm the host answers.
   3. On your phone, sign in to the same T3 Connect account in the T3 Code mobile app, confirm the VPS environment appears under **Settings → Environments**, and open a thread there as well.

   Free T3 Connect links up to 3 host machines (phones and browsers don't count). If the environment doesn't appear on a device, compare the signed-in account on both sides, check `t3 connect status`, outbound TCP/UDP 7844, and clock sync (see T3 Code's T3 Connect troubleshooting guide).

   **Backup onboarding — yes, run this on the VPS inside your SSH session, not on your laptop or phone:** `t3 connect --for you@example.com` (use your verified T3 account email) requests approval without signing in on the headless box. It prints a code — save it, then in the desktop app click the T3 Connect notification (or open account menu → **T3 Connect**), confirm the code matches, and select **Add machine**. The background service connects it automatically. `t3 up` in step 5 is also run on the VPS over SSH; it prints a sign-in link that you complete on any device.

Hand off: open a thread against the VPS in T3 Code with **Full access** mode (composer → **Permissions**, or `mod+shift+a`), and paste this prompt:

```text
Set up the tasks-app dev environment on this VPS following Phase 2 of the
"Dev environment on a VPS (headless Linux)" section in README.md, using the
commands there as a reference. You have sudo for setup; first check
`gh auth status` and confirm the active GitHub account is vakya-sutra (stop
and ask me if it isn't).

Install Docker Engine + Compose from Docker's official apt repo, add our user
to the docker group, and tell me when to reconnect over SSH so the group and
~/.config/environment.d PATH apply to the T3 service (restart it with
`t3 service restart`). Then clone https://github.com/radlakha/tasks-app.git,
run npm install, `npx supabase start` / `status`, create `.env.local` from the
local status, and start `npm run dev`.

Verify with `npm run test:e2e` (and `npm run test:e2e:regression` for an
occasional DB-reset sanity run), stopping the local Supabase stack between
runs to save RAM. Report the `test-results/` screenshots and
`playwright-report/` result, and visually confirm the running app in a T3 Code
streamed browser tab using `preview_*` tools so I can check it from my laptop
or phone.

You may push short-lived branches and open PRs (Vercel previews deploy
automatically), but ask for my explicit approval before any hosted Supabase
`db push`, tag/release, or production deploy. Never switch the active GitHub
account.
```

Note that Phase 2 adds your user to the `docker` group; because `systemd --user` is already running for the T3 service, the group takes effect only after `sudo loginctl terminate-user "$USER"`, a fresh SSH login, and `t3 service restart` (a plain reconnect is not enough).

### Phase 2 — Setup reference (run by the T3 Code agent)

1. Update the base image and install the basics:

   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y curl git unzip ufw
   ```

2. Install Docker Engine and the Compose plugin from Docker's official apt repository (Docker Desktop does not exist on Linux):

   ```bash
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt update
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   sudo systemctl enable --now docker
   sudo usermod -aG docker "$USER"
   sudo loginctl terminate-user "$USER"   # end the old systemd --user manager
   ```

   After the termination, reconnect over SSH once and run `t3 service restart` so the T3 service inherits the docker group (and the updated `PATH` from `environment.d`):

   ```bash
   systemctl --user show-environment | grep '^PATH='
   t3 service restart
   docker run hello-world   # verify the daemon works without sudo
   ```

3. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/radlakha/tasks-app.git && cd tasks-app
   npm install
   ```

4. Start the local Supabase stack (pulls the Docker images) and read its URLs/keys:

   ```bash
   npx supabase start    # migrations + seed applied
   npx supabase status
   npx supabase stop     # between test runs, to release RAM on a small box
   ```

5. Create `.env.local` and fill in `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` from `npx supabase status`:

   ```bash
   cp .env.example .env.local
   ```

6. Run the dev server (it binds `0.0.0.0:3000`), and view it through a T3 Code streamed browser tab (`http://localhost:3000`) or a forwarded port from the thread's **Servers** list. Keep ufw denying inbound app ports — no `ufw allow 3000/tcp`:

   ```bash
   npm run dev
   ```

7. Verify with the acceptance tests and a visual check:

   ```bash
   npm run test:e2e               # primary; Playwright uses :3100 and its own Chromium
   npm run test:e2e:regression    # occasional sanity run (resets the local DB first)
   ```

   Screenshots (`screenshot: "on"`) and failure traces go to `test-results/`, with the HTML report in `playwright-report/` (`open: "never"` on this headless box). The full parallel suite occasionally flakes a couple of specs right after `supabase db reset`; the configured 1 local retry succeeds. **Acceptance check for Phase 2:** `npm run test:e2e` passes and you visually confirm the app in a T3 Code streamed browser tab from your laptop or phone — the agent can navigate, click, and take screenshots via `preview_*` tools, and you can annotate, record flows, or tap **Open on this device** on mobile. The same browser lets you inspect Vercel preview URLs.

8. Work through PRs and respect the deploy gates. The `t3` background service plus user lingering keep threads and the dev server alive without a laptop or a separate terminal multiplexer. Check `gh auth status` before any remote task, push short-lived branches and open PRs (Vercel previews auto-deploy), and ask for explicit approval before any hosted Supabase `db push`, tag/release, or production deploy.

Hosted/prod deployment is the separate [Deployment](#deployment) flow below — the VPS above is just the dev environment.

## Deployment

### Prerequisites

- A hosted Supabase project
- A Vercel project

### Steps

1. Link the repo to your hosted Supabase project and apply the migrations:

   ```bash
   npx supabase link --project-ref <project-ref>
   npx supabase db push
   ```

2. In your Vercel project, add the hosted project values for these environment variables:

   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`

3. Import this repository into Vercel and deploy.

## Releases

### v0.2.0 — Acceptance Test Driven Development

This release marks the point in development where we established Acceptance Test Driven Development (ATDD): every feature ships with Playwright acceptance specs — spanning the browser and API acceptance boundaries — written before the implementation and kept as regression coverage (`npm run test:e2e`).
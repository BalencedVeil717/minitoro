# Minitoro

Server monitoring system and Discord bot for a self-hosted Minecraft server running on an Ubuntu VM.

## How It Works

Minitoro consists of five components:

- **Agent** – Collects CPU, RAM, and disk usage using `psutil` every 60 seconds and sends the readings to the API.
- **API** – FastAPI service that stores the latest system reading. `GET /lastcall` reports one of three states: `ok`, `stale`, or `no_data`.
- **Caddy** – HTTPS reverse proxy that exposes only the `GET /lastcall` endpoint.
- **Worker** – Cloudflare Worker scheduled to run every minute. It polls `/lastcall`, stores the latest state in KV, and sends a Discord webhook notification when the state changes. It also pings Healthchecks.io on every run to monitor the Worker's own availability.
- **Bot** – Discord bot providing `/ping`, `/metrics`, `/world`, `/whois`, and the owner-only `/reload_hashes` command. It reads Minecraft server data files in read-only mode.

## Project Structure

```text
minitoro/
├── apps/
│   ├── agent/
│   ├── api/
│   └── bot/
├── worker/
└── deploy/
```

- `apps/agent/` – System monitoring agent.
- `apps/api/` – FastAPI service.
- `apps/bot/` – Discord bot.
- `worker/` – Cloudflare Worker for monitoring and notifications.
- `deploy/` – Systemd units, service drop-ins, and Caddy configuration used on the VM. Contains no secrets.

## Local Development

1. Install dependencies:

   ```bash
   uv sync --all-packages
   ```

2. Configure the bot by creating an `.env` file inside `apps/bot/`:

   ```env
   BOT_TOKEN=your_dev_bot_token
   MINITORO_MINECRAFT_DIR=./minecraft
   ```

   Use a separate development bot token. Place copies of the required Minecraft data files inside `apps/bot/minecraft/` (Git-ignored).

3. Start the bot from `apps/bot/`:

   ```bash
   uv run python -m bot.main
   ```

4. Run the Cloudflare Worker from `worker/`:

   ```bash
   npx wrangler dev --test-scheduled
   ```

## Deployment

Deploy updates to the Ubuntu VM:

```bash
cd /opt/minitoro
git pull
uv sync --all-packages
sudo systemctl restart minitoro-api minitoro-agent minitoro-bot
```

Set the following environment variable when running `uv`:

```bash
UV_PYTHON_INSTALL_DIR=/opt/uv-python
```

Deploy the Cloudflare Worker separately:

```bash
cd worker
npx wrangler deploy
```

## Secrets & Configuration

Secrets are never committed to the repository.

| Secret / Variable | Location |
|---|---|
| `BOT_TOKEN` | Root-only environment file on the VM |
| `WEBHOOK_URL` | Cloudflare Wrangler secret |
| `HEALTHCHECKS_URL` | Cloudflare Wrangler secret |
| `API_URL` | Cloudflare Worker variable |
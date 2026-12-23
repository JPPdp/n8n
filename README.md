# Local n8n

Local n8n instance for workflow development.

## Start

1. Copy `.env.example` to `.env` and set `N8N_ENCRYPTION_KEY` to a long random string.
2. Start n8n:

```powershell
docker compose up -d
```

3. Open [http://localhost:5678](http://localhost:5678) and create the owner account.

## Stop

```powershell
docker compose down
```

Workflow data stays in the Docker volume `n8n_data`.

## Import a workflow

In n8n, use **Import from File** and choose a JSON file from `workflows/`.

Included sample:

- `workflows/scheduled-event-slack-notify.json` — webhook to Slack message. Replace the Slack URL placeholder before activating.

## Secrets

Do not commit `.env`, Slack webhook URLs, API tokens, or production workflow exports that contain credentials.

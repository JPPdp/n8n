# n8n automation workflows

Local n8n setup and the workflows built for webhook intake, Slack alerts, CRM export, customer follow-up, and AI scheduling.

The JSON files in `workflows/` are sanitized for sharing. Replace placeholder secrets, Slack webhook URLs, and API tokens in n8n before activating a workflow.

## Start local n8n

1. Copy `.env.example` to `.env` and set `N8N_ENCRYPTION_KEY` to a long random string.
2. Start n8n:

```powershell
docker compose up -d
```

3. Open [http://localhost:5678](http://localhost:5678) and create the owner account.

Stop n8n with `docker compose down`. Workflow data stays in the Docker volume.

## Import a workflow

In n8n, use **Import from File** and choose a JSON file from `workflows/`.

## Workflow gallery

### Scheduled Slack notifications

![Scheduled Slack workflows](docs/images/scheduled-slack-workflows.png)

This canvas shows three versions of the same idea: a webhook receives a person and a schedule, the workflow builds a message, and Slack is notified.

| Workflow | File | What it does |
|---|---|---|
| Simple Slack notify | `workflows/scheduled-event-slack-notify.json` | Three nodes: webhook, build message, send to Slack. No duplicate check. |
| Slack notify with record | `workflows/test.json` | Webhook, build message, check whether this person was already messaged, send Slack, then save the record. |
| Scheduled person with validation | `workflows/notify-slack-of-scheduled-person.json` | Validates name, email, and number, defaults a missing time to now, skips a repeat email plus time, posts Slack, and stores the row with a timestamp. |

Sample payload:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "number": "+639171234567",
  "event_name": "Technical Interview",
  "schedule_at": "2027-01-05T10:00:00+08:00"
}
```

### Webhook connectivity and simple Slack send

![Webhook 200 and Slack](docs/images/webhook-200-and-slack.png)

| Workflow | File | What it does |
|---|---|---|
| Basic Webhook (200 OK) | `workflows/basic-webhook-200-ok.json` | Accepts a POST, returns `{ "status": "ok" }` with HTTP 200. Used to prove webhook plumbing. |
| Slack HTTP send | `workflows/scheduled-event-slack-notify.json` | Builds a text message and posts it to a Slack incoming webhook. |

### NPS survey loop

![NPS loop](docs/images/nps-loop.png)

| Workflow | File | What it does |
|---|---|---|
| NPS Survey Sender | `workflows/nps-survey-sender-sinch.json` | CRM webhook authenticates the request, returns 202, waits, then sends a survey SMS through Sinch. |
| NPS Loop | `workflows/nps-loop-messagemedia.json` | Two webhook branches: schedule the survey SMS, then handle the polling.com score. Promoters can get a Google review SMS. Concierge is emailed on every response. |

### Birdeye customer assignment

![Birdeye customer assignment](docs/images/birdeye-customer-assignment.png)

| Workflow | File | What it does |
|---|---|---|
| Customer Assignment Tracker | `workflows/customer-assignment-tracker.json` | Birdeye inbound texts route to Slack by team. Unique customers are stored once, and repeat messages the same day do not spam Slack. |
| GHL Slack notifications | `workflows/ghl-slack-notifications.json` | Authenticated webhook validates name, email, and phone, then posts a Slack notice. |

### SuiteCRM opportunities export

The SuiteCRM workflow is an authenticated export API.

| Workflow | File | What it does |
|---|---|---|
| SuiteCRM Opportunities Export | `workflows/suitecrm-opportunities-export.json` | Checks an API key, gets an OAuth2 token, pages through SuiteCRM Opportunities, flattens the records, and returns JSON. |

### AI scheduling assistant

![Schedule this work](docs/images/schedule-this-work.png)

| Workflow | File | What it does |
|---|---|---|
| Schedule this work | `workflows/schedule-this-work.json` | A dispatcher asks in plain English who can do a job. Claude extracts the job type, date, and account. Code checks the official catalog, technician skills, and Sonar calendars, then recommends a morning or afternoon window. It does not book the job. A nightly sync rebuilds skill stats from completed jobs. |

### Sonar install welcome email

| Workflow | File | What it does |
|---|---|---|
| Sonar Job Created Webhook | `workflows/sonar-job-created-webhook.json` | Listens for Sonar job events. When an install is scheduled for the first time, it looks up the customer and sales person, then sends a branded HTML welcome email with the install date and arrival window. |

## Workflow files

| File | Source workflow |
|---|---|
| `workflows/test.json` | Combined canvas export used for the Slack notification screenshots |
| `workflows/scheduled-event-slack-notify.json` | Scheduled event Slack notify |
| `workflows/notify-slack-of-scheduled-person.json` | Notify Slack of scheduled person |
| `workflows/basic-webhook-200-ok.json` | Basic Webhook (200 OK) |
| `workflows/ghl-slack-notifications.json` | GHL Slack notifications |
| `workflows/nps-survey-sender-sinch.json` | NPS Survey Sender (Sinch + polling.com) |
| `workflows/nps-loop-messagemedia.json` | NPS Loop (Merged — MessageMedia + polling.com) |
| `workflows/customer-assignment-tracker.json` | Customer Assignment Tracker |
| `workflows/suitecrm-opportunities-export.json` | SuiteCRM Opportunities Export (v8 OAuth2) |
| `workflows/sonar-job-created-webhook.json` | Sonar Job Created Webhook |
| `workflows/schedule-this-work.json` | Schedule this work |

## Secrets

Do not commit `.env`, live Slack webhook URLs, API tokens, passwords, or unsanitized production exports. After import, put real credentials in n8n credentials or environment variables.

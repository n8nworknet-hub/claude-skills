---
name: n8n
description: Drives n8n workflows through the n8n public REST API and webhooks — list, inspect, publish or unpublish, trigger, and read execution results. Use when the user wants to run, switch on or off, or check the results of an n8n workflow.
---

# n8n workflows over the API

## Setup

- Base URL in `N8N_URL` (self-hosted: `https://<your-host>`; n8n Cloud: `https://<name>.app.n8n.cloud`). Ask the user if it is not set.
- API key in `N8N_API_KEY` (Settings → n8n API). Send it as the `X-N8N-API-KEY` header. Never print it.
- The public API works on self-hosted n8n and on paid n8n Cloud plans, not on the free trial.

## Calls

List workflows (paginate with `limit`, max 250, and the `nextCursor` value):
```bash
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/workflows?limit=100"
```

Get one workflow:
```bash
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/workflows/<id>"
```

Switch on (publish) or off (unpublish). Older n8n versions use `/activate` and `/deactivate` instead:
```bash
curl -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/workflows/<id>/publish"
curl -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/workflows/<id>/unpublish"
```

Trigger a workflow that starts with a Webhook node. Use the HTTP method set on the node. The production URL works only while the workflow is on; the test URL only while the editor is listening for a test event:
```bash
curl -s -X POST "$N8N_URL/webhook/<path>" -H "Content-Type: application/json" -d '{"key":"value"}'
curl -s -X POST "$N8N_URL/webhook-test/<path>" -H "Content-Type: application/json" -d '{"key":"value"}'
```

Execution history and results (`includeData=true` adds node output; filter with `status=error|success|waiting`):
```bash
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/executions?workflowId=<id>&limit=10"
curl -s -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/executions/<execution-id>?includeData=true"
```

Retry a failed execution:
```bash
curl -s -X POST -H "X-N8N-API-KEY: $N8N_API_KEY" "$N8N_URL/api/v1/executions/<execution-id>/retry"
```

`POST /api/v1/workflows/<id>/run` is not a plain "run now": it re-runs the workflow from existing run data and needs `runData` and `destinationNode` in the body. To simply start a workflow, use its webhook.

## Steps

1. "Run" or "trigger" → find the workflow's Webhook node path and call the webhook.
2. "Show results" → fetch the latest executions and show status, start time and errors; add `includeData=true` when the user needs the output.
3. "Turn on/off" → publish or unpublish. If the workflow serves production traffic, confirm with the user first.
4. Show responses as short tables, not raw JSON dumps.

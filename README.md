# FAA Airport Status Scraper A2A Agent

A [Agent-to-Agent (A2A) protocol v1.0](https://a2a-protocol.org/latest/) Agent Card and JSON-RPC 2.0 server for the public [FAA Airport Status Scraper Apify Actor](https://apify.com/benthepythondev/faa-airport-status-scraper). AI agents discover the card at `/.well-known/agent-card.json`, read its two skills, and send a task to `POST /a2a`. The server runs the Apify Actor, maps the response to A2A task artifacts, and returns normalized FAA NAS Status airport event rows or a deterministic status summary.

Everything uses the Python standard library (Python 3.9 or newer). There are no third-party dependencies.

## What is in this repository

| File | Purpose |
| --- | --- |
| `server.py` | A2A v1.0 HTTP server: `GET /.well-known/agent-card.json`, `GET /.well-known/agents.json`, `POST /a2a` (JSON-RPC 2.0), `GET /health`. |
| `agent-card.json` | Committed A2A v1.0 Agent Card for the FAA Airport Status Scraper agent. |
| `agents.json` | `agents.json` catalog entry (array format) with the agent's two capabilities and JSON Schemas. |
| `data/faa-airport-status-scraper-actor.json` | Snapshot of the live Apify Store metadata used to build the card. |
| `scripts/generate_card.py` | Regenerates the card, catalog and snapshot from the public Apify Store API (`--write`, `--check`). |
| `tests/test_server.py` | Offline test suite: card schema, JSON-RPC methods, task lifecycle, cancellation, auth, text intent, summary math, and a local mock of the Apify API. |
| `Dockerfile` | Container entry point for the server. |

## Quick start

```bash
git clone https://github.com/benthepythondev00/apify-faa-airport-status-scraper-a2a.git
cd apify-faa-airport-status-scraper-a2a
python3 -m unittest discover -s tests -v

export APIFY_TOKEN=<your Apify API token>
export A2A_PUBLIC_URL=https://your-agent-host.example
python3 server.py --host 127.0.0.1 --port 8787
```

`GET /health` returns `{"status": "healthy"}`. The Agent Card is served at `http://127.0.0.1:8787/.well-known/agent-card.json`.

Environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `APIFY_TOKEN` | yes for airport status lookups | Apify API token used to run `benthepythondev/faa-airport-status-scraper`. |
| `A2A_PUBLIC_URL` | recommended | Public HTTPS origin baked into the served card and catalog URLs. |
| `A2A_BEARER_TOKEN` | when exposed publicly | When set, `POST /a2a` requires `Authorization: Bearer <token>` and the served card declares the bearer scheme. |
| `APIFY_BASE_URL` | no | Override the Apify API base (default `https://api.apify.com`). |
| `A2A_ACTOR_ID` | no | Override the Actor id (default `benthepythondev~faa-airport-status-scraper`). |
| `A2A_RUN_TIMEOUT` | no | Seconds to wait for one Actor run (default `240`). |

The committed `agent-card.json` and `agents.json` use the RFC 2606 reserved host `https://apify-faa-airport-status-scraper-a2a.example.com` as the deployment placeholder. The server replaces that origin at request time with `A2A_PUBLIC_URL` (or the request `Host` header), so the card served at `/.well-known/agent-card.json` always advertises the real endpoint. If you deploy the server at `https://agent.example.org`, set `A2A_PUBLIC_URL=https://agent.example.org` and the served interface URL becomes `https://agent.example.org/a2a`.

## Agent Card

The card at `GET /.well-known/agent-card.json` follows the A2A v1.0 AgentCard shape:

- `supportedInterfaces`: one JSON-RPC interface (`protocolBinding: "JSONRPC"`, `protocolVersion: "1.0"`) at `/a2a`.
- `provider`: `benthepythondev`, `https://apify.com/benthepythondev`.
- `documentationUrl` and skill links: the live product page on apify.com.
- `capabilities`: `streaming`, `pushNotifications` and `extendedAgentCard` are `false`.
- `skills`: `faa.airport_status` and `faa.status_summary`.
- Caching headers: `Cache-Control: public, max-age=3600` and an `ETag` (conditional `If-None-Match` returns 304).

The same server serves `GET /.well-known/agents.json`, an array-based multi-agent catalog entry with each capability's `input_schema` and `output_schema` (see [agents.json spec](https://www.a2a-registry.org/resources/agents-json-spec)).

## Skills

### `faa.airport_status`

Runs the Actor and returns one row per current FAA NAS Status airport event matching the requested airport codes. The input maps directly to the Apify Actor input:

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `airportIds` | string | `""` | Optional comma-separated FAA airport codes such as `ATL,EWR`. Leave empty for all active events. Codes are normalized to uppercase, deduplicated and limited to 50 codes and 200 characters. |
| `maxResults` | integer | `3` | Maximum rows saved to the default dataset, 1 to 1000. Each saved row is one pay-per-event result charge. |

Each row contains `airport_id`, `airport_name`, `latitude`, `longitude`, `event_types`, `event_text`, `event_start`, `event_end`, `event_updated_at`, `arrival_rate`, `arrival_runways`, `departure_runways`, `configuration_updated_at`, `source` and `scraped_at`. Fields the upstream feed does not provide are `null`, never guessed. `event_types` lists every active event for the airport from `ground_stop`, `ground_delay`, `airport_closure`, `free_form`, `arrival_delay`, `departure_delay` and `deicing`.

Output artifact: JSON with `skill`, `input`, `count`, `items` and the `runId`, `datasetId` and `source` (the apify.com product page), plus a plain-text summary part.

Representative row from a public Actor run (run `nQPmiaZGyVd0C1d7Y`, dataset `GGps8l3b2c7xJsxaJ`, 2026-11-24):

```json
{
  "airport_id": "DAL",
  "airport_name": "Dallas Love Field",
  "latitude": 32.848,
  "longitude": -96.8512,
  "event_types": "departure_delay",
  "event_text": null,
  "event_start": null,
  "event_end": null,
  "event_updated_at": null,
  "arrival_rate": 36,
  "arrival_runways": "31R/31L",
  "departure_runways": "31R/31L",
  "configuration_updated_at": "2026-11-24T11:27:34Z",
  "source": "FAA NAS Status",
  "scraped_at": "2026-11-24T19:32:41.822849+00:00"
}
```

### `faa.status_summary`

Runs the same query and computes aggregates from the returned rows only:

- `result_count`
- `airports_with_events`: rows with at least one listed event type
- `event_type_counts`: count of each event type across `event_types`
- `arrival_rate`: `count`, `min`, `max`, `mean` and `median` over numeric arrival rates
- `airports_with_arrival_rate` and `airports_with_runway_config`
- `missing_fields`: per-field missing counts for `event_text`, `event_start`, `event_end`, `event_updated_at`, `arrival_rate`, `arrival_runways`, `departure_runways` and `configuration_updated_at`
- `top_airports_by_arrival_rate`: up to five rows with `airport_id`, `airport_name`, `arrival_rate` and `event_types`, sorted by arrival rate descending then airport code

No figure is estimated or invented. If the Actor fails or returns no rows, the task fails with the Actor's own error rather than reporting an empty summary.

## JSON-RPC endpoint

Send JSON-RPC 2.0 requests to `POST /a2a` with the A2A `A2A-Version: 1.0` header. Methods implemented: `SendMessage`, `GetTask`, `ListTasks`, `CancelTask`. Unsupported capabilities return the A2A error codes: `-32004` for streaming and extended card requests, `-32003` for push notification configuration, `-32001` for unknown tasks, `-32002` for canceling a finished task, `-32009` for an unsupported `A2A-Version`.

Airport status example:

```bash
curl -s -X POST http://127.0.0.1:8787/a2a \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "msg-1",
        "role": "ROLE_USER",
        "parts": [
          {"data": {"airportIds": "ATL,EWR", "maxResults": 25}}
        ]
      }
    }
  }'
```

The response is `{"result": {"task": {...}}}` with `status.state` set to `TASK_STATE_COMPLETED` and the rows in `artifacts[0].parts[0].data`. A plain-text part also works: `"Show FAA airport status for ATL and EWR, 25 results"` maps to `airportIds=ATL,EWR` and `maxResults=25`. Add `configuration.returnImmediately: true` to return the task before the Actor finishes, then poll `GetTask` or call `CancelTask`.

Summary example: include `"skill": "faa.status_summary"` in the data part, or write a request such as `"Summarize FAA airport status for ATL"`.

A task is kept in process memory (last 500 tasks) and is not persisted across restarts. Use `historyLength` and `includeArtifacts` on `GetTask` and `ListTasks` to control response size.

## Deploying

Run behind an HTTPS reverse proxy and set `A2A_PUBLIC_URL` to the public origin. Set `A2A_BEARER_TOKEN` whenever the endpoint is reachable from the public internet, because every successful request runs the paid Apify Actor on the server's Apify account.

```bash
docker build -t faa-airport-status-a2a .
docker run --rm -p 8787:8787 \
  -e APIFY_TOKEN=<your Apify token> \
  -e A2A_PUBLIC_URL=https://your-agent-host.example \
  -e A2A_BEARER_TOKEN=<random token> \
  faa-airport-status-a2a
```

## Registry discovery

- Agent Card: `https://<your-host>/.well-known/agent-card.json`
- Multi-agent catalog: `https://<your-host>/.well-known/agents.json`
- Public A2A registries can index the card URL once the server is reachable; the A2A protocol discovery guide lists well-known URI and registry mechanisms: https://a2a-protocol.org/latest/topics/agent-discovery/

## Keeping the card current

```bash
python3 scripts/generate_card.py --check   # compares live Apify Store metadata with the committed files
python3 scripts/generate_card.py --write   # refreshes data/faa-airport-status-scraper-actor.json, agent-card.json and agents.json
```

The generator reads the public Apify Store API and needs no key. `--check` exits non-zero if the Actor title, description, version, icon, categories, pricing model or example input drifts from the committed snapshot.

## Frequently asked questions

**What does this agent return?** It returns normalized FAA NAS Status airport event rows: airport code and name, coordinates, active event types such as ground stops, ground delays, closures and arrival or departure delays, event text and time windows, arrival rate, arrival and departure runways, configuration update time, source and scrape time.

**Who is it for?** Aviation operations teams, travel and disruption dashboards, logistics planners and AI agents that need current US airport delay and closure data as structured JSON.

**What does a call cost?** Every successful request runs the FAA Airport Status Scraper Actor on Apify, which is pay-per-event: on the Free plan $0.002 per saved result row plus a $0.00005 Actor start fee. Current prices and plan discounts are on the product page: https://apify.com/benthepythondev/faa-airport-status-scraper

**Does it need an Apify account?** The server needs an `APIFY_TOKEN` for the Apify account that runs the Actor. Callers only need network access to this server, plus the bearer token if `A2A_BEARER_TOKEN` is set.

**Does it call the FAA directly?** No. The server runs the Apify Actor, which reads the official FAA NAS Status airport events API and normalizes the response. Public Actor statistics on 2026-12-16 showed 136 total runs, 2 users, 1 user in the last 30 days and 29 successful runs of 29 in the last 30 days.

**What happens when no airport matches?** The Actor raises an explicit empty-result error and the A2A task ends in `TASK_STATE_FAILED` with that message, so an agent never mistakes an outage for a quiet airport day.

**Is there a hosted endpoint?** No. This repository is a self-hostable server plus the committed Agent Card and catalog. Deploy it on your own HTTPS origin and set `A2A_PUBLIC_URL`.

## Pricing and terms

The FAA Airport Status Scraper Actor is pay-per-event on Apify; the live prices, limits and terms are on the product page: https://apify.com/benthepythondev/faa-airport-status-scraper

This project is an independent A2A wrapper around the public Apify Actor. It is not endorsed by Apify or by the Federal Aviation Administration. The Actor page on apify.com is the authoritative source for pricing and terms. The upstream data source is the FAA NAS Status API at https://nasstatus.faa.gov/.

## License

MIT. See `LICENSE`.

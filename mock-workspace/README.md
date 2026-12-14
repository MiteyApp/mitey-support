# Mitey — Mock API Samples

A ready-to-open Mitey **workspace** demonstrating every protocol and feature
against the local mock API stack: HTTP basics, auth (API key / Bearer / Basic /
OAuth2), folder inheritance, TLS / mTLS, WebSocket, gRPC, MCP, raw / form /
multipart / binary-file / GraphQL request bodies, pre/post-request scripting (`mt.*`), and
letting an AI agent use your secrets without Mitey ever giving it their values.

This folder is a self-contained, **relocatable** workspace — clone it anywhere and
open it in Mitey (File → Open Workspace…). It contains no machine-specific paths.

## Prerequisites

The requests target the mock backend (`http://localhost:8080`, `https://localhost:8443`,
etc.). Start it first — see the [`mock-server/`](../mock-server/README.md) stack:

```sh
cd mock-server && docker compose up -d   # or: docker-compose up -d
```

Then in Mitey: **Open workspace** → select this `mock-workspace` directory, pick the
**Local** environment, and send any request.

**Exception:** `Realtime/MCP` doesn't use the mock stack at all — it spawns the
community [`@modelcontextprotocol/server-everything`](https://github.com/modelcontextprotocol/servers)
locally over the **stdio** transport via `npx` (Node.js required; the first Connect
downloads the package). Hit **Connect**, pick a tool (`echo`, `add`, …), and **Call**.

**Exception:** `GraphQL/*` doesn't use the mock stack either — the mock backend has no
GraphQL service, so these target the free public [Countries GraphQL
API](https://countries.trevorblades.com/) (no auth). Repoint them at any GraphQL endpoint
by editing the **`gqlBaseUrl`** variable in the **Local** environment.

## Workflows

The **Submission lifecycle** workflow (sidebar → **Workflows**, stored in
`.flows/submission-lifecycle.flow.yaml`) chains the requests in **`Workflow Demo/`**
against the mock stack's job API (`http://localhost:8090`, the `jobsBaseUrl` variable):

1. **Log in** — extracts `token` (marked secret). The folder's auth sends it as a Bearer
   token, which is all it takes for every later step to run after this one.
2. **Create submission** — expects `201`, extracts `submissionId`.
3. **Upload file** — repeats for each name in the `files` workflow variable, two at a time.
4. **Submission status** — polls every second until `status` is `done` (fails early on
   `failed`; set the `title` workflow variable to `fail` to see it).
5. **Submit** — extracts `receipt`.
6. **Notify (flaky)** — fails twice with `503` and `Retry-After: 1`, then succeeds; the
   step retries up to four times.

The workflow's own variables (its **Variables** tab) hold `title`, `files` and a
`requestId` of `{{$guid}}`. Dynamic values are generated once per run, so every step sends
the same `X-Request-Id`.

Press **Run** and watch it go, or run it headless:
`mitey run "Submission lifecycle" --workspace . --env Local`.

## TLS / mTLS

The **`TLS/`** folder targets the mock stack's mTLS listener (`https://localhost:8443`).

- **Custom CA** — trusts the bundled mock CA, no client identity.
- **mTLS (client cert)** — overrides on the request itself: its own CA + PKCS#12 client
  identity, set on its **Cert** tab.
- **Registered mTLS (host cert)** — sets *nothing*. It works once you register the client
  identity against the host in the **☰ ▸ Certificates…** dialog:

  | field | value |
  |---|---|
  | Host | `localhost:8443` |
  | CA bundle | `<workspace>/.assets/certs/ca.pem` |
  | Client cert | `<workspace>/.assets/certs/client.p12` |
  | PKCS#12 password | `impostor` |

  Certificates are keyed by host, not by folder, so that one entry covers every request
  to `localhost:8443` wherever it lives in the tree. Open the request's **Cert** tab to
  see the read-only **Registered certificate** panel naming the entry it matched.

  The entry is stored on your machine (outside the workspace), which is why it isn't
  shipped with these files — cert paths are machine-specific.

## GraphQL

The **`GraphQL/`** folder uses the **GraphQL** body mode — a query plus a JSON variables
object, sent as an `application/json` POST of `{ "query": …, "variables": … }`.

- **GraphQL query** — a plain query (no variables) listing the world's continents.
- **GraphQL query with variables** — `country(code: $code)`, with the variables pane holding
  `{ "code": "{{countryCode}}" }`. Note the `{{countryCode}}` — variables support the same
  `{{variable}}` substitution as the rest of a request, so the value comes from the **Local**
  environment (`US`); change it there (or override per-environment) to query another country.

## Scripting (pre/post-request `mt.*`)

The **`Scripting/`** folder shows Mitey's scripting. Scripts use the Mitey-native
`mt.*` API; the Postman-style `pm.*` is also available as an alias for compatibility. Open
a request and look at its **Pre-request** / **Post-request** script tabs; the Tests tab shows
`mt.test(...)` results after sending.

- **Pre-request — set variables** — a pre-request script computes a timestamp + nonce and
  `mt.variables.set(...)`s them, so the request templates them in via `{{ts}}` / `{{nonce}}`.
- **Post-request — tests** — `mt.test(...)` + `mt.expect(...)` assertions on status, timing,
  JSON body, and response headers.
- **Chain 1 — capture a value** → **Chain 2 — reuse the captured value** — Chain 1 extracts a
  value from the response and `mt.environment.set("requestId", …)`; Chain 2 reads it back as
  `{{requestId}}` (run them in order). Chain 2's pre-request script fails fast if it's run
  first.

## AI agents (MCP): use secrets without being given them

The **`AI Agents/`** folder is a walkthrough of what Mitey lets an AI agent do with your
credentials. The agent can use them, but Mitey never gives it a value. Connect an agent first
(status bar → **Connect MCP**), keep Mitey open, select the **Local** environment, and
ask the agent to run the requests **in order**. Everything you approve shows up under
**Connect MCP → Secrets** and **Writes**, and every call under **Activity**.

1. **Log in and capture the token**: a client-credentials login against the mock OAuth
   server. Its **Settings → AI agents** hides the response from agents (they get only
   its shape) and saves `access_token` into the secret **`{{agentToken}}`**.
   - It's a POST, so Mitey first asks whether the agent may run it. Answer **Always
     allow**.
   - The token is saved only once you approve the request. It appears under **Secrets →
     Waiting for approval** with what it would save. Approve it, and ask the agent to run
     it again.
2. **Use the token**: Bearer `{{agentToken}}` against `/bearer`. Mitey asks whether it may
   send the token, and to where (`http://localhost:8080`). Allow it and it answers 200;
   deny it (or don't answer) and it goes out without the token and answers 401.
3. **Echo the token back**: sends it in a header to `/anything`, which reflects every
   header. The agent sees `***` where the token was.
4. **Token in the query string**: query strings are often echoed or logged, so allowing
   this one needs an extra confirmation in the prompt.
5. **Delete something**: a DELETE, so Mitey asks before it runs (Allow once, for this
   session, always, or deny).

Agents are told to check first: they call `check_access` with the requests they plan to
run, and with `ask: true` Mitey opens the dialogs for all of them at once. Answer **Allow
everything to `http://localhost:8080` for this session** on one of them and the others for
that host are answered too.

`{{agentToken}}` starts empty: requests 2–4 only carry it once request 1 has captured it.
To stop answering prompts, set **Local** to **Allow** for secrets under **Agents → Rules**
(or pick the environment under **Remember "Always" for** in the prompt): the token then
goes to the hosts it's bound to without asking, and **Deny** there withholds it everywhere.
Approvals and bindings live in Mitey's app data, not in this workspace, so a fresh clone
starts with nothing approved.

## How file paths stay relocatable

Requests that reference on-disk files (TLS certs, the multipart upload payload) use the
built-in **`{{workspaceDir}}`** variable — the absolute path of the opened workspace —
so they resolve correctly wherever the folder is cloned:

- `TLS/*` → `{{workspaceDir}}/.assets/certs/{ca.pem,client.p12}`
- `HTTP Basics/POST multipart` and `PUT binary` → `{{workspaceDir}}/.assets/sample.txt`

`{{workspaceDir}}` is injected automatically; you don't define it in any environment.

## Bundled demo certs

`.assets/certs/` holds **throwaway** localhost certs used by the TLS examples:
`ca.pem` (the mock CA to trust) and `client.p12` (the mTLS client identity,
password **`impostor`**). They are demo-only — never reuse them.

These certs must match the CA the mock stack serves. That CA is **committed and
stable**: the mock's `certinit` reuses the committed `mock-server/certs/{ca.pem,server.pem,
server.key}` instead of regenerating, and the `ca.pem`/`client.p12` here are the
matching client side — so the mTLS example works out of the box, no sync needed.

> **If the CA is re-rolled** (`sh mock-server/certs/gen-certs.sh --force`), the certs
> here no longer match: copy the new `ca.pem` and `client.p12` from `mock-server/certs/`
> into `.assets/certs/` and commit. Symptom of a mismatch: the mTLS example fails with a
> TLS/verify error.

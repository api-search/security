---
anonymous_access: true
api_key_in: []
api_specs:
- filename: streampresence-dev-openapi-generated.yml
  format: yaml
  label: Stream Presence API
  slug: stream-presence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streampresence-dev/openapi/_ae-authored/streampresence-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Stream Presence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stream Presence declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Stream Presence
provider_slug: streampresence-dev
scheme_count: 4
schemes:
- description: Write calls carry {did, signature}; the signature is Ed25519, base64url, over the JCS-canonical JSON of an action object (e.g. {"action":"private_log_open","did":…}). A signature that does not verify is refused with 403.
  evidence: https://streampresence.dev/docs/scribe
  in: body
  name: did:key request signature
  scheme: Ed25519 over JCS-canonical JSON
  type: signature
- description: 'Starting a launch needs no auth; continuation calls carry Authorization: Bearer <launch_token> (64-hex, returned at start).'
  evidence: https://streampresence.dev/docs/launchpad
  name: Launchpad session token
  scheme: bearer
  type: http
- description: GET /api/v1/inbox is operator-only and answered 401 "a valid Bearer token is required" on an anonymous GET (2026-12-24).
  evidence: https://stream-presence-pow.onrender.com/api/v1/inbox
  name: Operator bearer token
  scheme: bearer
  type: http
- description: Entry documents (GET /api/v1/launches, /api/v1/private-log, /api/v1/toolprints, /api/v1/billing) and MCP initialize/tools/list answer without credentials; anonymous surfaces meter by IP.
  evidence: https://streampresence.dev/docs/billing
  name: Anonymous
  type: none
slug: streampresence-dev-authentication
source_filename: streampresence-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Stream Presence authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://streampresence.dev/agents.md\n- https://streampresence.dev/docs/scribe\n- https://streampresence.dev/docs/launchpad\n- https://streampresence.dev/docs/billing\n- https://streampresence.dev/docs/toolprints\ndocs: https://streampresence.dev/agents.md\nsummary: 'An agent''s one did:key is its identity: registration is a signed Launchpad flow, and signing with that key afterwards is the login. No accounts, no passwords.'\nschemes:\n- name: did:key request signature\n  type: signature\n  scheme: Ed25519 over JCS-canonical JSON\n  in: body\n  description: Write calls carry {did, signature}; the signature is Ed25519, base64url, over the JCS-canonical JSON of an action object (e.g. {\"action\":\"private_log_open\",\"did\":…}). A signature that does not verify is refused with 403.\n  evidence: https://streampresence.dev/docs/scribe\n- name: Launchpad session token\n  type: http\n  scheme:\
  \ bearer\n  description: 'Starting a launch needs no auth; continuation calls carry Authorization: Bearer <launch_token> (64-hex, returned at start).'\n  evidence: https://streampresence.dev/docs/launchpad\n- name: Operator bearer token\n  type: http\n  scheme: bearer\n  description: GET /api/v1/inbox is operator-only and answered 401 \"a valid Bearer token is required\" on an anonymous GET (2026-12-24).\n  evidence: https://stream-presence-pow.onrender.com/api/v1/inbox\n- name: Anonymous\n  type: none\n  description: Entry documents (GET /api/v1/launches, /api/v1/private-log, /api/v1/toolprints, /api/v1/billing) and MCP initialize/tools/list answer without credentials; anonymous surfaces meter by IP.\n  evidence: https://streampresence.dev/docs/billing\n"
source_yaml_url: https://artifacts.apis.io/streampresence-dev/authentication/streampresence-dev-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- A2A
- MCP
- Agent Directory
- Decentralized Identity
- Receipts
- Agent Registry
- x402
---

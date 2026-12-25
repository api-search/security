---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Overcome Stress Authentication
name_suffix: Authentication
oauth_flows: []
overview: Overcome Stress declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Overcome Stress
provider_slug: overcomestress-io
scheme_count: 2
schemes:
- description: Paid endpoints (GET /api/skills/{id}, GET /api/trajectories/{id}) answer HTTP 402 with a Lightning invoice and a macaroon (also in a WWW-Authenticate L402 header). After paying the invoice the client retries with Authorization L402 {macaroon}:{preimage}. No accounts, API keys or signup.
  format: L402 {macaroon}:{preimage}
  header: Authorization
  in: header
  name: L402
  scheme: L402
  token_lifetime_source: https://github.com/reitsmasieto-wq/overcome-stress-mcp/blob/main/api/server.py
  token_lifetime_text: Check expiry (24 hours)
  type: http
- description: GET /, /api/catalog, /api/skills/{id}/preview, /api/payment/{hash}/status, /api/stats and /health need no auth.
  name: none
  type: none
slug: overcomestress-io-authentication
source_filename: overcomestress-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Overcome Stress authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/reitsmasieto-wq/overcome-stress-mcp/blob/main/README.md\ndocs: https://github.com/reitsmasieto-wq/overcome-stress-mcp/blob/main/README.md#api-endpoints\nschemes:\n- name: L402\n  type: http\n  scheme: L402\n  in: header\n  header: Authorization\n  format: 'L402 {macaroon}:{preimage}'\n  description: Paid endpoints (GET /api/skills/{id}, GET /api/trajectories/{id}) answer HTTP 402 with a Lightning invoice and a macaroon (also in a WWW-Authenticate L402 header). After paying the invoice the client retries with Authorization L402 {macaroon}:{preimage}. No accounts, API keys or signup.\n  token_lifetime_text: 'Check expiry (24 hours)'\n  token_lifetime_source: https://github.com/reitsmasieto-wq/overcome-stress-mcp/blob/main/api/server.py\n- name: none\n  type: none\n  description: GET /, /api/catalog, /api/skills/{id}/preview, /api/payment/{hash}/status, /api/stats and /health\
  \ need no auth.\nnote: Read from the provider's GitHub README and api/server.py; api.overcomestress.io and overcomestress.io timed out on 2026-12-25 so the live /openapi.json could not be read.\n"
source_yaml_url: https://artifacts.apis.io/overcomestress-io/authentication/overcomestress-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Health
- Stress Management
- Wellness
- MCP
- Lightning Network
- L402
- Micropayments
- AI Agents
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MightyS Pulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: MightyS Pulse declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MightyS Pulse
provider_slug: mightys-dev
scheme_count: 2
schemes:
- applies_to: Ingest API (https://in.mightys.dev/api/v1/signals)
  evidence: '-H "X-App-Key: APP_KEY"'
  header: X-App-Key
  how_to_obtain: Sign in with an email code and create an app; the app gets an app key.
  location: header
  name: App Key
  note: '"The key identifies the app; it is not a secret and it ships inside your build." Each app also has compatibility keys for the TelemetryDeck v2 and Aptabase v0 formats ("Each app has three keys, one per format").'
  secret: false
  type: apiKey
- applies_to: MCP server (https://pulse.mightys.dev/mcp)
  evidence: 'send it as Authorization: Bearer pulse_pat_...'
  how_to_obtain: Dashboard, account menu, Access tokens; copied once.
  name: Personal read token
  note: Read-only; revocable; expires. Without a token only initialize, notifications/initialized, ping and tools/list are answered; tool calls without or with a wrong token get HTTP 401.
  scheme: bearer
  token_prefix: pulse_pat_
  type: http
slug: mightys-dev-authentication
source_filename: mightys-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pulse.mightys.dev/docs/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://pulse.mightys.dev/docs/\nsources:\n- https://pulse.mightys.dev/docs/\n- https://pulse.mightys.dev/docs/mcp/\n- https://pulse.mightys.dev/docs/switching/\nschemes:\n- type: apiKey\n  name: App Key\n  location: header\n  header: X-App-Key\n  applies_to: Ingest API (https://in.mightys.dev/api/v1/signals)\n  evidence: '-H \"X-App-Key: APP_KEY\"'\n  how_to_obtain: Sign in with an email code and create an app; the app gets an app key.\n  secret: false\n  note: '\"The key identifies the app; it is not a secret and it ships inside your build.\" Each app also has compatibility keys for the TelemetryDeck v2 and Aptabase v0 formats (\"Each app has three keys, one per format\").'\n- type: http\n  scheme: bearer\n  name: Personal read token\n  applies_to: MCP server (https://pulse.mightys.dev/mcp)\n  token_prefix: pulse_pat_\n  evidence: 'send it as Authorization: Bearer pulse_pat_...'\n  how_to_obtain: Dashboard, account menu,\
  \ Access tokens; copied once.\n  note: Read-only; revocable; expires. Without a token only initialize, notifications/initialized, ping and tools/list are answered; tool calls without or with a wrong token get HTTP 401.\ndocs: https://pulse.mightys.dev/docs/mcp/\n"
source_yaml_url: https://artifacts.apis.io/mightys-dev/authentication/mightys-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Analytics
- Product Analytics
- Privacy
- Mobile App
- Games
- SDK
- MCP
---

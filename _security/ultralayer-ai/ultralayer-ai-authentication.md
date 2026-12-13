---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ultralayer-ai-account-api-openapi.yml
  format: yaml
  label: Ultralayer Account API
  slug: ultralayer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-account-api-openapi.yml
- filename: ultralayer-ai-alert-api-openapi.yml
  format: yaml
  label: Ultralayer Alert API
  slug: ultralayer-ai-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-alert-api-openapi.yml
- filename: ultralayer-ai-filings-api-openapi.yml
  format: yaml
  label: Ultralayer Filings API
  slug: ultralayer-ai-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-filings-api-openapi.yml
- filename: ultralayer-ai-search-api-openapi.yml
  format: yaml
  label: Ultralayer Search API
  slug: ultralayer-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-search-api-openapi.yml
- filename: ultralayer-ai-signal-api-openapi.yml
  format: yaml
  label: Ultralayer Signal API
  slug: ultralayer-ai-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-signal-api-openapi.yml
- filename: ultralayer-ai-source-api-openapi.yml
  format: yaml
  label: Ultralayer Source API
  slug: ultralayer-ai-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-source-api-openapi.yml
auth_types: []
description: 'One account, three authentication mechanisms — each surface uses the one that fits it:'
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ultralayer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ultralayer declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Ultralayer
provider_slug: ultralayer-ai
scheme_count: 3
schemes:
- evidence: 'Create keys from the console dashboard and send them as a Bearer token on every request:'
  header: Authorization
  how_to_obtain: Create keys from the console dashboard.
  location: header
  name: Authorization
  type: apiKey
- evidence: Plugin and MCP connections do not use API keys. When you connect a host — ChatGPT, Claude, Cursor, or any other — it opens a browser window to sign in with your Ultralayer account, and the client holds a scoped token from then on.
  how_to_obtain: Sign in via the browser window when connecting a client; no token is manually copied.
  name: OAuth (plugin / MCP)
  type: oauth2
- evidence: app.ultralayer.ai and console.ultralayer.ai use standard browser sign‑in.
  how_to_obtain: Sign in with your Ultralayer account credentials in the browser.
  name: App and console browser sign‑in
  type: other
slug: ultralayer-ai-authentication
source_filename: ultralayer-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.ultralayer.ai/account/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.ultralayer.ai/account/authentication\nsources:\n- https://docs.ultralayer.ai/account/authentication\n- https://docs.ultralayer.ai/quickstart\ndescription: 'One account, three authentication mechanisms — each surface uses the one that fits it:'\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Create keys from the console dashboard and send them as a Bearer token on every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys from the console dashboard.\n- type: oauth2\n  name: OAuth (plugin / MCP)\n  evidence: Plugin and MCP connections do not use API keys. When you connect a host — ChatGPT, Claude, Cursor, or any other — it opens a browser\n    window to sign in with your Ultralayer account, and the client holds a scoped token from then on.\n  how_to_obtain: Sign in via the browser window when connecting a client; no token\
  \ is manually copied.\n- type: other\n  name: App and console browser sign‑in\n  evidence: app.ultralayer.ai and console.ultralayer.ai use standard browser sign‑in.\n  how_to_obtain: Sign in with your Ultralayer account credentials in the browser.\ndocs: https://docs.ultralayer.ai/account/authentication\n"
source_yaml_url: https://artifacts.apis.io/ultralayer-ai/authentication/ultralayer-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Finance
- Market Data
- Real-Time
- Stock Intelligence
---

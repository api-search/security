---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1322-io-accounts-api-openapi.yml
  format: yaml
  label: 1322 Monitors Accounts API
  slug: 1322-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-accounts-api-openapi.yml
- filename: 1322-io-client-api-openapi.yml
  format: yaml
  label: 1322 Monitors Client API
  slug: 1322-io-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-client-api-openapi.yml
- filename: 1322-io-dashboard-api-openapi.yml
  format: yaml
  label: 1322 Monitors Dashboard API
  slug: 1322-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-dashboard-api-openapi.yml
- filename: 1322-io-docs-api-openapi.yml
  format: yaml
  label: 1322 Monitors Docs API
  slug: 1322-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-docs-api-openapi.yml
- filename: 1322-io-health-api-openapi.yml
  format: yaml
  label: 1322 Monitors Health API
  slug: 1322-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-health-api-openapi.yml
- filename: 1322-io-limits-api-openapi.yml
  format: yaml
  label: 1322 Monitors Limits API
  slug: 1322-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-limits-api-openapi.yml
- filename: 1322-io-list-api-openapi.yml
  format: yaml
  label: 1322 Monitors List API
  slug: 1322-io-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-list-api-openapi.yml
- filename: 1322-io-media-api-openapi.yml
  format: yaml
  label: 1322 Monitors Media API
  slug: 1322-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-media-api-openapi.yml
- filename: 1322-io-monitoring-api-openapi.yml
  format: yaml
  label: 1322 Monitors Monitoring API
  slug: 1322-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-monitoring-api-openapi.yml
- filename: 1322-io-openapi-json-api-openapi.yml
  format: yaml
  label: 1322 Monitors Openapi.json API
  slug: 1322-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-openapi-json-api-openapi.yml
- filename: 1322-io-status-api-openapi.yml
  format: yaml
  label: 1322 Monitors Status API
  slug: 1322-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-status-api-openapi.yml
- filename: 1322-io-system-api-openapi.yml
  format: yaml
  label: 1322 Monitors System API
  slug: 1322-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-system-api-openapi.yml
- filename: 1322-io-track-api-openapi.yml
  format: yaml
  label: 1322 Monitors Track API
  slug: 1322-io-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-track-api-openapi.yml
- filename: 1322-io-untrack-api-openapi.yml
  format: yaml
  label: 1322 Monitors Untrack API
  slug: 1322-io-untrack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-untrack-api-openapi.yml
- filename: 1322-io-ws-api-openapi.yml
  format: yaml
  label: 1322 Monitors Ws API
  slug: 1322-io-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-ws-api-openapi.yml
auth_types: []
description: Authentication for 1322 API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: 1322 Monitors Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1322 Monitors declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: 1322 Monitors
provider_slug: 1322-io
scheme_count: 3
schemes:
- evidence: 'REST: query ?key=, header X-API-Key, or Authorization: Bearer <key>.'
  header: X-API-Key
  how_to_obtain: After purchase, the user gets their REST API key on https://1322.io/api-access
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'REST: query ?key=, header X-API-Key, or Authorization: Bearer <key>.'
  header: Authorization
  how_to_obtain: After purchase, the user gets their REST API key on https://1322.io/api-access
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'WebSocket: same, or query ?token=<key>.'
  how_to_obtain: After purchase, the user gets their per‑source WebSocket URL and WS key via Copy URL on https://1322.io/dashboard
  location: query
  name: WebSocket query token
  type: apiKey
slug: 1322-io-authentication
source_filename: 1322-io-authentication.yml
source_heading: Authentication Profile
source_url: https://1322.io/blog/fomo-app-api-tracker-guide
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://1322.io/blog/fomo-app-api-tracker-guide\nsources:\n- https://1322.io/blog/fomo-app-api-tracker-guide\n- https://docs.1322.io/#/?id=auth\n- https://1322.io/agents\n- https://1322.io/docs/agent-quickstart.md\ndescription: Authentication for 1322 API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'REST: query ?key=, header X-API-Key, or Authorization: Bearer <key>.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: After purchase, the user gets their REST API key on https://1322.io/api-access\n- type: http-bearer\n  name: Bearer\n  evidence: 'REST: query ?key=, header X-API-Key, or Authorization: Bearer <key>.'\n  location: header\n  header: Authorization\n  how_to_obtain: After purchase, the user gets their REST API key on https://1322.io/api-access\n- type: apiKey\n  name: WebSocket query token\n  evidence: 'WebSocket: same, or query ?token=<key>.'\n \
  \ location: query\n  how_to_obtain: After purchase, the user gets their per‑source WebSocket URL and WS key via Copy URL on https://1322.io/dashboard\ndocs: https://1322.io/blog/fomo-app-api-tracker-guide\n"
source_yaml_url: https://artifacts.apis.io/1322-io/authentication/1322-io-authentication.yml
summary_line: 3 schemes
tags:
- Social Monitoring
- News Monitoring
- Real-Time API
- WebSocket
- Webhook
- Trading Bots
- Media Monitoring
- MCP
---

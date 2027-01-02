---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pingstack-io-openapi-generated.yml
  format: yaml
  label: Pingstack REST API
  slug: pingstack-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingstack-io/openapi/_ae-authored/pingstack-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pingstack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pingstack declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pingstack
provider_slug: pingstack-io
scheme_count: 3
schemes:
- header: 'Authorization: Bearer <token>'
  issued_by: Owner or Admin in Settings -> Developer -> API Keys
  lifetime: 90 days maximum; rotation renews
  name: apiKey
  prefix: psa_
  scheme: bearer
  type: http
  works_with:
  - REST /api/v1
  - /mcp
- access_token_lifetime: 15 minutes
  access_token_prefix: pso_
  flow: authorizationCode (browser sign-in)
  name: mcpOAuth
  note: Sending an MCP client OAuth token to REST returns 401. OAuth tokens issued to the Zapier integration are the only OAuth tokens REST accepts.
  refresh: rotates on use; MCP connections last 90 days
  refresh_token_prefix: psr_
  type: oauth2
  works_with:
  - /mcp
- name: heartbeatPingUrl
  note: Heartbeat /ping/<location-token> URLs are secret capability URLs (checks:ping_urls is sensitive).
  type: capability-url
slug: pingstack-io-authentication
source_filename: pingstack-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.pingstack.io/api/authentication/\n- https://docs.pingstack.io/mcp/oauth/\n- https://docs.pingstack.io/mcp/api-key/\ndocs: https://docs.pingstack.io/api/authentication/\nsummary: REST requires a psa_ API key sent as a Bearer token; MCP accepts the same API key or OAuth browser sign-in tokens (pso_), which are MCP-only.\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  prefix: psa_\n  lifetime: 90 days maximum; rotation renews\n  works_with:\n  - REST /api/v1\n  - /mcp\n  issued_by: Owner or Admin in Settings -> Developer -> API Keys\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode (browser sign-in)\n  access_token_prefix: pso_\n  access_token_lifetime: 15 minutes\n  refresh_token_prefix: psr_\n  refresh: rotates on use; MCP connections last 90 days\n  works_with:\n  - /mcp\n  note: Sending an MCP client OAuth token to REST returns 401. OAuth tokens\
  \ issued to the Zapier integration are the only OAuth tokens REST accepts.\n- name: heartbeatPingUrl\n  type: capability-url\n  note: Heartbeat /ping/<location-token> URLs are secret capability URLs (checks:ping_urls is sensitive).\n"
source_yaml_url: https://artifacts.apis.io/pingstack-io/authentication/pingstack-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Monitoring
- Uptime Monitoring
- Cron Job Monitoring
- SSL Monitoring
- Status Pages
- Alerting
- Incident Management
- MCP
- DevOps
---

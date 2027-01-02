---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bugsniffer-io-openapi-generated.yml
  format: yaml
  label: Bugsniffer Sniff Score API
  slug: bugsniffer-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsniffer-io/openapi/_ae-authored/bugsniffer-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bugsniffer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bugsniffer declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Bugsniffer
provider_slug: bugsniffer-io
scheme_count: 3
schemes:
- applies_to: Sniff Score API (POST /api/v1/score); GET /api/v1/score/{id} needs no key
  key_prefix: bsk_
  name: bearer
  note: We show it once and keep only a hash.
  obtain: https://bugsniffer.io/score/api-key
  scheme: bearer
  type: http
- applies_to: Watchdog Remote MCP (https://bugsniffer.io/api/mcp)
  authorization_endpoint: https://bugsniffer.io/oauth/authorize
  dynamic_client_registration: true
  flows:
  - authorization_code
  name: watchdog-oauth
  pkce: S256
  scopes:
  - watchdog:read
  token_endpoint: https://bugsniffer.io/oauth/token
  type: oauth2
- applies_to: Watchdog Remote MCP for editors and CLIs
  name: watchdog-ai-key
  obtain: Generate AI key on the Watchdog member page
  scheme: bearer
  type: http
slug: bugsniffer-io-authentication
source_filename: bugsniffer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Bugsniffer authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://bugsniffer.io/docs/api; https://bugsniffer.io/mcp; https://bugsniffer.io/.well-known/oauth-authorization-server\ndocs: https://bugsniffer.io/docs/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: Sniff Score API (POST /api/v1/score); GET /api/v1/score/{id} needs no key\n  key_prefix: bsk_\n  obtain: https://bugsniffer.io/score/api-key\n  note: We show it once and keep only a hash.\n- name: watchdog-oauth\n  type: oauth2\n  applies_to: Watchdog Remote MCP (https://bugsniffer.io/api/mcp)\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://bugsniffer.io/oauth/authorize\n  token_endpoint: https://bugsniffer.io/oauth/token\n  scopes:\n  - watchdog:read\n- name: watchdog-ai-key\n  type: http\n  scheme: bearer\n  applies_to: Watchdog Remote MCP for editors and CLIs\n  obtain: Generate AI key on the\
  \ Watchdog member page\n"
source_yaml_url: https://artifacts.apis.io/bugsniffer-io/authentication/bugsniffer-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Website Monitoring
- Uptime Monitoring
- QA Testing
- Web Testing
- MCP
- Developer Tools
---

---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pingoru-io-providers-api-openapi.yml
  format: yaml
  label: Pingoru Providers API
  slug: pingoru-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-providers-api-openapi.yml
- filename: pingoru-io-providers-recent-incidents-api-openapi.yml
  format: yaml
  label: Pingoru Providers Recent Incidents API
  slug: pingoru-io-providers-recent-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-providers-recent-incidents-api-openapi.yml
- filename: pingoru-io-search-api-openapi.yml
  format: yaml
  label: Pingoru Search API
  slug: pingoru-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pingoru Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pingoru declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pingoru
provider_slug: pingoru-io
scheme_count: 2
schemes:
- applies_to:
  - https://pingoru.io/api/
  - https://pingoru.io/api/mcp-public/
  - https://pingoru.io/api/a2a/
  name: none
  type: none
- applies_to:
  - https://pingoru.io/api/mcp/
  header: Authorization
  in: header
  issuance: Account holder creates keys at https://pingoru.io/app/api-keys (Pro plan)
  key_prefix: pk_
  name: proBearerKey
  registration: No programmatic or OAuth registration
  revocation: Revoked or missing keys return HTTP 401
  scheme: bearer
  type: http
slug: pingoru-io-authentication
source_filename: pingoru-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pingoru.io/auth.md\n- https://pingoru.io/llms-full.txt\ndocs: https://pingoru.io/auth.md\nsummary: Public REST API, public MCP server and A2A agent need no credentials (read-only, rate-limited per IP). The Pro MCP server takes an API key as a Bearer token; there is no OAuth or programmatic registration.\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://pingoru.io/api/\n  - https://pingoru.io/api/mcp-public/\n  - https://pingoru.io/api/a2a/\n- name: proBearerKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: pk_\n  applies_to:\n  - https://pingoru.io/api/mcp/\n  issuance: Account holder creates keys at https://pingoru.io/app/api-keys (Pro plan)\n  revocation: Revoked or missing keys return HTTP 401\n  registration: No programmatic or OAuth registration\n"
source_yaml_url: https://artifacts.apis.io/pingoru-io/authentication/pingoru-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Status Pages
- Monitoring
- Incidents
- Uptime
- MCP
- Agents
- Software-as-a-Service
---

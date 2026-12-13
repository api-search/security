---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wattlas-io-openapi-generated.yml
  format: yaml
  label: Wattlas API
  slug: wattlas-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattlas-io/openapi/_ae-authored/wattlas-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Wattlas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wattlas declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Wattlas
provider_slug: wattlas-io
scheme_count: 3
schemes:
- applies_to:
  - REST
  - MCP
  description: 'Pro API key as Authorization: Bearer wlt_...'
  scheme: bearer
  type: http
- applies_to:
  - REST
  description: Pro API key (wlt_ + 48 hex)
  in: header
  name: X-API-Key
  type: apiKey
- applies_to:
  - MCP
  authorization_server: https://app.wattlas.io
  description: Optional OAuth 2.1 with PKCE S256 for MCP clients
  source: https://docs.wattlas.io/agents/connect-an-ai-client.md
  type: oauth2
slug: wattlas-io-authentication
source_filename: wattlas-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wattlas authentication\ngenerated: '2026-12-11'\nmethod: searched\nsource: https://docs.wattlas.io/agents/api-keys-and-rest-examples.md\ndocs: https://docs.wattlas.io/agents/api-keys-and-rest-examples.md\nschemes:\n- type: http\n  scheme: bearer\n  description: 'Pro API key as Authorization: Bearer wlt_...'\n  applies_to:\n  - REST\n  - MCP\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: Pro API key (wlt_ + 48 hex)\n  applies_to:\n  - REST\n- type: oauth2\n  description: Optional OAuth 2.1 with PKCE S256 for MCP clients\n  authorization_server: https://app.wattlas.io\n  source: https://docs.wattlas.io/agents/connect-an-ai-client.md\n  applies_to:\n  - MCP\n"
source_yaml_url: https://artifacts.apis.io/wattlas-io/authentication/wattlas-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Data Center
- Energy
- Infrastructure
- Market Intelligence
- Permits
- MCP
---

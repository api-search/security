---
anonymous_access: true
api_key_in: []
api_specs:
- filename: liquidmap-io-openapi-generated.yml
  format: yaml
  label: liquidmap Free Order Book Walls API
  slug: order-book-walls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquidmap-io/openapi/_ae-authored/liquidmap-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: liquidmap Authentication
name_suffix: Authentication
oauth_flows: []
overview: liquidmap declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: liquidmap
provider_slug: liquidmap-io
scheme_count: 2
schemes:
- applies_to: Free order book walls API (/api/muros-publicos)
  name: none
  note: No key, no sign-up, no cookies. GET only.
  type: none
- applies_to: MCP server https://liquidmap.io/mcp
  authorization_server: https://kzldsarpuqplekwnjtcg.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  evidence: https://liquidmap.io/.well-known/oauth-protected-resource (HTTP 200); GET /mcp returns 401 "Sign-in required"
  flows:
  - authorizationCode
  name: mcpOAuth
  note: You log in with your liquidmap account and press Allow; requires an active subscription or trial.
  type: oauth2
slug: liquidmap-io-authentication
source_filename: liquidmap-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://liquidmap.io/en/free-crypto-order-book-api\ndocs: https://liquidmap.io/en/free-crypto-order-book-api\nschemes:\n- name: none\n  type: none\n  applies_to: Free order book walls API (/api/muros-publicos)\n  note: No key, no sign-up, no cookies. GET only.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://liquidmap.io/mcp\n  flows:\n  - authorizationCode\n  authorization_server: https://kzldsarpuqplekwnjtcg.supabase.co/auth/v1\n  bearer_methods_supported:\n  - header\n  evidence: https://liquidmap.io/.well-known/oauth-protected-resource (HTTP 200);\n    GET /mcp returns 401 \"Sign-in required\"\n  note: You log in with your liquidmap account and press Allow; requires an active\n    subscription or trial.\ndocs_pages:\n- https://liquidmap.io/en/free-crypto-order-book-api\n- https://liquidmap.io/en/crypto-mcp-server\n- https://liquidmap.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/liquidmap-io/authentication/liquidmap-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Market Data
- Order Book
- Trading
- MCP
- Orderflow
- Bitcoin
---

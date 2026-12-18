---
anonymous_access: false
api_key_in: []
api_specs:
- filename: estoca-openapi-generated.yml
  format: yaml
  label: Estoca API
  slug: estoca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estoca/openapi/_ae-authored/estoca-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Estoca Authentication
name_suffix: Authentication
oauth_flows: []
overview: Estoca declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Estoca
provider_slug: estoca
scheme_count: 2
schemes:
- applies_to: Estoca REST API (api.estoca.com.br, api-stg.estoca.com.br)
  companion_headers:
  - description: Required on every request; send "v1" by default.
    name: X-Api-Version
  description: Fixed per-store API keys ("chaves de API que são fixas e não precisam de um processo de reautenticação"), generated at any time in the platform's integrations section. Requests without a key return 401 Unauthorized.
  in: header
  name: apiKey
  parameter: X-Api-Key
  rotation: A new key can be generated in the platform at any time (integrations section).
  type: apiKey
- applies_to: Estoca MCP server (https://mcp.estoca.com.br/mcp)
  description: Individual login with the same identity as id.estoca.com.br; OAuth authorization code with PKCE; the connector receives its own MCP token. Does not use the REST API key. Authorization is re-checked on every call against WMS permissions. Organisation-managed (centralised IdP) auth is not offered in this version.
  docs: https://developers.estoca.com.br/mcp-estoca/authentication.md
  flow: authorizationCode
  name: mcpOAuth
  pkce: true
  protected_resource_metadata: https://mcp.estoca.com.br/.well-known/oauth-protected-resource/mcp
  scopes_supported:
  - https://mcp.estoca.com.br/mcp/read
  type: oauth2
slug: estoca-authentication
source_filename: estoca-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://developers.estoca.com.br/api-docs/authentication.md\ndocs: https://developers.estoca.com.br/api-docs/authentication.md\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  applies_to: Estoca REST API (api.estoca.com.br, api-stg.estoca.com.br)\n  description: Fixed per-store API keys (\"chaves de API que são fixas e não precisam de um processo de reautenticação\"), generated at any time in the platform's integrations section. Requests without a key return 401 Unauthorized.\n  rotation: A new key can be generated in the platform at any time (integrations section).\n  companion_headers:\n  - name: X-Api-Version\n    description: Required on every request; send \"v1\" by default.\n- name: mcpOAuth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  applies_to: Estoca MCP server (https://mcp.estoca.com.br/mcp)\n  docs: https://developers.estoca.com.br/mcp-estoca/authentication.md\n \
  \ description: Individual login with the same identity as id.estoca.com.br; OAuth authorization code with PKCE; the connector receives its own MCP token. Does not use the REST API key. Authorization is re-checked on every call against WMS permissions. Organisation-managed (centralised IdP) auth is not offered in this version.\n  protected_resource_metadata: https://mcp.estoca.com.br/.well-known/oauth-protected-resource/mcp\n  scopes_supported:\n  - https://mcp.estoca.com.br/mcp/read\n"
source_yaml_url: https://artifacts.apis.io/estoca/authentication/estoca-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fulfillment
- Logistics
- E-Commerce
- Warehouse Management
- Shipping
- Brazil
---

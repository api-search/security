---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relate-openapi-generated.yml
  format: yaml
  label: Relate Public API
  slug: relate-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relate/openapi/_ae-authored/relate-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Relate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relate secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Relate
provider_slug: relate
scheme_count: 3
schemes:
- api: Relate Public API
  description: Every request must include your API key as a Bearer token in the Authorization header. Keys are issued by the Relate team (we@relate.so or in-app chat); there is no self-serve issuance documented.
  header: 'Authorization: Bearer {API key}'
  name: bearerApiKey
  scheme: bearer
  source: https://www.relate.so/docs/api/introduction
  type: http
- api: Relate MCP
  authorization_server: https://app.relate.so
  description: MCP clients such as Claude custom connectors are sent to the Relate OAuth authorization screen. The protected-resource document names authorization server https://app.relate.so and scope mcp.
  evidence: https://app.relate.so/.well-known/oauth-protected-resource
  name: mcpOAuth
  scopes:
  - mcp
  source: https://www.relate.so/docs/ai/relate-mcp
  type: oauth2
- api: Relate MCP
  description: 'A workspace MCP token issued under Workspace Settings > MCP, starting with rk_, shown only once, sent as Authorization: Bearer.'
  key_prefix: rk_
  name: mcpToken
  scheme: bearer
  source: https://www.relate.so/docs/ai/relate-mcp
  type: http
slug: relate-authentication
source_filename: relate-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Relate authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.relate.so/docs/api/introduction\ndocs: https://www.relate.so/docs/api/introduction\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  api: Relate Public API\n  description: 'Every request must include your API key as a Bearer token in the Authorization header. Keys are issued by the Relate team (we@relate.so or in-app chat); there is no self-serve issuance documented.'\n  header: 'Authorization: Bearer {API key}'\n  source: https://www.relate.so/docs/api/introduction\n- name: mcpOAuth\n  type: oauth2\n  api: Relate MCP\n  description: MCP clients such as Claude custom connectors are sent to the Relate OAuth authorization screen. The protected-resource document names authorization server https://app.relate.so and scope mcp.\n  authorization_server: https://app.relate.so\n  scopes:\n  - mcp\n  source: https://www.relate.so/docs/ai/relate-mcp\n\
  \  evidence: https://app.relate.so/.well-known/oauth-protected-resource\n- name: mcpToken\n  type: http\n  scheme: bearer\n  api: Relate MCP\n  description: 'A workspace MCP token issued under Workspace Settings > MCP, starting with rk_, shown only once, sent as Authorization: Bearer.'\n  key_prefix: rk_\n  source: https://www.relate.so/docs/ai/relate-mcp\n"
source_yaml_url: https://artifacts.apis.io/relate/authentication/relate-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- CRM
- Sales
- B2B
- Email Marketing
- MCP
- Contacts
---

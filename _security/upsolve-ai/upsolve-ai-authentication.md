---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: upsolve-ai-connection-api-openapi.yml
  format: yaml
  label: Upsolve AI Connection API
  slug: upsolve-ai-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-connection-api-openapi.yml
- filename: upsolve-ai-projects-api-openapi.yml
  format: yaml
  label: Upsolve AI Projects API
  slug: upsolve-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-projects-api-openapi.yml
- filename: upsolve-ai-ucf-api-openapi.yml
  format: yaml
  label: Upsolve AI Ucf API
  slug: upsolve-ai-ucf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-ucf-api-openapi.yml
- filename: upsolve-ai-workspaces-api-openapi.yml
  format: yaml
  label: Upsolve AI Workspaces API
  slug: upsolve-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsolve-ai/openapi/upsolve-ai-workspaces-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Upsolve AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upsolve AI secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Upsolve AI
provider_slug: upsolve-ai
scheme_count: 2
schemes:
- in: header
  name: APIKEY_3
  parameter: authorization
  sources:
  - openapi/upsolve-ai-openapi.yml
  type: apiKey
- description: apiKey MUST be supplied within the request body instead of query
  in: query
  name: APIKEY_1
  parameter: apiKey
  sources:
  - openapi/upsolve-ai-openapi.yml
  type: apiKey
slug: upsolve-ai-authentication
source_filename: upsolve-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.upsolve.ai/embedding.md\n- https://docs.upsolve.ai/verify-upsolve-tokens.md\n- https://docs.upsolve.ai/embedded-bi/dashboards/programmatic-management.md\n- https://registry.npmjs.org/@upsolve-labs/cli\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: APIKEY_3\n  type: apiKey\n  in: header\n  parameter: authorization\n  sources:\n  - openapi/upsolve-ai-openapi.yml\n- name: APIKEY_1\n  type: apiKey\n  in: query\n  parameter: apiKey\n  description: apiKey MUST be supplied within the request body instead of query\n  sources:\n  - openapi/upsolve-ai-openapi.yml\ndocs: https://docs.upsolve.ai/embedding\ncredentials:\n- kind: API key (server-to-server)\n  usage: 'Authorization: Bearer <UPSOLVE_API_KEY>'\n  prefix_examples:\n  - up_admin_\n  where: Settings → API keys\n  note: Admin API key required for dashboard sync/import endpoints.\n- kind: Embed token (per user JWT)\n  usage:\
  \ 'Authorization: Bearer <embed token>, or ?jwt= on the ai-hub.upsolve.ai iframe'\n  obtained_from: POST /v1/api/projects/embed-token\n  prefix_examples:\n  - up_embed_\n  expiry: chosen at creation, 5m to 7d (per embed-mcp docs)\n- kind: Upsolve-issued token to your API (API connector \"As the user\")\n  format: JWT, alg ES256, kid header\n  verification: <issuer>/jwks.json; OpenID configuration at <issuer>/.well-known/openid-configuration\n  claims:\n  - sub\n  - org\n  - act\nnote: The spec marks apiKey as also accepted in query/body (APIKEY_1/2); the docs show Bearer header usage. up_embed_\n  prefix is from the CLI README (UPSOLVE_TOKEN=up_embed_xxxxxxxx).\n"
source_yaml_url: https://artifacts.apis.io/upsolve-ai/authentication/upsolve-ai-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Analytics
- Artificial Intelligence
- AI Agents
- Embedded Analytics
- Data
- MCP
---

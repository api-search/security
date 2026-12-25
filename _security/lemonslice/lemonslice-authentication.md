---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lemonslice-cwm-2-api-openapi.yml
  format: yaml
  label: LemonSlice Cwm 2 API
  slug: lemonslice-cwm-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonslice/openapi/lemonslice-cwm-2-api-openapi.yml
- filename: lemonslice-liveai-api-openapi.yml
  format: yaml
  label: LemonSlice Liveai API
  slug: lemonslice-liveai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemonslice/openapi/lemonslice-liveai-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LemonSlice Authentication
name_suffix: Authentication
oauth_flows: []
overview: LemonSlice secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: LemonSlice
provider_slug: lemonslice
scheme_count: 1
schemes:
- description: Your LemonSlice API token.
  docs_text: API endpoints are authenticated using an **API key** sent in the `X-API-Key` header.
  in: header
  key_management: Generate and manage your API key on the LemonSlice developers page (https://lemonslice.com/developers).
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/lemonslice-openapi.yml
  - https://lemonslice.com/docs/reference/authentication.md
  type: apiKey
slug: lemonslice-authentication
source_filename: lemonslice-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://lemonslice.com/docs/reference/authentication.md\ndocs: https://lemonslice.com/docs/reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your LemonSlice API token.\n  docs_text: API endpoints are authenticated using an **API key** sent in the `X-API-Key` header.\n  key_management: Generate and manage your API key on the LemonSlice developers page (https://lemonslice.com/developers).\n  sources:\n  - openapi/lemonslice-openapi.yml\n  - https://lemonslice.com/docs/reference/authentication.md\nnotes: No OAuth, scopes, or test/live key distinction is documented. The docs MCP server (https://lemonslice.com/docs/mcp) needs no account or API key per https://lemonslice.com/docs/introduction/ai-coding-agents.md.\n"
source_yaml_url: https://artifacts.apis.io/lemonslice/authentication/lemonslice-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Avatars
- Video Generation
- Conversational AI
- Voice Agents
- Real-Time
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kino-ai-bins-api-openapi.yml
  format: yaml
  label: Kino AI Bins API
  slug: kino-ai-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-bins-api-openapi.yml
- filename: kino-ai-imports-api-openapi.yml
  format: yaml
  label: Kino AI Imports API
  slug: kino-ai-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-imports-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kino AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kino AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Kino AI
provider_slug: kino-ai
scheme_count: 1
schemes:
- description: Kino organization API key. "In Settings → API, name the key and choose the destination media bin. Kino lets you copy the secret once, immediately after creation. Save it in your integration’s secret store and send it as a bearer token in the Authorization header."
  header: 'Authorization: Bearer <KINO_API_KEY>'
  key_binding: Each key is scoped to one destination media bin and carries scopes imports:write / imports:read (see scopes/kino-ai-scopes.yml).
  name: OrganizationApiKey
  scheme: bearer
  sources:
  - openapi/kino-ai-openapi.yml
  - https://kino.ai/docs/api
  type: http
slug: kino-ai-authentication
source_filename: kino-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://kino.ai/docs/api\ndocs: https://kino.ai/docs/api\nsummary:\n  types:\n  - http\nschemes:\n- name: OrganizationApiKey\n  type: http\n  scheme: bearer\n  description: Kino organization API key. \"In Settings → API, name the key and choose the destination media bin. Kino lets you copy the secret once, immediately after creation. Save it in your integration’s secret store and send it as a bearer token in the Authorization header.\"\n  key_binding: Each key is scoped to one destination media bin and carries scopes imports:write / imports:read (see scopes/kino-ai-scopes.yml).\n  header: 'Authorization: Bearer <KINO_API_KEY>'\n  sources:\n  - openapi/kino-ai-openapi.yml\n  - https://kino.ai/docs/api\nother_surfaces:\n- surface: Remote MCP (https://mcp.kino.ai)\n  description: '\"The agent asks you to sign in to Kino and choose a workspace.\" Interactive sign-in; mechanism not further documented (endpoint answered 401 unauthenticated\
  \ in pre-flight at https://kino.ai/api/mcp).'\n  source: https://kino.ai/docs/mcp\n- surface: Local desktop MCP (http://127.0.0.1:45680/mcp)\n  description: Served by the signed-in Kino desktop app on the same machine; no separate credential documented.\n  source: https://kino.ai/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/kino-ai/authentication/kino-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Video Editing
- Artificial Intelligence
- Media Management
- Collaboration
- AI Agents
- MCP
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: callin-io-agents-api-openapi.yml
  format: yaml
  label: Callin.io Agents API
  slug: callin-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-agents-api-openapi.yml
- filename: callin-io-campaigns-api-openapi.yml
  format: yaml
  label: Callin.io Campaigns API
  slug: callin-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-campaigns-api-openapi.yml
- filename: callin-io-contacts-api-openapi.yml
  format: yaml
  label: Callin.io Contacts API
  slug: callin-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-contacts-api-openapi.yml
- filename: callin-io-conversations-api-openapi.yml
  format: yaml
  label: Callin.io Conversations API
  slug: callin-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-conversations-api-openapi.yml
- filename: callin-io-health-api-openapi.yml
  format: yaml
  label: Callin.io Health API
  slug: callin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-health-api-openapi.yml
- filename: callin-io-identity-api-openapi.yml
  format: yaml
  label: Callin.io Identity API
  slug: callin-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-identity-api-openapi.yml
- filename: callin-io-knowledge-base-api-openapi.yml
  format: yaml
  label: Callin.io Knowledge Base API
  slug: callin-io-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-knowledge-base-api-openapi.yml
- filename: callin-io-whatsapp-agents-api-openapi.yml
  format: yaml
  label: Callin.io WhatsApp Agents API
  slug: callin-io-whatsapp-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-whatsapp-agents-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Callin.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Callin.io secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Callin.io
provider_slug: callin-io
scheme_count: 3
schemes:
- description: Send your Callin API key in the `x-api-key` header.
  in: header
  name: ApiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/callin-io-openapi.yml
  - https://callin.io/auth.md
  surface: REST API (https://api.callin.io/api)
  type: apiKey
- bearerFormat: API Key
  description: 'Same API key as a Bearer token: `Authorization: Bearer <your-api-key>`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/callin-io-openapi.yml
  - https://callin.io/auth.md
  surface: REST API (https://api.callin.io/api)
  type: http
- authorization_servers:
  - https://claude-mcp.callin.io
  description: 'Authentication is required and uses OAuth 2: the user signs in to their Callin.io account in the browser and approves the connection. No API key is pasted into the assistant.'
  name: MCPOAuth2
  protected_resource_metadata: https://claude-mcp.callin.io/.well-known/oauth-protected-resource
  scopes_ref: scopes/callin-io-scopes.yml
  sources:
  - https://callin.io/auth.md
  - https://claude-mcp.callin.io/.well-known/oauth-protected-resource
  surface: MCP server (https://claude-mcp.callin.io/mcp)
  type: oauth2
slug: callin-io-authentication
source_filename: callin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://callin.io/auth.md\ndocs: https://callin.io/auth.md\ndocs_also:\n- https://support.callin.io/api-reference/introduction.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  surface: REST API (https://api.callin.io/api)\n  description: Send your Callin API key in the `x-api-key` header.\n  sources:\n  - openapi/callin-io-openapi.yml\n  - https://callin.io/auth.md\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  surface: REST API (https://api.callin.io/api)\n  description: 'Same API key as a Bearer token: `Authorization: Bearer <your-api-key>`.'\n  sources:\n  - openapi/callin-io-openapi.yml\n  - https://callin.io/auth.md\n- name: MCPOAuth2\n  type: oauth2\n  surface: MCP server (https://claude-mcp.callin.io/mcp)\n  description: \"Authentication is required and uses OAuth\
  \ 2: the user signs in to their Callin.io account in the browser and approves the connection. No API key is pasted into the assistant.\"\n  protected_resource_metadata: https://claude-mcp.callin.io/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://claude-mcp.callin.io\n  scopes_ref: scopes/callin-io-scopes.yml\n  sources:\n  - https://callin.io/auth.md\n  - https://claude-mcp.callin.io/.well-known/oauth-protected-resource\nkey_management:\n  provisioning: \"Keys cannot be created headlessly. A person signs in at https://app.callin.io, opens **Profile → API Key** and copies the key. Regenerating a key invalidates the previous one.\"\n  rotation: Regenerating immediately invalidates the previous key (single key, no overlap window documented).\n  verify_endpoint: getMe (GET /public/v1/me)\n  unauthenticated_endpoint: getHealth (GET /public/health)\n  env_var: CALLIN_API_KEY\n  non_interactive: false\n  note: Key creation is human-only; once issued the key is used\
  \ non-interactively.\n"
source_yaml_url: https://artifacts.apis.io/callin-io/authentication/callin-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- AI Voice Agents
- Voice AI
- Telephony
- Phone Calls
- White Label
- Conversational AI
- MCP
---

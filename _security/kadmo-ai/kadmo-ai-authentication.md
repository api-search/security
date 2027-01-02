---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kadmo-ai-account-api-openapi.yml
  format: yaml
  label: Kadmo Account API
  slug: kadmo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-account-api-openapi.yml
- filename: kadmo-ai-catalog-api-openapi.yml
  format: yaml
  label: Kadmo Catalog API
  slug: kadmo-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-catalog-api-openapi.yml
- filename: kadmo-ai-jobs-api-openapi.yml
  format: yaml
  label: Kadmo Jobs API
  slug: kadmo-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-jobs-api-openapi.yml
- filename: kadmo-ai-tasks-api-openapi.yml
  format: yaml
  label: Kadmo Tasks API
  slug: kadmo-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-tasks-api-openapi.yml
- filename: kadmo-ai-webhooks-api-openapi.yml
  format: yaml
  label: Kadmo Webhooks API
  slug: kadmo-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kadmo-ai/openapi/kadmo-ai-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Kadmo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kadmo secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kadmo
provider_slug: kadmo-ai
scheme_count: 3
schemes:
- created_in: Settings › Assistant
  description: An API token (`kadmo_api_…`), created in Settings › Assistant.
  header: 'Authorization: Bearer'
  name: apiToken
  notes: Only an API token opens the API; it acts as the member who made it, with their role. A revoked token fails on its very next call. Kadmo keeps only a fingerprint.
  scheme: bearer
  sources:
  - openapi/kadmo-ai-openapi.yml
  surface: https://app.kadmo.ai/api/v1
  token_prefix: kadmo_api_
  type: http
- authorization_server_metadata: https://app.kadmo.ai/.well-known/oauth-authorization-server
  docs: https://docs.kadmo.ai/mcp/overview
  dynamic_client_registration: true
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  name: mcpOAuth
  scopes:
  - mcp
  sources:
  - https://app.kadmo.ai/.well-known/oauth-authorization-server
  surface: https://app.kadmo.ai/mcp
  type: oauth2
- docs: https://docs.kadmo.ai/mcp/overview#create-a-personal-token
  name: mcpPersonalToken
  notes: For headless MCP clients; up to 50 live tokens per member; does not open the REST API.
  scheme: bearer
  surface: https://app.kadmo.ai/mcp
  token_prefix: kadmo_pat_
  type: http
slug: kadmo-ai-authentication
source_filename: kadmo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.kadmo.ai/api/overview.md\n- https://docs.kadmo.ai/api/tokens.md\n- https://docs.kadmo.ai/mcp/overview.md\n- openapi/kadmo-ai-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  description: An API token (`kadmo_api_…`), created in Settings › Assistant.\n  sources:\n  - openapi/kadmo-ai-openapi.yml\n  token_prefix: kadmo_api_\n  header: 'Authorization: Bearer'\n  created_in: Settings › Assistant\n  surface: https://app.kadmo.ai/api/v1\n  notes: Only an API token opens the API; it acts as the member who made it, with\n    their role. A revoked token fails on its very next call. Kadmo keeps only a fingerprint.\n- name: mcpOAuth\n  type: oauth2\n  surface: https://app.kadmo.ai/mcp\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  scopes:\n  - mcp\n  authorization_server_metadata: https://app.kadmo.ai/.well-known/oauth-authorization-server\n\
  \  dynamic_client_registration: true\n  docs: https://docs.kadmo.ai/mcp/overview\n  sources:\n  - https://app.kadmo.ai/.well-known/oauth-authorization-server\n- name: mcpPersonalToken\n  type: http\n  scheme: bearer\n  token_prefix: kadmo_pat_\n  surface: https://app.kadmo.ai/mcp\n  notes: For headless MCP clients; up to 50 live tokens per member; does not open\n    the REST API.\n  docs: https://docs.kadmo.ai/mcp/overview#create-a-personal-token\ndocs: https://docs.kadmo.ai/api/tokens\n"
source_yaml_url: https://artifacts.apis.io/kadmo-ai/authentication/kadmo-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- AI Agents
- AI Coding Agents
- Developer Tools
- MCP
- Automation
- Workflows
- Webhook
---

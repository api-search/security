---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dreamteam-find-records-api-openapi.yml
  format: yaml
  label: Dreamteam Find Records API
  slug: dreamteam-find-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-find-records-api-openapi.yml
- filename: dreamteam-pipelines-api-openapi.yml
  format: yaml
  label: Dreamteam Pipelines API
  slug: dreamteam-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-pipelines-api-openapi.yml
- filename: dreamteam-records-api-openapi.yml
  format: yaml
  label: Dreamteam Records API
  slug: dreamteam-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-records-api-openapi.yml
- filename: dreamteam-schema-api-openapi.yml
  format: yaml
  label: Dreamteam Schema API
  slug: dreamteam-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-schema-api-openapi.yml
- filename: dreamteam-tasks-api-openapi.yml
  format: yaml
  label: Dreamteam Tasks API
  slug: dreamteam-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-tasks-api-openapi.yml
- filename: dreamteam-users-api-openapi.yml
  format: yaml
  label: Dreamteam Users API
  slug: dreamteam-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamteam/openapi/dreamteam-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dreamteam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dreamteam secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Dreamteam
provider_slug: dreamteam
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: OAuth2 bearer token. Organization resolved from `orgId` claim.
  expiry: Your API token does not expire automatically. It remains valid until you regenerate it from your profile page.
  header: 'Authorization: Bearer <YOUR_TOKEN>'
  how_to_obtain: Per-user API token from the profile page (profile avatar > View Profile > API Token section; Reveal, Copy, Reset).
  name: bearerAuth
  rotation: Reset rotates the token; the previous one is invalidated immediately.
  scheme: bearer
  sources:
  - openapi/dreamteam-openapi.yml
  - https://docs.dreamteam.ai/dreamteam-api-docs.md
  surface: REST API (https://api.dreamteamcrm.ai/api/v1)
  tenancy: The base URL is the same for all customers. Your Bearer token identifies your organization.
  type: http
- authorization_servers:
  - https://api.dreamteamcrm.ai
  description: OAuth in the browser with the user's Dreamteam account (email, Google or Microsoft). No API keys. Sessions run on a 7-day rolling window.
  name: mcpOAuth
  protected_resource_metadata: https://mcp.dreamteamcrm.ai/.well-known/oauth-protected-resource/mcp
  scopes:
  - object.read
  - object.write
  sources:
  - https://support.dreamteam.ai/articles/1789091772-dreamteam-crm-mcp-documentation
  - https://www.dreamteam.ai/llms.txt
  - https://mcp.dreamteamcrm.ai/.well-known/oauth-protected-resource/mcp
  surface: Remote MCP server (https://mcp.dreamteamcrm.ai/mcp)
  type: oauth2
slug: dreamteam-authentication
source_filename: dreamteam-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.dreamteam.ai/dreamteam-api-docs.md\ndocs: https://docs.dreamteam.ai/api/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: OAuth2 bearer token. Organization resolved from `orgId` claim.\n  surface: REST API (https://api.dreamteamcrm.ai/api/v1)\n  how_to_obtain: Per-user API token from the profile page (profile avatar > View Profile > API Token section; Reveal, Copy, Reset).\n  header: 'Authorization: Bearer <YOUR_TOKEN>'\n  expiry: \"Your API token does not expire automatically. It remains valid until you regenerate it from your profile page.\"\n  rotation: Reset rotates the token; the previous one is invalidated immediately.\n  tenancy: \"The base URL is the same for all customers. Your Bearer token identifies your organization.\"\n  sources:\n  - openapi/dreamteam-openapi.yml\n  - https://docs.dreamteam.ai/dreamteam-api-docs.md\n\
  - name: mcpOAuth\n  type: oauth2\n  surface: Remote MCP server (https://mcp.dreamteamcrm.ai/mcp)\n  description: OAuth in the browser with the user's Dreamteam account (email, Google or Microsoft). No API keys. Sessions run on a 7-day rolling window.\n  authorization_servers:\n  - https://api.dreamteamcrm.ai\n  scopes:\n  - object.read\n  - object.write\n  protected_resource_metadata: https://mcp.dreamteamcrm.ai/.well-known/oauth-protected-resource/mcp\n  sources:\n  - https://support.dreamteam.ai/articles/1789091772-dreamteam-crm-mcp-documentation\n  - https://www.dreamteam.ai/llms.txt\n  - https://mcp.dreamteamcrm.ai/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/dreamteam/authentication/dreamteam-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- AI Agents
- B2B
- MCP
---

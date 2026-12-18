---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: heroui-agents-api-openapi.yml
  format: yaml
  label: HeroUI Agents API
  slug: heroui-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-agents-api-openapi.yml
- filename: heroui-components-api-openapi.yml
  format: yaml
  label: HeroUI Components API
  slug: heroui-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-components-api-openapi.yml
- filename: heroui-connection-api-openapi.yml
  format: yaml
  label: HeroUI Connection API
  slug: heroui-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-connection-api-openapi.yml
- filename: heroui-conversations-api-openapi.yml
  format: yaml
  label: HeroUI Conversations API
  slug: heroui-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-conversations-api-openapi.yml
- filename: heroui-docs-api-openapi.yml
  format: yaml
  label: HeroUI Docs API
  slug: heroui-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-docs-api-openapi.yml
- filename: heroui-integration-api-openapi.yml
  format: yaml
  label: HeroUI Integration API
  slug: heroui-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-integration-api-openapi.yml
- filename: heroui-knowledge-api-openapi.yml
  format: yaml
  label: HeroUI Knowledge API
  slug: heroui-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-knowledge-api-openapi.yml
- filename: heroui-mcp-connections-api-openapi.yml
  format: yaml
  label: HeroUI MCP connections API
  slug: heroui-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-mcp-connections-api-openapi.yml
- filename: heroui-page-api-openapi.yml
  format: yaml
  label: HeroUI Page API
  slug: heroui-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-page-api-openapi.yml
- filename: heroui-runs-api-openapi.yml
  format: yaml
  label: HeroUI Runs API
  slug: heroui-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-runs-api-openapi.yml
- filename: heroui-search-api-openapi.yml
  format: yaml
  label: HeroUI Search API
  slug: heroui-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-search-api-openapi.yml
- filename: heroui-skills-api-openapi.yml
  format: yaml
  label: HeroUI Skills API
  slug: heroui-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-skills-api-openapi.yml
- filename: heroui-themes-api-openapi.yml
  format: yaml
  label: HeroUI Themes API
  slug: heroui-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-themes-api-openapi.yml
- filename: heroui-users-api-openapi.yml
  format: yaml
  label: HeroUI Users API
  slug: heroui-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-users-api-openapi.yml
- filename: heroui-webhooks-api-openapi.yml
  format: yaml
  label: HeroUI Webhooks API
  slug: heroui-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-webhooks-api-openapi.yml
- filename: heroui-workspaces-api-openapi.yml
  format: yaml
  label: HeroUI Workspaces API
  slug: heroui-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-workspaces-api-openapi.yml
- filename: heroui-health-api-openapi.yml
  format: yaml
  label: HeroUI Health API
  slug: heroui-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-health-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: HeroUI Authentication
name_suffix: Authentication
oauth_flows: []
overview: HeroUI secures its APIs with apiKey and http across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HeroUI
provider_slug: heroui
scheme_count: 6
schemes:
- description: An Agents workspace key with auth_tokens:create. Server-side only.
  in: header
  name: IntegrationKey
  parameter: X-HeroUI-Agent-Key
  sources:
  - openapi/heroui-agents-openapi.yml
  type: apiKey
- description: Short-lived capability bound to one upload and its initiating credential.
  in: header
  name: KnowledgeUploadAuthorization
  parameter: X-Upload-Token
  sources:
  - openapi/heroui-agents-openapi.yml
  type: apiKey
- bearerFormat: JWT
  description: Resource-bound API token exchanged from an Agents MCP OAuth grant.
  name: AgentsOAuth
  scheme: bearer
  sources:
  - openapi/heroui-agents-openapi.yml
  type: http
- description: HeroUI Pro personal token from the customer dashboard.
  in: header
  name: personalToken
  parameter: x-heroui-personal-token
  sources:
  - openapi/heroui-pro-docs-agent-openapi.yml
  type: apiKey
- description: Existing HeroUI Pro browser session.
  in: cookie
  name: sessionCookie
  parameter: better-auth.session_token
  sources:
  - openapi/heroui-pro-docs-agent-openapi.yml
  type: apiKey
- description: HeroUI Pro session token for non-browser clients.
  in: header
  name: sessionToken
  parameter: x-heroui-session-token
  sources:
  - openapi/heroui-pro-docs-agent-openapi.yml
  type: apiKey
slug: heroui-authentication
source_filename: heroui-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://heroui.pro/docs/agents/api-reference/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: IntegrationKey\n  type: apiKey\n  in: header\n  parameter: X-HeroUI-Agent-Key\n  description: An Agents workspace key with auth_tokens:create. Server-side only.\n  sources:\n  - openapi/heroui-agents-openapi.yml\n- name: KnowledgeUploadAuthorization\n  type: apiKey\n  in: header\n  parameter: X-Upload-Token\n  description: Short-lived capability bound to one upload and its initiating credential.\n  sources:\n  - openapi/heroui-agents-openapi.yml\n- name: AgentsOAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Resource-bound API token exchanged from an Agents MCP OAuth grant.\n  sources:\n  - openapi/heroui-agents-openapi.yml\n- name: personalToken\n  type: apiKey\n  in: header\n  parameter: x-heroui-personal-token\n  description: HeroUI Pro personal\
  \ token from the customer dashboard.\n  sources:\n  - openapi/heroui-pro-docs-agent-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: better-auth.session_token\n  description: Existing HeroUI Pro browser session.\n  sources:\n  - openapi/heroui-pro-docs-agent-openapi.yml\n- name: sessionToken\n  type: apiKey\n  in: header\n  parameter: x-heroui-session-token\n  description: HeroUI Pro session token for non-browser clients.\n  sources:\n  - openapi/heroui-pro-docs-agent-openapi.yml\ndocs: https://heroui.pro/docs/agents/api-reference/authentication\nnotes:\n- 'All Agents management and monitoring operations use `Authorization: Bearer he_...` workspace API keys with explicit permissions (see scopes/heroui-scopes.yml).'\n- The browser-token endpoint keeps the X-HeroUI-Agent-Key header; Pro personal and CI/CD tokens do not authenticate Agents.\n- 'Agents MCP OAuth: Authorization Code with PKCE S256, resource-bound 15-minute access token, rotating refresh tokens\
  \ up to 30 days (offline_access); the MCP exchanges it for an API token lasting at most 60 seconds. The original MCP access token is not accepted by REST.'\n- Key revocation is immediate and cannot be undone; rotation is done by creating a replacement key first.\n- '401 responses include WWW-Authenticate: Bearer; 403 carries an insufficient_scope Bearer challenge.'\n- Public docs-agent and MCP data APIs (heroui.com/api/agent, mcp-api.heroui.com, native-mcp-api.heroui.com) require no authentication.\nsee_also:\n- https://heroui.pro/docs/agents/configure/api-keys\n- https://heroui.pro/docs/agents/mcp\n"
source_yaml_url: https://artifacts.apis.io/heroui/authentication/heroui-authentication.yml
summary_line: apiKey/http · 6 schemes
tags:
- Company
- UI Components
- React
- React Native
- Tailwind CSS
- Design Systems
- Open Source
- Generative UI
- AI Agents
---

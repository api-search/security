---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pensar-agentlogs-api-openapi.yml
  format: yaml
  label: Pensar Agent Logs API
  slug: pensar-agentlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-agentlogs-api-openapi.yml
- filename: pensar-applications-api-openapi.yml
  format: yaml
  label: Pensar Applications API
  slug: pensar-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-applications-api-openapi.yml
- filename: pensar-auth-api-openapi.yml
  format: yaml
  label: Pensar Auth API
  slug: pensar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-auth-api-openapi.yml
- filename: pensar-domains-api-openapi.yml
  format: yaml
  label: Pensar Domains API
  slug: pensar-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-domains-api-openapi.yml
- filename: pensar-endpoints-api-openapi.yml
  format: yaml
  label: Pensar Endpoints API
  slug: pensar-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-endpoints-api-openapi.yml
- filename: pensar-fixes-api-openapi.yml
  format: yaml
  label: Pensar Fixes API
  slug: pensar-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-fixes-api-openapi.yml
- filename: pensar-incidents-api-openapi.yml
  format: yaml
  label: Pensar Incidents API
  slug: pensar-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-incidents-api-openapi.yml
- filename: pensar-issues-api-openapi.yml
  format: yaml
  label: Pensar Issues API
  slug: pensar-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-issues-api-openapi.yml
- filename: pensar-knowledgebase-api-openapi.yml
  format: yaml
  label: Pensar Knowledge Base API
  slug: pensar-knowledgebase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-knowledgebase-api-openapi.yml
- filename: pensar-pentests-api-openapi.yml
  format: yaml
  label: Pensar Pentests API
  slug: pensar-pentests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-pentests-api-openapi.yml
- filename: pensar-remediations-api-openapi.yml
  format: yaml
  label: Pensar Remediations API
  slug: pensar-remediations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-remediations-api-openapi.yml
- filename: pensar-topology-api-openapi.yml
  format: yaml
  label: Pensar Topology API
  slug: pensar-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-topology-api-openapi.yml
- filename: pensar-webhookendpoints-api-openapi.yml
  format: yaml
  label: Pensar Webhook Endpoints API
  slug: pensar-webhookendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-webhookendpoints-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Pensar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pensar secures its APIs with apiKey and http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pensar
provider_slug: pensar
scheme_count: 4
schemes:
- description: 'A workspace API key, sent as `Authorization: Bearer`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pensar-console-api-openapi.yml
  type: http
- description: A workspace API key, sent as `x-api-key`.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/pensar-console-api-openapi.yml
  type: apiKey
- description: A signed-in user access token. Resolving or dismissing incidents and changing the knowledge base require it, with the workspace ID in X-Workspace-Id.
  name: UserBearerAuth
  scheme: bearer
  sources:
  - openapi/pensar-console-api-openapi.yml
  - https://docs.pensar.dev/console/api/overview/introduction
  type: http
- authorization_server: https://login.pensar.dev
  description: The MCP server signs in with OAuth 2.0 following the MCP Authorization specification.
  metadata:
  - https://api.pensar.dev/.well-known/oauth-protected-resource
  - https://api.pensar.dev/.well-known/oauth-authorization-server
  name: MCP OAuth
  sources:
  - https://docs.pensar.dev/console/integrations/mcp-server
  surface: https://api.pensar.dev/mcp
  type: oauth2
slug: pensar-authentication
source_filename: pensar-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.pensar.dev/console/api/overview/introduction\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'A workspace API key, sent as `Authorization: Bearer`.'\n  sources:\n  - openapi/pensar-console-api-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: A workspace API key, sent as `x-api-key`.\n  sources:\n  - openapi/pensar-console-api-openapi.yml\n- name: UserBearerAuth\n  type: http\n  scheme: bearer\n  description: A signed-in user access token. Resolving or dismissing incidents and changing the knowledge base require it, with the workspace\n    ID in X-Workspace-Id.\n  sources:\n  - openapi/pensar-console-api-openapi.yml\n  - https://docs.pensar.dev/console/api/overview/introduction\n- name: MCP OAuth\n  type: oauth2\n  surface: https://api.pensar.dev/mcp\n  description:\
  \ The MCP server signs in with OAuth 2.0 following the MCP Authorization specification.\n  authorization_server: https://login.pensar.dev\n  metadata:\n  - https://api.pensar.dev/.well-known/oauth-protected-resource\n  - https://api.pensar.dev/.well-known/oauth-authorization-server\n  sources:\n  - https://docs.pensar.dev/console/integrations/mcp-server\ndocs: https://docs.pensar.dev/console/api/overview/introduction\nderived_from: openapi/pensar-console-api-openapi.yml\napi_keys:\n  created_in: Console > Settings > API keys\n  scoped: true\n  shown_once: true\n  workspace_bound: The key belongs to one workspace, so requests never name a workspace.\n  key_shape: sk-id__...\nscopes:\n- fixes:read\n- fixes:write\n- incidents:read\n- inventory:add\n- inventory:read\n- inventory:write\n- issues:read\n- issues:readComments\n- issues:write\n- issues:writeComments\n- knowledge:read\n- knowledge:write\n- pentests:launch\n- pentests:read\n- reports:read\n- settings:read\n- settings:write\n"
source_yaml_url: https://artifacts.apis.io/pensar/authentication/pensar-authentication.yml
summary_line: apiKey/http · 4 schemes
tags:
- Company
- Security
- Penetration Testing
- Application Security
- Offensive Security
- AI Agents
- Vulnerability Management
- DevSecOps
---

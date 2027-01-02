---
anonymous_access: false
api_key_in: []
api_specs:
- filename: topo-accounts-api-openapi.yml
  format: yaml
  label: Topo Accounts API
  slug: topo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-accounts-api-openapi.yml
- filename: topo-activities-api-openapi.yml
  format: yaml
  label: Topo Activities API
  slug: topo-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-activities-api-openapi.yml
- filename: topo-calls-api-openapi.yml
  format: yaml
  label: Topo Calls API
  slug: topo-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-calls-api-openapi.yml
- filename: topo-contacts-api-openapi.yml
  format: yaml
  label: Topo Contacts API
  slug: topo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-contacts-api-openapi.yml
- filename: topo-events-api-openapi.yml
  format: yaml
  label: Topo Events API
  slug: topo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-events-api-openapi.yml
- filename: topo-me-api-openapi.yml
  format: yaml
  label: Topo Me API
  slug: topo-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-me-api-openapi.yml
- filename: topo-messages-api-openapi.yml
  format: yaml
  label: Topo Messages API
  slug: topo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-messages-api-openapi.yml
- filename: topo-playbooks-api-openapi.yml
  format: yaml
  label: Topo Playbooks API
  slug: topo-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-playbooks-api-openapi.yml
- filename: topo-search-api-openapi.yml
  format: yaml
  label: Topo Search API
  slug: topo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-search-api-openapi.yml
- filename: topo-sequence-templates-api-openapi.yml
  format: yaml
  label: Topo Sequence Templates API
  slug: topo-sequence-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequence-templates-api-openapi.yml
- filename: topo-sequences-api-openapi.yml
  format: yaml
  label: Topo Sequences API
  slug: topo-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequences-api-openapi.yml
- filename: topo-signals-api-openapi.yml
  format: yaml
  label: Topo Signals API
  slug: topo-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-signals-api-openapi.yml
- filename: topo-tasks-api-openapi.yml
  format: yaml
  label: Topo Tasks API
  slug: topo-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-tasks-api-openapi.yml
- filename: topo-threads-api-openapi.yml
  format: yaml
  label: Topo Threads API
  slug: topo-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-threads-api-openapi.yml
- filename: topo-users-api-openapi.yml
  format: yaml
  label: Topo Users API
  slug: topo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-users-api-openapi.yml
- filename: topo-webhooks-api-openapi.yml
  format: yaml
  label: Topo Webhooks API
  slug: topo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Topo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Topo secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Topo
provider_slug: topo
scheme_count: 2
schemes:
- bearerFormat: topo_live_<64hex>
  description: Bearer API key issued from Settings → Developers.
  format: Bearer topo_live_<64hex>
  header: Authorization
  in: header
  issuance: Settings, Developers, API Keys in the Topo dashboard; shown once at creation, never retrievable
  name: BearerApiKey
  scheme: bearer
  scoped: true
  scopes_doc: https://docs.topo.io/api-reference/authentication
  sources:
  - openapi/topo-openapi.yml
  type: http
- applies_to: https://mcp.topo.io/mcp
  authorization_endpoint: https://auth.topo.io/oauth/authorize
  authorization_server: https://auth.topo.io/
  evidence:
  - https://mcp.topo.io/.well-known/oauth-protected-resource
  - https://auth.topo.io/.well-known/oauth-authorization-server
  - https://docs.topo.io/mcp-connector
  flows: authorization_code with PKCE
  name: TopoMCPOAuth
  registration_endpoint: https://auth.topo.io/oauth/register
  scopes:
  - mcp:read
  - mcp:write
  sources:
  - https://docs.topo.io/mcp-connector
  token_endpoint: https://auth.topo.io/oauth/token
  type: oauth2
slug: topo-authentication
source_filename: topo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.topo.io/api-reference/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: topo_live_<64hex>\n  description: Bearer API key issued from Settings → Developers.\n  sources:\n  - openapi/topo-openapi.yml\n  in: header\n  header: Authorization\n  format: Bearer topo_live_<64hex>\n  issuance: Settings, Developers, API Keys in the Topo dashboard; shown once at creation, never retrievable\n  scoped: true\n  scopes_doc: https://docs.topo.io/api-reference/authentication\n- name: TopoMCPOAuth\n  type: oauth2\n  applies_to: https://mcp.topo.io/mcp\n  flows: authorization_code with PKCE\n  authorization_server: https://auth.topo.io/\n  authorization_endpoint: https://auth.topo.io/oauth/authorize\n  token_endpoint: https://auth.topo.io/oauth/token\n  registration_endpoint: https://auth.topo.io/oauth/register\n  scopes:\n  - mcp:read\n  - mcp:write\n\
  \  evidence:\n  - https://mcp.topo.io/.well-known/oauth-protected-resource\n  - https://auth.topo.io/.well-known/oauth-authorization-server\n  - https://docs.topo.io/mcp-connector\n  sources:\n  - https://docs.topo.io/mcp-connector\ndocs: https://docs.topo.io/api-reference/authentication\nnotes:\n- Repeated authentication failures trigger a temporary block on the key token hash (errors-rate-limits page).\n- Topo returns 404, not 403, for resources in another workspace.\n"
source_yaml_url: https://artifacts.apis.io/topo/authentication/topo-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Sales
- Sales Automation
- Outbound
- Prospecting
- Lead Generation
- Sales Engagement
- AI Agents
- MCP
- Webhook
---

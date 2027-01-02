---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skilder-ai-export-api-openapi.yml
  format: yaml
  label: Skilder Export API
  slug: skilder-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilder-ai/openapi/skilder-ai-export-api-openapi.yml
- filename: skilder-ai-meta-api-openapi.yml
  format: yaml
  label: Skilder Meta API
  slug: skilder-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilder-ai/openapi/skilder-ai-meta-api-openapi.yml
- filename: skilder-ai-roles-api-openapi.yml
  format: yaml
  label: Skilder Roles API
  slug: skilder-ai-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilder-ai/openapi/skilder-ai-roles-api-openapi.yml
- filename: skilder-ai-skills-api-openapi.yml
  format: yaml
  label: Skilder Skills API
  slug: skilder-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilder-ai/openapi/skilder-ai-skills-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skilder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skilder secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Skilder
provider_slug: skilder-ai
scheme_count: 1
schemes:
- description: Workspace API key (SKA_...). A key acts as you, in its workspace only, and never beyond its scopes. A request that needs more than that is refused with 403.
  expiry: set at creation
  format: 'Authorization: Bearer SKA_...'
  header: Authorization
  issuance: Personal settings > API Keys tab > Generate New Key; pick the workspace, a description, the scopes and an expiry. The key is shown once.
  key_prefix: SKA_
  key_scopes_documented_in_spec:
  - read:skills
  - write:skills
  - publish:skills
  - read:roles
  - write:roles
  - publish:roles
  name: apiKey
  scheme: bearer
  sources:
  - openapi/skilder-ai-openapi.yml
  - https://docs.skilder.ai/rest-api
  - https://docs.skilder.ai/your-account/profile-and-security
  type: http
slug: skilder-ai-authentication
source_filename: skilder-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://docs.skilder.ai/rest-api\ndocs: https://docs.skilder.ai/rest-api#authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer SKA_...'\n  key_prefix: SKA_\n  description: Workspace API key (SKA_...). A key acts as you, in its workspace only, and never beyond its scopes. A request that needs more than that is refused with 403.\n  issuance: Personal settings > API Keys tab > Generate New Key; pick the workspace, a description, the scopes and an expiry. The key is shown once.\n  key_scopes_documented_in_spec:\n  - read:skills\n  - write:skills\n  - publish:skills\n  - read:roles\n  - write:roles\n  - publish:roles\n  expiry: set at creation\n  sources:\n  - openapi/skilder-ai-openapi.yml\n  - https://docs.skilder.ai/rest-api\n  - https://docs.skilder.ai/your-account/profile-and-security\nrefused_credentials: The API accepts\
  \ API keys only. Sign-in sessions and the OAuth tokens agents use over MCP are refused with 401.\nnote: The MCP surface (agents) uses OAuth per the docs, but the REST API is API-key only. Single sign-on (Entra ID, Google Workspace, Okta, OIDC) is a workspace sign-in feature, not an API auth scheme.\n"
source_yaml_url: https://artifacts.apis.io/skilder-ai/authentication/skilder-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Agent Skills
- Governance
- Workflow Automation
---

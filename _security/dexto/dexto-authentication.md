---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dexto-agents-api-openapi.yml
  format: yaml
  label: Dexto Agents API
  slug: dexto-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-agents-api-openapi.yml
- filename: dexto-artifacts-api-openapi.yml
  format: yaml
  label: Dexto Artifacts API
  slug: dexto-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-artifacts-api-openapi.yml
- filename: dexto-automations-api-openapi.yml
  format: yaml
  label: Dexto Automations API
  slug: dexto-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-automations-api-openapi.yml
- filename: dexto-billing-api-openapi.yml
  format: yaml
  label: Dexto Billing API
  slug: dexto-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-billing-api-openapi.yml
- filename: dexto-data-deletions-api-openapi.yml
  format: yaml
  label: Dexto Data deletions API
  slug: dexto-data-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-data-deletions-api-openapi.yml
- filename: dexto-data-resources-api-openapi.yml
  format: yaml
  label: Dexto Data resources API
  slug: dexto-data-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-data-resources-api-openapi.yml
- filename: dexto-environments-api-openapi.yml
  format: yaml
  label: Dexto Environments API
  slug: dexto-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-environments-api-openapi.yml
- filename: dexto-files-api-openapi.yml
  format: yaml
  label: Dexto Files API
  slug: dexto-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-files-api-openapi.yml
- filename: dexto-functions-api-openapi.yml
  format: yaml
  label: Dexto Functions API
  slug: dexto-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-functions-api-openapi.yml
- filename: dexto-media-api-openapi.yml
  format: yaml
  label: Dexto Media API
  slug: dexto-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-media-api-openapi.yml
- filename: dexto-models-api-openapi.yml
  format: yaml
  label: Dexto Models API
  slug: dexto-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-models-api-openapi.yml
- filename: dexto-operator-credits-api-openapi.yml
  format: yaml
  label: Dexto Operator credits API
  slug: dexto-operator-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-operator-credits-api-openapi.yml
- filename: dexto-projects-api-openapi.yml
  format: yaml
  label: Dexto Projects API
  slug: dexto-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-projects-api-openapi.yml
- filename: dexto-sandboxes-api-openapi.yml
  format: yaml
  label: Dexto Sandboxes API
  slug: dexto-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-sandboxes-api-openapi.yml
- filename: dexto-search-api-openapi.yml
  format: yaml
  label: Dexto Search API
  slug: dexto-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-search-api-openapi.yml
- filename: dexto-secrets-api-openapi.yml
  format: yaml
  label: Dexto Secrets API
  slug: dexto-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-secrets-api-openapi.yml
- filename: dexto-sites-api-openapi.yml
  format: yaml
  label: Dexto Sites API
  slug: dexto-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-sites-api-openapi.yml
- filename: dexto-skills-api-openapi.yml
  format: yaml
  label: Dexto Skills API
  slug: dexto-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-skills-api-openapi.yml
- filename: dexto-synced-chats-api-openapi.yml
  format: yaml
  label: Dexto Synced chats API
  slug: dexto-synced-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-synced-chats-api-openapi.yml
- filename: dexto-traces-api-openapi.yml
  format: yaml
  label: Dexto Traces API
  slug: dexto-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexto/openapi/dexto-traces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dexto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dexto secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dexto
provider_slug: dexto
scheme_count: 1
schemes:
- bearerFormat: Dexto API key or OAuth access token
  description: 'A developer API key acts in its Cloud project. Beta, may change: a person''s OAuth access token (the one the Dexto MCP uses, with the cloud:read or cloud:write scope) acts as that person, naming the Cloud project with the Dexto-Cloud-Project header (also beta), except on /v1/projects, /v1/models, /v1/billing/summary and Function calls, whose path names the Function. /v1/synced_chats takes only a pe'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/dexto-openapi.yml
  type: http
slug: dexto-authentication
source_filename: dexto-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://www.dexto.ai/docs/platform/api/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Dexto API key or OAuth access token\n  description: 'A developer API key acts in its Cloud project. Beta, may change: a person''s OAuth access token (the one the Dexto MCP uses, with the cloud:read or cloud:write scope) acts as that person,\n    naming the Cloud project with the Dexto-Cloud-Project header (also beta), except on /v1/projects, /v1/models, /v1/billing/summary and Function calls, whose path names the Function. /v1/synced_chats\n    takes only a pe'\n  sources:\n  - openapi/dexto-openapi.yml\ndocs: https://www.dexto.ai/docs/platform/api/#authentication\nderived_from: openapi/dexto-openapi.yml\nnotes:\n- 'A developer API key, created on your Cloud project''s page, acts in that Cloud project: everything it creates belongs to the project, and it sees only that project''s\
  \ resources.'\n- 'Beta: a person can call /v1 with the OAuth access token the Dexto MCP gives them (cloud:read or cloud:write), naming a project in the Dexto-Cloud-Project header.'\n- A key that names a project other than its own is refused with 403.\n- 'Example: curl https://api.dexto.ai/v1/models -H \"Authorization: Bearer $DEXTO_API_KEY\"'\noauth:\n  authorization_server: https://app.dexto.ai\n  protected_resource_metadata: https://app.dexto.ai/.well-known/oauth-protected-resource/mcp\n  scopes: scopes/dexto-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/dexto/authentication/dexto-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Platform
- Automation
- CLI
- MCP
- Agent Skills
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: getcoherence-io-activity-api-openapi.yml
  format: yaml
  label: Coherence Activity API
  slug: getcoherence-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-activity-api-openapi.yml
- filename: getcoherence-io-agents-api-openapi.yml
  format: yaml
  label: Coherence Agents API
  slug: getcoherence-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-agents-api-openapi.yml
- filename: getcoherence-io-identity-api-openapi.yml
  format: yaml
  label: Coherence Identity API
  slug: getcoherence-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-identity-api-openapi.yml
- filename: getcoherence-io-meta-api-openapi.yml
  format: yaml
  label: Coherence Meta API
  slug: getcoherence-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-meta-api-openapi.yml
- filename: getcoherence-io-modules-api-openapi.yml
  format: yaml
  label: Coherence Modules API
  slug: getcoherence-io-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-modules-api-openapi.yml
- filename: getcoherence-io-records-api-openapi.yml
  format: yaml
  label: Coherence Records API
  slug: getcoherence-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-records-api-openapi.yml
- filename: getcoherence-io-references-api-openapi.yml
  format: yaml
  label: Coherence References API
  slug: getcoherence-io-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-references-api-openapi.yml
- filename: getcoherence-io-search-api-openapi.yml
  format: yaml
  label: Coherence Search API
  slug: getcoherence-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Coherence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coherence secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Coherence
provider_slug: getcoherence-io
scheme_count: 1
schemes:
- bearerFormat: sk_live_…
  description: 'Workspace API key created at Settings → API Keys. Send as `Authorization: Bearer sk_live_...`. Keys may be scoped (workspace:read, records:read, records:write, agents:write); a key with no scopes inherits the creating user''s role permissions. App traffic may alternatively present a session JWT.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/getcoherence-io-openapi.yml
  type: http
slug: getcoherence-io-authentication
source_filename: getcoherence-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/getcoherence-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: sk_live_…\n  description: 'Workspace API key created at Settings → API Keys. Send as `Authorization: Bearer\n    sk_live_...`. Keys may be scoped (workspace:read, records:read, records:write, agents:write);\n    a key with no scopes inherits the creating user''s role permissions. App traffic may alternatively\n    present a session JWT.'\n  sources:\n  - openapi/getcoherence-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/getcoherence-io/authentication/getcoherence-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- CRM
- XRM
- Customer Operations
- AI Agents
- Email
- Calendar
- Workflow Automation
- MCP
- No-Code
---

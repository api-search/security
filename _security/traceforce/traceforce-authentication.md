---
anonymous_access: false
api_key_in: []
api_specs:
- filename: traceforce-agent-accounts-api-openapi.yml
  format: yaml
  label: Traceforce Agent Accounts API
  slug: traceforce-agent-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-accounts-api-openapi.yml
- filename: traceforce-agent-incidents-api-openapi.yml
  format: yaml
  label: Traceforce Agent Incidents API
  slug: traceforce-agent-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-incidents-api-openapi.yml
- filename: traceforce-agent-instances-api-openapi.yml
  format: yaml
  label: Traceforce Agent Instances API
  slug: traceforce-agent-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-instances-api-openapi.yml
- filename: traceforce-agent-issues-api-openapi.yml
  format: yaml
  label: Traceforce Agent Issues API
  slug: traceforce-agent-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agent-issues-api-openapi.yml
- filename: traceforce-agents-api-openapi.yml
  format: yaml
  label: Traceforce Agents API
  slug: traceforce-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-agents-api-openapi.yml
- filename: traceforce-auth-api-openapi.yml
  format: yaml
  label: Traceforce Auth API
  slug: traceforce-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-auth-api-openapi.yml
- filename: traceforce-devices-api-openapi.yml
  format: yaml
  label: Traceforce Devices API
  slug: traceforce-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-devices-api-openapi.yml
- filename: traceforce-directory-users-api-openapi.yml
  format: yaml
  label: Traceforce Directory Users API
  slug: traceforce-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-directory-users-api-openapi.yml
- filename: traceforce-llm-model-instances-api-openapi.yml
  format: yaml
  label: Traceforce LLM Model Instances API
  slug: traceforce-llm-model-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-model-instances-api-openapi.yml
- filename: traceforce-llm-models-api-openapi.yml
  format: yaml
  label: Traceforce LLM Models API
  slug: traceforce-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-llm-models-api-openapi.yml
- filename: traceforce-mcp-incidents-api-openapi.yml
  format: yaml
  label: Traceforce MCP Incidents API
  slug: traceforce-mcp-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-incidents-api-openapi.yml
- filename: traceforce-mcp-instances-api-openapi.yml
  format: yaml
  label: Traceforce MCP Instances API
  slug: traceforce-mcp-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-instances-api-openapi.yml
- filename: traceforce-mcp-issues-api-openapi.yml
  format: yaml
  label: Traceforce MCP Issues API
  slug: traceforce-mcp-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcp-issues-api-openapi.yml
- filename: traceforce-mcps-api-openapi.yml
  format: yaml
  label: Traceforce MCPs API
  slug: traceforce-mcps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-mcps-api-openapi.yml
- filename: traceforce-prompt-injection-findings-api-openapi.yml
  format: yaml
  label: Traceforce Prompt Injection Findings API
  slug: traceforce-prompt-injection-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-prompt-injection-findings-api-openapi.yml
- filename: traceforce-risky-action-findings-api-openapi.yml
  format: yaml
  label: Traceforce Risky Action Findings API
  slug: traceforce-risky-action-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-risky-action-findings-api-openapi.yml
- filename: traceforce-sensitive-data-findings-api-openapi.yml
  format: yaml
  label: Traceforce Sensitive Data Findings API
  slug: traceforce-sensitive-data-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-sensitive-data-findings-api-openapi.yml
- filename: traceforce-user-groups-api-openapi.yml
  format: yaml
  label: Traceforce User Groups API
  slug: traceforce-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceforce/openapi/traceforce-user-groups-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Traceforce Authentication
name_suffix: Authentication
oauth_flows: []
overview: Traceforce secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Traceforce
provider_slug: traceforce
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: JWT obtained from `POST /api/v1/auth/token`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/traceforce-api-openapi.yml
  - https://traceforce.readme.io/reference/getting-started-1
  type: http
slug: traceforce-authentication
source_filename: traceforce-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://traceforce.readme.io/reference/getting-started-1\ndocs: https://traceforce.readme.io/reference/getting-started-1\nsummary:\n  types:\n  - http\n  flow: client-credentials exchange for a short-lived JWT bearer token\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT obtained from `POST /api/v1/auth/token`.\n  sources:\n  - openapi/traceforce-api-openapi.yml\n  - https://traceforce.readme.io/reference/getting-started-1\ntoken_exchange:\n  endpoint: POST /api/v1/auth/token\n  request: JSON body with client_id (UUID) and client_secret\n  response: access_token and expires_at\n  credential_provisioning: In the Traceforce dashboard, go to Settings → API Clients and create a client. The secret is only shown once.\n  caching: Cache the token and re-use it until `expires_at`.\n  note: The OpenAPI describes this as the \"OAuth 2.0 Client Credentials\" flow, but the documented\
  \ exchange is a JSON body POST to /api/v1/auth/token rather than a form-encoded RFC 6749 token request, and no oauth2 securityScheme is declared. No scopes are documented.\nnon_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/traceforce/authentication/traceforce-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cybersecurity
- AI Security
- AI Agents
- MCP
- Endpoint Security
- Device Management
- Observability
---

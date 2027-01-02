---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: shinzo-ai-agents-api-openapi.yml
  format: yaml
  label: Shinzo Agents API
  slug: shinzo-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-agents-api-openapi.yml
- filename: shinzo-ai-authentication-api-openapi.yml
  format: yaml
  label: Shinzo Authentication API
  slug: shinzo-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-authentication-api-openapi.yml
- filename: shinzo-ai-general-api-openapi.yml
  format: yaml
  label: Shinzo General API
  slug: shinzo-ai-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-general-api-openapi.yml
- filename: shinzo-ai-provider-keys-api-openapi.yml
  format: yaml
  label: Shinzo Provider Keys API
  slug: shinzo-ai-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-provider-keys-api-openapi.yml
- filename: shinzo-ai-spotlight-api-openapi.yml
  format: yaml
  label: Shinzo Spotlight API
  slug: shinzo-ai-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-spotlight-api-openapi.yml
- filename: shinzo-ai-telemetry-api-openapi.yml
  format: yaml
  label: Shinzo Telemetry API
  slug: shinzo-ai-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-telemetry-api-openapi.yml
- filename: shinzo-ai-tokens-api-openapi.yml
  format: yaml
  label: Shinzo Tokens API
  slug: shinzo-ai-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-tokens-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Shinzo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shinzo secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Shinzo
provider_slug: shinzo-ai
scheme_count: 2
schemes:
- description: JWT token from login or Platform API key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/shinzo-ai-openapi.yml
  type: http
- description: Platform API key
  in: header
  name: apiKeyHeader
  parameter: x-shinzo-api-key
  sources:
  - openapi/shinzo-ai-openapi.yml
  type: apiKey
slug: shinzo-ai-authentication
source_filename: shinzo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/shinzo-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: JWT token from login or Platform API key\n  sources:\n  - openapi/shinzo-ai-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-shinzo-api-key\n  description: Platform API key\n  sources:\n  - openapi/shinzo-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/shinzo-ai/authentication/shinzo-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- MCP
- Observability
- AI Agents
- Telemetry
- OpenTelemetry
- Analytics
---

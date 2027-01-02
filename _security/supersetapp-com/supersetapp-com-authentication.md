---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supersetapp-com-agent-auth-api-openapi.yml
  format: yaml
  label: Superset Agent Auth API
  slug: supersetapp-com-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-agent-auth-api-openapi.yml
- filename: supersetapp-com-catalog-api-openapi.yml
  format: yaml
  label: Superset Catalog API
  slug: supersetapp-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-catalog-api-openapi.yml
- filename: supersetapp-com-mcp-api-openapi.yml
  format: yaml
  label: Superset MCP API
  slug: supersetapp-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-mcp-api-openapi.yml
- filename: supersetapp-com-signup-api-openapi.yml
  format: yaml
  label: Superset Signup API
  slug: supersetapp-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-signup-api-openapi.yml
- filename: supersetapp-com-workouts-api-openapi.yml
  format: yaml
  label: Superset Workouts API
  slug: supersetapp-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersetapp-com/openapi/supersetapp-com-workouts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Superset Authentication
name_suffix: Authentication
oauth_flows: []
overview: Superset secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Superset
provider_slug: supersetapp-com
scheme_count: 1
schemes:
- bearerFormat: opaque
  description: An access token issued by the agent-auth profile. Obtain one by following https://www.supersetapp.com/auth.md; the endpoints are published in https://www.supersetapp.com/.well-known/oauth-authorization-server.
  name: agentBearer
  scheme: bearer
  sources:
  - openapi/supersetapp-com-openapi.yml
  type: http
slug: supersetapp-com-authentication
source_filename: supersetapp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/supersetapp-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: agentBearer\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: An access token issued by the agent-auth profile. Obtain one by following https://www.supersetapp.com/auth.md;\n    the endpoints are published in https://www.supersetapp.com/.well-known/oauth-authorization-server.\n  sources:\n  - openapi/supersetapp-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/supersetapp-com/authentication/supersetapp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Fitness
- AI
- Coaching
- Wearables
- SaaS
- Company
---

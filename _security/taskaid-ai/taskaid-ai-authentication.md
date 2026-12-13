---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taskaid-ai-account-api-openapi.yml
  format: yaml
  label: Taskaid Account API
  slug: taskaid-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-account-api-openapi.yml
- filename: taskaid-ai-lists-api-openapi.yml
  format: yaml
  label: Taskaid Lists API
  slug: taskaid-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-lists-api-openapi.yml
- filename: taskaid-ai-plans-api-openapi.yml
  format: yaml
  label: Taskaid Plans API
  slug: taskaid-ai-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-plans-api-openapi.yml
- filename: taskaid-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskaid Tasks API
  slug: taskaid-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskaid-ai/openapi/taskaid-ai-tasks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Taskaid Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Taskaid secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Taskaid
provider_slug: taskaid-ai
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: /oauth/token
  name: oauth2
  sources:
  - openapi/dev-taskaid-ai-openapi.json
  - openapi/taskaid-ai-openapi.json
  type: oauth2
- description: An API key from Settings.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/dev-taskaid-ai-openapi.json
  - openapi/taskaid-ai-openapi.json
  type: http
slug: taskaid-ai-authentication
source_filename: taskaid-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/dev-taskaid-ai-openapi.json, openapi/taskaid-ai-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n    scopes: 2\n  sources:\n  - openapi/dev-taskaid-ai-openapi.json\n  - openapi/taskaid-ai-openapi.json\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key from Settings.\n  sources:\n  - openapi/dev-taskaid-ai-openapi.json\n  - openapi/taskaid-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/taskaid-ai/authentication/taskaid-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Task Management
- Automation
- Productivity
---

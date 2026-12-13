---
anonymous_access: false
api_key_in: []
api_specs:
- filename: workingmachines-dev-actions-api-openapi.yml
  format: yaml
  label: Working Machines Actions API
  slug: workingmachines-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-actions-api-openapi.yml
- filename: workingmachines-dev-catalog-api-openapi.yml
  format: yaml
  label: Working Machines Catalog API
  slug: workingmachines-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-catalog-api-openapi.yml
- filename: workingmachines-dev-health-api-openapi.yml
  format: yaml
  label: Working Machines Health API
  slug: workingmachines-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-health-api-openapi.yml
- filename: workingmachines-dev-mcp-api-openapi.yml
  format: yaml
  label: Working Machines MCP API
  slug: workingmachines-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-mcp-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Working Machines Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Working Machines secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Working Machines
provider_slug: workingmachines-dev
scheme_count: 2
schemes:
- bearerFormat: Working Machines runtime token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/workingmachines-dev-openapi.json
  type: http
- description: OAuth 2.1 authorization for user-controlled MCP clients.
  flows:
  - authorizationUrl: https://app.workingmachines.dev/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://app.workingmachines.dev/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/workingmachines-dev-openapi.json
  type: oauth2
slug: workingmachines-dev-authentication
source_filename: workingmachines-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/workingmachines-dev-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Working Machines runtime token\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.workingmachines.dev/auth/oauth2/authorize\n    tokenUrl: https://app.workingmachines.dev/auth/oauth2/token\n    scopes: 4\n  description: OAuth 2.1 authorization for user-controlled MCP clients.\n  sources:\n  - openapi/workingmachines-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/workingmachines-dev/authentication/workingmachines-dev-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- Integration
- Platform
- Agents
- Automation
- Company
---

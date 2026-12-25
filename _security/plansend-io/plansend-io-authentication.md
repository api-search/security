---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plansend-io-channels-api-openapi.yml
  format: yaml
  label: PlanSend Channels API
  slug: plansend-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-channels-api-openapi.yml
- filename: plansend-io-jobs-api-openapi.yml
  format: yaml
  label: PlanSend Jobs API
  slug: plansend-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-jobs-api-openapi.yml
- filename: plansend-io-media-api-openapi.yml
  format: yaml
  label: PlanSend Media API
  slug: plansend-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-media-api-openapi.yml
- filename: plansend-io-metrics-api-openapi.yml
  format: yaml
  label: PlanSend Metrics API
  slug: plansend-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-metrics-api-openapi.yml
- filename: plansend-io-plansend-rest-api-api-openapi.yml
  format: yaml
  label: PlanSend PlanSend REST API
  slug: plansend-io-plansend-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-plansend-rest-api-api-openapi.yml
- filename: plansend-io-posts-api-openapi.yml
  format: yaml
  label: PlanSend Posts API
  slug: plansend-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-posts-api-openapi.yml
- filename: plansend-io-workspaces-api-openapi.yml
  format: yaml
  label: PlanSend Workspaces API
  slug: plansend-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plansend-io/openapi/plansend-io-workspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PlanSend Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: PlanSend secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: PlanSend
provider_slug: plansend-io
scheme_count: 2
schemes:
- bearerFormat: ps_live_...
  description: 'Scoped workspace API key created in PlanSend Developers -> API keys. Supported scopes: read, agent (draft + request human approval + schedule approved posts; protocol-blocked from self-approving or publishing immediately), write, admin.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/plansend-io-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE and Dynamic Client Registration for MCP clients.
  flows:
  - authorizationUrl: https://plansend.io/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://plansend.io/oauth/token
  name: oauth2
  sources:
  - openapi/plansend-io-openapi.yml
  type: oauth2
slug: plansend-io-authentication
source_filename: plansend-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://plansend.io/developers\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ps_live_...\n  description: 'Scoped workspace API key created in PlanSend Developers -> API keys.\n    Supported scopes: read, agent (draft + request human approval + schedule approved\n    posts; protocol-blocked from self-approving or publishing immediately), write,\n    admin.'\n  sources:\n  - openapi/plansend-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://plansend.io/oauth/authorize\n    tokenUrl: https://plansend.io/oauth/token\n    scopes: 4\n  description: OAuth 2.1 with PKCE and Dynamic Client Registration for MCP clients.\n  sources:\n  - openapi/plansend-io-openapi.yml\ndocs: https://plansend.io/developers\nnotes:\n- Keys belong to one workspace; created and\
  \ revoked under Developers -> API keys;\n  raw key shown once, only a hash stored.\n- 'Send as Authorization: Bearer ps_…; scopes read, agent, write, admin are checked\n  server-side per request; a key never inherits a signed-in session.'\n- admin keys act as the owner who created them.\n- OAuth 2.1 with PKCE and Dynamic Client Registration on https://plansend.io/mcp (no\n  API key needed); discovery at /.well-known/oauth-protected-resource per llms.txt.\n- Every call, successful or not, is written to the workspace audit log with the key\n  id.\n"
source_yaml_url: https://artifacts.apis.io/plansend-io/authentication/plansend-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Social Media
- Scheduling
- Content Approval
- Marketing Agencies
- MCP
- AI Agents
- Publishing
---

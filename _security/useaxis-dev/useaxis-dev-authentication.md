---
anonymous_access: false
api_key_in: []
api_specs:
- filename: useaxis-dev-account-api-openapi.yml
  format: yaml
  label: Axis Account API
  slug: useaxis-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-account-api-openapi.yml
- filename: useaxis-dev-jobs-api-openapi.yml
  format: yaml
  label: Axis Jobs API
  slug: useaxis-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-jobs-api-openapi.yml
- filename: useaxis-dev-locks-api-openapi.yml
  format: yaml
  label: Axis Locks API
  slug: useaxis-dev-locks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-locks-api-openapi.yml
- filename: useaxis-dev-mcp-api-openapi.yml
  format: yaml
  label: Axis MCP API
  slug: useaxis-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-mcp-api-openapi.yml
- filename: useaxis-dev-search-api-openapi.yml
  format: yaml
  label: Axis Search API
  slug: useaxis-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-search-api-openapi.yml
- filename: useaxis-dev-team-api-openapi.yml
  format: yaml
  label: Axis Team API
  slug: useaxis-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useaxis-dev/openapi/useaxis-dev-team-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Axis Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Axis secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Axis
provider_slug: useaxis-dev
scheme_count: 2
schemes:
- bearerFormat: sk_sc_*
  description: 'Axis API key, self-serve at https://useaxis.dev/dashboard. Send as `Authorization: Bearer sk_sc_...`.'
  name: ApiKeyBearer
  scheme: bearer
  sources:
  - openapi/useaxis-dev-openapi.json
  type: http
- description: 'OAuth for MCP clients. Discovery: https://useaxis.dev/.well-known/oauth-authorization-server. Dynamic client registration is supported.'
  flows:
  - authorizationUrl: https://useaxis.dev/api/oauth/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://useaxis.dev/api/oauth/token
  name: OAuth2
  sources:
  - openapi/useaxis-dev-openapi.json
  type: oauth2
slug: useaxis-dev-authentication
source_filename: useaxis-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/useaxis-dev-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: sk_sc_*\n  description: 'Axis API key, self-serve at https://useaxis.dev/dashboard. Send as `Authorization:\n    Bearer sk_sc_...`.'\n  sources:\n  - openapi/useaxis-dev-openapi.json\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://useaxis.dev/api/oauth/authorize\n    tokenUrl: https://useaxis.dev/api/oauth/token\n    scopes: 0\n  description: 'OAuth for MCP clients. Discovery: https://useaxis.dev/.well-known/oauth-authorization-server.\n    Dynamic client registration is supported.'\n  sources:\n  - openapi/useaxis-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/useaxis-dev/authentication/useaxis-dev-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Coordination
- Multi-Agent
- Code Search
- Open Source
---

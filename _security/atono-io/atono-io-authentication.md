---
anonymous_access: false
api_key_in: []
api_specs:
- filename: atono-io-bugs-api-openapi.yml
  format: yaml
  label: Atono Bugs API
  slug: atono-io-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-bugs-api-openapi.yml
- filename: atono-io-flags-api-openapi.yml
  format: yaml
  label: Atono Flags API
  slug: atono-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-flags-api-openapi.yml
- filename: atono-io-stories-api-openapi.yml
  format: yaml
  label: Atono Stories API
  slug: atono-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-stories-api-openapi.yml
- filename: atono-io-teams-api-openapi.yml
  format: yaml
  label: Atono Teams API
  slug: atono-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-teams-api-openapi.yml
- filename: atono-io-users-api-openapi.yml
  format: yaml
  label: Atono Users API
  slug: atono-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-users-api-openapi.yml
- filename: atono-io-workflow-steps-api-openapi.yml
  format: yaml
  label: Atono Workflow Steps API
  slug: atono-io-workflow-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-workflow-steps-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Atono Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atono declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Atono
provider_slug: atono-io
scheme_count: 3
schemes:
- header: X-API-KEY
  in: header
  name: ApiKeyAuth
  note: User-specific keys created on the Integrations page; each key is tied to a user account and cannot be shared across users.
  surface: REST API https://api.atono.io
  type: apiKey
- dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  metadata: https://mcp.atono.io/.well-known/oauth-authorization-server
  name: MCP OAuth
  pkce: S256
  scopes:
  - atono
  surface: Hosted MCP https://mcp.atono.io/mcp
  type: oauth2
- name: SDK environment key
  note: SDKs use an environment key; INVALID_KEY is logged when it is invalid.
  surface: Atono SDKs (feature flags/engagement)
  type: apiKey
slug: atono-io-authentication
source_filename: atono-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Atono authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.atono.io/docs/manage-api-keys.md\ndocs: https://docs.atono.io/reference/overview\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-KEY\n  surface: REST API https://api.atono.io\n  note: User-specific keys created on the Integrations page; each key is tied to a user account and cannot be shared across users.\n- name: MCP OAuth\n  type: oauth2\n  surface: Hosted MCP https://mcp.atono.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  scopes:\n  - atono\n  metadata: https://mcp.atono.io/.well-known/oauth-authorization-server\n  dynamic_client_registration: true\n- name: SDK environment key\n  type: apiKey\n  surface: Atono SDKs (feature flags/engagement)\n  note: SDKs use an environment key; INVALID_KEY is logged when it is invalid.\n"
source_yaml_url: https://artifacts.apis.io/atono-io/authentication/atono-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Project Management
- Feature Flags
- Agile
- Product Management
- MCP
- Bug Tracking
---

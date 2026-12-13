---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sinatra-dev-access-api-openapi.yml
  format: yaml
  label: Sinatra Access API
  slug: sinatra-dev-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-access-api-openapi.yml
- filename: sinatra-dev-billing-api-openapi.yml
  format: yaml
  label: Sinatra Billing API
  slug: sinatra-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-billing-api-openapi.yml
- filename: sinatra-dev-connectors-api-openapi.yml
  format: yaml
  label: Sinatra Connectors API
  slug: sinatra-dev-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-connectors-api-openapi.yml
- filename: sinatra-dev-integrations-api-openapi.yml
  format: yaml
  label: Sinatra Integrations API
  slug: sinatra-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-integrations-api-openapi.yml
- filename: sinatra-dev-me-api-openapi.yml
  format: yaml
  label: Sinatra Me API
  slug: sinatra-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-me-api-openapi.yml
- filename: sinatra-dev-messages-api-openapi.yml
  format: yaml
  label: Sinatra Messages API
  slug: sinatra-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-messages-api-openapi.yml
- filename: sinatra-dev-models-api-openapi.yml
  format: yaml
  label: Sinatra Models API
  slug: sinatra-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-models-api-openapi.yml
- filename: sinatra-dev-repositories-api-openapi.yml
  format: yaml
  label: Sinatra Repositories API
  slug: sinatra-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-repositories-api-openapi.yml
- filename: sinatra-dev-subscriptions-api-openapi.yml
  format: yaml
  label: Sinatra Subscriptions API
  slug: sinatra-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-subscriptions-api-openapi.yml
- filename: sinatra-dev-tasks-api-openapi.yml
  format: yaml
  label: Sinatra Tasks API
  slug: sinatra-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tasks-api-openapi.yml
- filename: sinatra-dev-tickets-api-openapi.yml
  format: yaml
  label: Sinatra Tickets API
  slug: sinatra-dev-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tickets-api-openapi.yml
- filename: sinatra-dev-workspaces-api-openapi.yml
  format: yaml
  label: Sinatra Workspaces API
  slug: sinatra-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-workspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sinatra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sinatra secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sinatra
provider_slug: sinatra-dev
scheme_count: 2
schemes:
- description: A personal access token, which starts with `sntr_`. Create one on the dashboard's CLI & API page (https://app.sinatra.dev/tokens). It acts as you in every workspace you belong to, with your role in each, and expires after at most 365 days. The CLI's browser sign-in sends an OAuth access token here instead.
  expiry: Expires after 30, 90 or 365 days; shown once.
  failure: A missing, malformed, expired or revoked token gets 401 with invalid_token.
  name: bearerAuth
  revocation: Revoke on https://app.sinatra.dev/tokens or with DELETE /v1/me/token (me.revokeToken) sent with the token itself.
  scheme: bearer
  scoping: Tokens have no narrower scopes; a token acts as the user in every workspace they belong to, with their role in each.
  sources:
  - openapi/sinatra-dev-openapi.yml
  - https://www.sinatra.dev/auth.md
  token_prefix: sntr_
  type: http
- authorization_server_metadata: https://api.sinatra.dev/.well-known/oauth-authorization-server
  client_registration: dynamic client registration or a client ID metadata document; public clients use no secret; private_key_jwt for clients that declare it
  documented_only: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.sinatra.dev
  name: oauth2
  note: Documented on auth.md for MCP clients and the CLI; not declared as a securityScheme in the OpenAPI.
  pkce: required, S256 only
  protected_resource_metadata: https://api.sinatra.dev/.well-known/oauth-protected-resource/v1/mcp
  resource: https://api.sinatra.dev/v1/mcp
  scopes:
  - mcp
  - offline_access
  session: A sign-in lasts up to 90 days, or until it goes 30 days unused.
  sources:
  - https://www.sinatra.dev/auth.md
  type: oauth2
slug: sinatra-dev-authentication
source_filename: sinatra-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.sinatra.dev/auth.md\ndocs: https://docs.sinatra.dev/docs/cli-and-api#create-a-token\nsummary:\n  types:\n  - http\n  - oauth2\n  anonymous_access: false\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  token_prefix: sntr_\n  description: A personal access token, which starts with `sntr_`. Create one on the dashboard's\n    CLI & API page (https://app.sinatra.dev/tokens). It acts as you in every workspace you belong\n    to, with your role in each, and expires after at most 365 days. The CLI's browser sign-in\n    sends an OAuth access token here instead.\n  expiry: Expires after 30, 90 or 365 days; shown once.\n  scoping: Tokens have no narrower scopes; a token acts as the user in every workspace they belong to, with their role in each.\n  revocation: Revoke on https://app.sinatra.dev/tokens or with DELETE /v1/me/token (me.revokeToken) sent with the token itself.\n  failure: A missing, malformed,\
  \ expired or revoked token gets 401 with invalid_token.\n  sources:\n  - openapi/sinatra-dev-openapi.yml\n  - https://www.sinatra.dev/auth.md\n- name: oauth2\n  type: oauth2\n  documented_only: true\n  note: Documented on auth.md for MCP clients and the CLI; not declared as a securityScheme in the OpenAPI.\n  issuer: https://api.sinatra.dev\n  authorization_server_metadata: https://api.sinatra.dev/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.sinatra.dev/.well-known/oauth-protected-resource/v1/mcp\n  resource: https://api.sinatra.dev/v1/mcp\n  grant_types: [authorization_code, refresh_token]\n  pkce: required, S256 only\n  client_registration: dynamic client registration or a client ID metadata document; public clients use no secret; private_key_jwt for clients that declare it\n  scopes: [mcp, offline_access]\n  session: A sign-in lasts up to 90 days, or until it goes 30 days unused.\n  sources:\n  - https://www.sinatra.dev/auth.md\n"
source_yaml_url: https://artifacts.apis.io/sinatra-dev/authentication/sinatra-dev-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- AI Coding Agents
- Developer Tools
- Pull Requests
- MCP
- Code Review
- Automation
- CLI
---

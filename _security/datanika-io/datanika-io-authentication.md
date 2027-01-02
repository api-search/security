---
anonymous_access: false
api_key_in: []
api_specs:
- filename: datanika-io-catalog-api-openapi.yml
  format: yaml
  label: Datanika Catalog API
  slug: datanika-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-catalog-api-openapi.yml
- filename: datanika-io-connections-api-openapi.yml
  format: yaml
  label: Datanika Connections API
  slug: datanika-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-connections-api-openapi.yml
- filename: datanika-io-import-api-openapi.yml
  format: yaml
  label: Datanika Import API
  slug: datanika-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-import-api-openapi.yml
- filename: datanika-io-notifications-api-openapi.yml
  format: yaml
  label: Datanika Notifications API
  slug: datanika-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-notifications-api-openapi.yml
- filename: datanika-io-pipelines-api-openapi.yml
  format: yaml
  label: Datanika Pipelines API
  slug: datanika-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-pipelines-api-openapi.yml
- filename: datanika-io-runs-api-openapi.yml
  format: yaml
  label: Datanika Runs API
  slug: datanika-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-runs-api-openapi.yml
- filename: datanika-io-schedules-api-openapi.yml
  format: yaml
  label: Datanika Schedules API
  slug: datanika-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-schedules-api-openapi.yml
- filename: datanika-io-transformations-api-openapi.yml
  format: yaml
  label: Datanika Transformations API
  slug: datanika-io-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-transformations-api-openapi.yml
- filename: datanika-io-uploads-api-openapi.yml
  format: yaml
  label: Datanika Uploads API
  slug: datanika-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-uploads-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Datanika Authentication
name_suffix: Authentication
oauth_flows: []
overview: Datanika secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Datanika
provider_slug: datanika-io
scheme_count: 2
schemes:
- description: API key from Settings > API Keys
  header: 'Authorization: Bearer etf_...'
  key_prefix: etf_
  name: BearerApiKey
  properties:
  - scopes (empty = full access)
  - expires_at (optional)
  - last_used_at
  revocation: Immediate, from Settings
  scheme: bearer
  sources:
  - openapi/datanika-io-openapi.yml
  - https://datanika.io/api/keys/
  storage: Keys are hashed with SHA-256 before storage; shown once at creation
  type: http
- applies_to: https://app.datanika.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://app.datanika.io/oauth/authorize
      pkce: S256 required
      tokenUrl: https://app.datanika.io/oauth/token
  name: MCP OAuth 2.1
  note: 'Approving mints an API key named "MCP: <app name>"; revoking it ends access.'
  registration: https://app.datanika.io/oauth/register (RFC 7591)
  sources:
  - https://app.datanika.io/.well-known/oauth-authorization-server
  - https://datanika.io/docs/mcp-server/
  token_lifetime: Tokens last an hour and refresh silently; refresh tokens rotate on every use
  type: oauth2
slug: datanika-io-authentication
source_filename: datanika-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Datanika authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/datanika-io-openapi.yml\n- https://datanika.io/api/keys/\n- https://datanika.io/docs/mcp-server/\ndocs: https://datanika.io/api/keys/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerApiKey\n  type: http\n  scheme: bearer\n  description: API key from Settings > API Keys\n  key_prefix: etf_\n  header: 'Authorization: Bearer etf_...'\n  properties:\n  - scopes (empty = full access)\n  - expires_at (optional)\n  - last_used_at\n  storage: Keys are hashed with SHA-256 before storage; shown once at creation\n  revocation: Immediate, from Settings\n  sources:\n  - openapi/datanika-io-openapi.yml\n  - https://datanika.io/api/keys/\n- name: MCP OAuth 2.1\n  type: oauth2\n  applies_to: https://app.datanika.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.datanika.io/oauth/authorize\n      tokenUrl: https://app.datanika.io/oauth/token\n      pkce:\
  \ S256 required\n  registration: https://app.datanika.io/oauth/register (RFC 7591)\n  token_lifetime: Tokens last an hour and refresh silently; refresh tokens rotate on every use\n  note: 'Approving mints an API key named \"MCP: <app name>\"; revoking it ends access.'\n  sources:\n  - https://app.datanika.io/.well-known/oauth-authorization-server\n  - https://datanika.io/docs/mcp-server/\n"
source_yaml_url: https://artifacts.apis.io/datanika-io/authentication/datanika-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Data Pipeline
- ELT
- dbt
- Data Integration
- Open Source
- MCP
- AI Agents
---

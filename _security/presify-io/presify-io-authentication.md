---
anonymous_access: false
api_key_in: []
api_specs:
- filename: presify-io-discovery-api-openapi.yml
  format: yaml
  label: Presify Discovery API
  slug: presify-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-discovery-api-openapi.yml
- filename: presify-io-documents-api-openapi.yml
  format: yaml
  label: Presify Documents API
  slug: presify-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-documents-api-openapi.yml
- filename: presify-io-health-api-openapi.yml
  format: yaml
  label: Presify Health API
  slug: presify-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-health-api-openapi.yml
- filename: presify-io-mcp-api-openapi.yml
  format: yaml
  label: Presify MCP API
  slug: presify-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-mcp-api-openapi.yml
- filename: presify-io-oauth-api-openapi.yml
  format: yaml
  label: Presify OAuth API
  slug: presify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/presify-io/openapi/presify-io-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Presify Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Presify secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Presify
provider_slug: presify-io
scheme_count: 2
schemes:
- description: OAuth 2.0 authorization code with PKCE (S256 required). Clients register at https://app.presify.io/api/oauth/register (dynamic client registration), or use the https URL of their Client ID Metadata Document as client_id with no registration; metadata at https://app.presify.io/.well-known/oauth-authorization-server. Revocation at https://app.presify.io/api/oauth/revoke.
  flows:
  - authorizationUrl: https://app.presify.io/api/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://app.presify.io/api/oauth/token
  name: oauth2
  sources:
  - openapi/presify-io-openapi.json
  type: oauth2
- description: Personal access token minted by a Presify owner or admin in Settings, then Connections (365-day lifetime, revocable). Same authorization as an OAuth token.
  name: personalAccessToken
  scheme: bearer
  sources:
  - openapi/presify-io-openapi.json
  type: http
slug: presify-io-authentication
source_filename: presify-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/presify-io-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.presify.io/api/oauth/authorize\n    tokenUrl: https://app.presify.io/api/oauth/token\n    scopes: 1\n  description: OAuth 2.0 authorization code with PKCE (S256 required). Clients register at https://app.presify.io/api/oauth/register\n    (dynamic client registration), or use the https URL of their Client ID Metadata Document\n    as client_id with no registration; metadata at https://app.presify.io/.well-known/oauth-authorization-server.\n    Revocation at https://app.presify.io/api/oauth/revoke.\n  sources:\n  - openapi/presify-io-openapi.json\n- name: personalAccessToken\n  type: http\n  scheme: bearer\n  description: Personal access token minted by a Presify owner or admin in Settings, then Connections\n\
  \    (365-day lifetime, revocable). Same authorization as an OAuth token.\n  sources:\n  - openapi/presify-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/presify-io/authentication/presify-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Team
- Presence
- Monitoring
- Artificial Intelligence
---

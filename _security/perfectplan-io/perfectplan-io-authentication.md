---
anonymous_access: false
api_key_in: []
api_specs:
- filename: perfectplan-io-openapi-generated.yml
  format: yaml
  label: PerfectPlan API
  slug: perfectplan-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfectplan-io/openapi/_ae-authored/perfectplan-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PerfectPlan Authentication
name_suffix: Authentication
oauth_flows: []
overview: PerfectPlan declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PerfectPlan
provider_slug: perfectplan-io
scheme_count: 3
schemes:
- applies_to: REST endpoints (/functions/v1/*)
  bearerFormat: JWT
  description: 'REST endpoints take a signed-in PerfectPlan session token: Authorization: Bearer <token>. Access tokens are JWTs that expire after an hour; the web app refreshes them automatically. API keys are rejected by the REST endpoints.'
  scheme: bearer
  token_lifetime: 1 hour
  type: http
- applies_to: MCP server only
  description: Personal API keys (pp_live_…) created in Settings → API keys; keys are hashed and can be revoked anytime. Accepted by the MCP server only.
  format: Bearer pp_live_…
  in: header
  name: Authorization
  type: apiKey
- applies_to: MCP server
  description: OAuth 2.1 for MCP clients such as Claude, ChatGPT and Cursor added as custom connectors; connected apps are listed in Settings where they can be disconnected.
  dynamic_client_registration: https://perfectplan.io/api/auth/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://perfectplan.io/api/auth/oauth/authorize
      refreshUrl: https://perfectplan.io/api/auth/oauth/token
      scopes:
        mcp: Access the PerfectPlan MCP server
      tokenUrl: https://perfectplan.io/api/auth/oauth/token
  pkce: S256
  revocation: https://perfectplan.io/api/auth/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: perfectplan-io-authentication
source_filename: perfectplan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PerfectPlan authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://perfectplan.io/docs/api; https://perfectplan.io/.well-known/oauth-authorization-server; https://perfectplan.io/.well-known/oauth-protected-resource\ndocs: https://perfectplan.io/docs/api\nschemes:\n- type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: REST endpoints (/functions/v1/*)\n  description: 'REST endpoints take a signed-in PerfectPlan session token: Authorization: Bearer <token>. Access tokens are JWTs that expire after an hour; the web app refreshes them automatically. API keys are rejected by the REST endpoints.'\n  token_lifetime: 1 hour\n- type: apiKey\n  in: header\n  name: Authorization\n  format: Bearer pp_live_…\n  applies_to: MCP server only\n  description: Personal API keys (pp_live_…) created in Settings → API keys; keys are hashed and can be revoked anytime. Accepted by the MCP server only.\n- type: oauth2\n  applies_to: MCP server\n  flows:\n    authorizationCode:\n\
  \      authorizationUrl: https://perfectplan.io/api/auth/oauth/authorize\n      tokenUrl: https://perfectplan.io/api/auth/oauth/token\n      refreshUrl: https://perfectplan.io/api/auth/oauth/token\n      scopes:\n        mcp: Access the PerfectPlan MCP server\n  pkce: S256\n  dynamic_client_registration: https://perfectplan.io/api/auth/oauth/register\n  revocation: https://perfectplan.io/api/auth/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  description: OAuth 2.1 for MCP clients such as Claude, ChatGPT and Cursor added as custom connectors; connected apps are listed in Settings where they can be disconnected.\n"
source_yaml_url: https://artifacts.apis.io/perfectplan-io/authentication/perfectplan-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Business Plans
- Pitch Decks
- Startups
- MCP
- Document Generation
- Fundraising
---

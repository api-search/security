---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stuntdouble-io-a2a-api-openapi.yml
  format: yaml
  label: Stunt Double A2a API
  slug: stuntdouble-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-a2a-api-openapi.yml
- filename: stuntdouble-io-auth-api-openapi.yml
  format: yaml
  label: Stunt Double Auth API
  slug: stuntdouble-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-auth-api-openapi.yml
- filename: stuntdouble-io-desktop-api-openapi.yml
  format: yaml
  label: Stunt Double Desktop API
  slug: stuntdouble-io-desktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-desktop-api-openapi.yml
- filename: stuntdouble-io-discovery-api-openapi.yml
  format: yaml
  label: Stunt Double Discovery API
  slug: stuntdouble-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-discovery-api-openapi.yml
- filename: stuntdouble-io-mcp-api-openapi.yml
  format: yaml
  label: Stunt Double MCP API
  slug: stuntdouble-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-mcp-api-openapi.yml
- filename: stuntdouble-io-status-api-openapi.yml
  format: yaml
  label: Stunt Double Status API
  slug: stuntdouble-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-status-api-openapi.yml
auth_types: []
description: Stunt Double uses OAuth 2.1 with bearer tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stunt Double Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stunt Double declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stunt Double
provider_slug: stuntdouble-io
scheme_count: 1
schemes:
- authorize_url: https://app.stuntdouble.io/oauth/authorize
  evidence: 'Authorization code flow with PKCE (`S256` only):'
  flows:
  - authorization_code
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  how_to_obtain: Dynamic client registration at https://app.stuntdouble.io/oauth/register (no client secret) or using a Client ID Metadata Document as described in the auth.md page.
  name: Stunt Double OAuth
  scopes:
  - mcp:read
  - mcp:write
  - mcp:run
  type: oauth2
slug: stuntdouble-io-authentication
source_filename: stuntdouble-io-authentication.yml
source_heading: Authentication Profile
source_url: https://app.stuntdouble.io/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://app.stuntdouble.io/.well-known/oauth-authorization-server\nsources:\n- https://app.stuntdouble.io/.well-known/oauth-authorization-server\n- https://app.stuntdouble.io/.well-known/oauth-protected-resource\n- https://www.stuntdouble.io/auth.md\n- https://www.stuntdouble.io/use-cases/onboarding-testing\ndescription: Stunt Double uses OAuth 2.1 with bearer tokens.\nschemes:\n- type: oauth2\n  name: Stunt Double OAuth\n  evidence: 'Authorization code flow with PKCE (`S256` only):'\n  flows:\n  - authorization_code\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  authorize_url: https://app.stuntdouble.io/oauth/authorize\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:run\n  how_to_obtain: Dynamic client registration at https://app.stuntdouble.io/oauth/register (no client secret) or using a Client ID Metadata Document\n    as described in the auth.md page.\nnote: 'Access tokens\
  \ are sent in the Authorization header as: Authorization: Bearer <access_token>'\ndocs: https://app.stuntdouble.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/stuntdouble-io/authentication/stuntdouble-io-authentication.yml
summary_line: 1 scheme
tags:
- Product Testing
- User Research
- AI Actors
- Design Tools
- Integration
---

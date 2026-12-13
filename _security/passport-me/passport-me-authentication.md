---
anonymous_access: false
api_key_in: []
api_specs:
- filename: passport-me-analytics-api-openapi.yml
  format: yaml
  label: Passport.Me Analytics API
  slug: passport-me-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-analytics-api-openapi.yml
- filename: passport-me-discovery-api-openapi.yml
  format: yaml
  label: Passport.Me Discovery API
  slug: passport-me-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-discovery-api-openapi.yml
- filename: passport-me-mcp-api-openapi.yml
  format: yaml
  label: Passport.Me MCP API
  slug: passport-me-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-mcp-api-openapi.yml
- filename: passport-me-oauth-api-openapi.yml
  format: yaml
  label: Passport.Me OAuth API
  slug: passport-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-oauth-api-openapi.yml
- filename: passport-me-session-api-openapi.yml
  format: yaml
  label: Passport.Me Session API
  slug: passport-me-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport-me/openapi/passport-me-session-api-openapi.yml
auth_types: []
description: Authentication methods published for Passport.Me
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Passport.Me Authentication
name_suffix: Authentication
oauth_flows: []
overview: Passport.Me declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Passport.Me
provider_slug: passport-me
scheme_count: 2
schemes:
- authorize_url: https://passport.me/oauth/authorize
  evidence: grant_types_supported":["authorization_code","refresh_token","urn:workos:agent-auth:grant-type:claim"]
  flows:
  - authorization_code
  how_to_obtain: Register an application at https://passport.me/register to receive a client_id.
  name: OAuth2
  scopes:
  - passport.mcp
  - profile:identity
  - profile:location
  - profile:employment
  - profile:education
  - profile:subscription
  - profile:financial
  - profile:transport
  - profile:health
  - profile:tech
  - profile:shopping
  - profile:household
  type: oauth2
- evidence: '"bearer_methods_supported": ["header"]'
  header: Authorization
  how_to_obtain: Obtain an access token via the OAuth2 authorization_code flow.
  location: header
  name: Bearer Token
  type: http-bearer
slug: passport-me-authentication
source_filename: passport-me-authentication.yml
source_heading: Authentication Profile
source_url: https://passport.me/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://passport.me/.well-known/oauth-authorization-server\nsources:\n- https://passport.me/.well-known/oauth-authorization-server\n- https://passport.me/.well-known/oauth-protected-resource\ndescription: Authentication methods published for Passport.Me\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: grant_types_supported\":[\"authorization_code\",\"refresh_token\",\"urn:workos:agent-auth:grant-type:claim\"]\n  flows:\n  - authorization_code\n  authorize_url: https://passport.me/oauth/authorize\n  scopes:\n  - passport.mcp\n  - profile:identity\n  - profile:location\n  - profile:employment\n  - profile:education\n  - profile:subscription\n  - profile:financial\n  - profile:transport\n  - profile:health\n  - profile:tech\n  - profile:shopping\n  - profile:household\n  how_to_obtain: Register an application at https://passport.me/register to receive a client_id.\n- type: http-bearer\n\
  \  name: Bearer Token\n  evidence: '\"bearer_methods_supported\": [\"header\"]'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an access token via the OAuth2 authorization_code flow.\ndocs: https://passport.me/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/passport-me/authentication/passport-me-authentication.yml
summary_line: 2 schemes
tags:
- Identity
- Authentication
- Artificial Intelligence
- Data Integration
- Privacy
---

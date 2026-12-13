---
anonymous_access: false
api_key_in: []
api_specs:
- filename: venturu-com-partner-api-openapi.yml
  format: yaml
  label: Venturu Partner API
  slug: venturu-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/venturu-com/openapi/venturu-com-partner-api-openapi.yml
auth_types: []
description: Authentication methods for Venturu APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Venturu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Venturu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Venturu
provider_slug: venturu-com
scheme_count: 2
schemes:
- evidence: All requests to the Venturu API must be authenticated using a bearer token.
  header: Authorization
  how_to_obtain: You receive a unique API key after completing the onboarding process described on the Onboarding page.
  location: header
  name: Venturu API Key
  type: http-bearer
- authorize_url: https://www.venturu.com/api/oauth/mcp/authorize
  evidence: OAuth 2.0 + PKCE authentication for the Venturu MCP server.
  header: Authorization
  how_to_obtain: Clients register dynamically via the Dynamic Client Registration endpoint (https://www.venturu.com/api/oauth/mcp/register) to receive a client_id, then perform the Authorization Code flow with PKCE to obtain tokens.
  location: header
  name: Venturu MCP OAuth
  scopes:
  - mcp:access
  token_url: https://www.venturu.com/api/oauth/mcp/token
  type: oauth2
slug: venturu-com-authentication
source_filename: venturu-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.venturu.com/introduction/onboarding.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.venturu.com/introduction/onboarding.md\nsources:\n- https://developers.venturu.com/introduction/onboarding.md\n- https://developers.venturu.com/getting-started/authentication.md\n- https://developers.venturu.com/mcp-server/authentication.md\n- https://developers.venturu.com/getting-started/making-your-first-call.md\ndescription: Authentication methods for Venturu APIs\nschemes:\n- type: http-bearer\n  name: Venturu API Key\n  evidence: All requests to the Venturu API must be authenticated using a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: You receive a unique API key after completing the onboarding process described on the Onboarding page.\n- type: oauth2\n  name: Venturu MCP OAuth\n  evidence: OAuth 2.0 + PKCE authentication for the Venturu MCP server.\n  location: header\n  header: Authorization\n  token_url: https://www.venturu.com/api/oauth/mcp/token\n\
  \  authorize_url: https://www.venturu.com/api/oauth/mcp/authorize\n  scopes:\n  - mcp:access\n  how_to_obtain: Clients register dynamically via the Dynamic Client Registration endpoint (https://www.venturu.com/api/oauth/mcp/register) to\n    receive a client_id, then perform the Authorization Code flow with PKCE to obtain tokens.\ndocs: https://developers.venturu.com/introduction/onboarding.md\n"
source_yaml_url: https://artifacts.apis.io/venturu-com/authentication/venturu-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Marketplace
- Business
- Brokerage
- Real Estate
---

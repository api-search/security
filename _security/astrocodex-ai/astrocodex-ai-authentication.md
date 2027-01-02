---
anonymous_access: false
api_key_in: []
api_specs:
- filename: astrocodex-ai-account-api-openapi-generated.yml
  format: yaml
  label: AstroCodex Account API
  slug: account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrocodex-ai/openapi/_ae-authored/astrocodex-ai-account-api-openapi-generated.yml
- filename: astrocodex-ai-engine-api-openapi-generated.yml
  format: yaml
  label: AstroCodex Engine API
  slug: engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrocodex-ai/openapi/_ae-authored/astrocodex-ai-engine-api-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AstroCodex Authentication
name_suffix: Authentication
oauth_flows: []
overview: AstroCodex declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AstroCodex
provider_slug: astrocodex-ai
scheme_count: 3
schemes:
- applies_to:
  - Account REST API (https://api.astrocodex.ai)
  - Account MCP
  evidence: https://astrocodex.ai/api-guide/account-api
  header: X-API-Key
  in: header
  name: Account API key
  type: apiKey
- applies_to:
  - Engine REST API (https://engine.astrocodex.ai)
  - Engine MCP
  evidence: https://astrocodex.ai/api-guide/engine-api
  header: X-API-Key
  in: header
  name: Engine API key
  note: An Account API key is refused (403 account_only_key).
  type: apiKey
- applies_to:
  - Account MCP (scope account; OAuth does not work for Account REST)
  - Engine REST (scope rest or rest_mcp)
  - Engine MCP (scope rest_mcp)
  authorization_url: https://astrocodex.ai/oauth/authorize
  evidence: https://api.astrocodex.ai/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: OAuth 2.0
  pkce: S256
  registration_endpoint: https://api.astrocodex.ai/api/oauth/register
  scopes:
  - rest
  - rest_mcp
  - account
  token_endpoint_auth_methods:
  - none
  token_url: https://api.astrocodex.ai/api/oauth/token
  type: oauth2
slug: astrocodex-ai-authentication
source_filename: astrocodex-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://astrocodex.ai/api-guide\n- https://astrocodex.ai/api-guide/account-api\n- https://astrocodex.ai/api-guide/engine-api\n- https://astrocodex.ai/api-guide/engine-mcp\n- https://api.astrocodex.ai/.well-known/oauth-authorization-server\ndocs: https://astrocodex.ai/api-guide\nsummary: API keys in the X-API-Key header, separate per surface (an Account API key is refused by the Engine with 403 account_only_key),\n  plus OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration for the MCP surfaces and the Engine REST\n  API.\nschemes:\n- name: Account API key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to:\n  - Account REST API (https://api.astrocodex.ai)\n  - Account MCP\n  evidence: https://astrocodex.ai/api-guide/account-api\n- name: Engine API key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to:\n  - Engine REST API (https://engine.astrocodex.ai)\n  - Engine MCP\n\
  \  evidence: https://astrocodex.ai/api-guide/engine-api\n  note: An Account API key is refused (403 account_only_key).\n- name: OAuth 2.0\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://astrocodex.ai/oauth/authorize\n  token_url: https://api.astrocodex.ai/api/oauth/token\n  registration_endpoint: https://api.astrocodex.ai/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - rest\n  - rest_mcp\n  - account\n  applies_to:\n  - Account MCP (scope account; OAuth does not work for Account REST)\n  - Engine REST (scope rest or rest_mcp)\n  - Engine MCP (scope rest_mcp)\n  evidence: https://api.astrocodex.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/astrocodex-ai/authentication/astrocodex-ai-authentication.yml
summary_line: 3 schemes
tags:
- Astrology
- Artificial Intelligence
- MCP
- Calculators
- Ephemeris
- Horoscopes
- Vedic Astrology
- Western Astrology
---

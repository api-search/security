---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apixies-io-converter-api-openapi.yml
  format: yaml
  label: Apixies Converter API
  slug: apixies-io-converter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-converter-api-openapi.yml
- filename: apixies-io-generator-api-openapi.yml
  format: yaml
  label: Apixies Generator API
  slug: apixies-io-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-generator-api-openapi.yml
- filename: apixies-io-inspector-api-openapi.yml
  format: yaml
  label: Apixies Inspector API
  slug: apixies-io-inspector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-inspector-api-openapi.yml
- filename: apixies-io-lookup-api-openapi.yml
  format: yaml
  label: Apixies Lookup API
  slug: apixies-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-lookup-api-openapi.yml
- filename: apixies-io-system-api-openapi.yml
  format: yaml
  label: Apixies System API
  slug: apixies-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apixies-io/openapi/apixies-io-system-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Apixies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apixies declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Apixies
provider_slug: apixies-io
scheme_count: 3
schemes:
- description: Registered API key (managed via Laravel Sanctum) or temporary key prefixed tmpk_.
  header: X-API-Key
  in: header
  name: apiKey
  type: apiKey
- description: Sandbox token used by the website tools and playground.
  header: X-Sandbox-Token
  in: header
  name: sandboxToken
  type: apiKey
- applies_to: hosted MCP server https://apixies.io/mcp
  dynamic_client_registration: true
  flows:
  - authorization_code
  metadata: https://apixies.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  scopes:
  - mcp:use
  type: oauth2
slug: apixies-io-authentication
source_filename: apixies-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Apixies authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://apixies.io/docs/authentication\ndocs: https://apixies.io/docs/authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: Registered API key (managed via Laravel Sanctum) or temporary key prefixed tmpk_.\n- name: sandboxToken\n  type: apiKey\n  in: header\n  header: X-Sandbox-Token\n  description: Sandbox token used by the website tools and playground.\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  scopes:\n  - mcp:use\n  applies_to: hosted MCP server https://apixies.io/mcp\n  metadata: https://apixies.io/.well-known/oauth-authorization-server\n  dynamic_client_registration: true\nerrors:\n- status: 401\n  code: MISSING_AUTH\n- status: 401\n  code: INVALID_API_KEY\n- status: 401\n  code: INVALID_TEMP_KEY\n- status: 401\n  code: TEMP_KEY_EXPIRED\n"
source_yaml_url: https://artifacts.apis.io/apixies-io/authentication/apixies-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Developer Tools
- Utilities
- SSL
- DNS
- Email Verification
- PDF Generation
- Data Conversion
- MCP
- Web Inspection
---

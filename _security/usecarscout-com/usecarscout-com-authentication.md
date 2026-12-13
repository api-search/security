---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usecarscout-com-market-api-openapi.yml
  format: yaml
  label: CarScout Market API
  slug: usecarscout-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-market-api-openapi.yml
- filename: usecarscout-com-mcp-api-openapi.yml
  format: yaml
  label: CarScout MCP API
  slug: usecarscout-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-mcp-api-openapi.yml
- filename: usecarscout-com-vin-api-openapi.yml
  format: yaml
  label: CarScout VIN API
  slug: usecarscout-com-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-vin-api-openapi.yml
auth_types: []
description: Authentication schemes for CarScout
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CarScout Authentication
name_suffix: Authentication
oauth_flows: []
overview: CarScout declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CarScout
provider_slug: usecarscout-com
scheme_count: 2
schemes:
- authorize_url: https://clerk.usecarscout.com
  evidence: 'OAuth sign-in: your client asks you to sign in to CarScout and allow access.'
  flows:
  - authorization_code
  how_to_obtain: Run the OAuth authorization code flow with PKCE against the authorization server.
  name: OAuth sign-in
  scopes:
  - carscout:read
  - carscout:write
  type: oauth2
- evidence: 'Send the key in the Authorization header: Authorization: Bearer CARSCOUT_API_KEY'
  header: Authorization
  how_to_obtain: Create an API key in CarScout Settings > Account and copy the generated key.
  location: header
  name: API key
  type: apiKey
slug: usecarscout-com-authentication
source_filename: usecarscout-com-authentication.yml
source_heading: Authentication Profile
source_url: https://usecarscout.com/docs/authentication.md
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://usecarscout.com/docs/authentication.md\nsources:\n- https://usecarscout.com/docs/authentication.md\n- https://usecarscout.com/docs/authentication\ndescription: Authentication schemes for CarScout\nschemes:\n- type: oauth2\n  name: OAuth sign-in\n  evidence: 'OAuth sign-in: your client asks you to sign in to CarScout and allow access.'\n  flows:\n  - authorization_code\n  authorize_url: https://clerk.usecarscout.com\n  scopes:\n  - carscout:read\n  - carscout:write\n  how_to_obtain: Run the OAuth authorization code flow with PKCE against the authorization server.\n- type: apiKey\n  name: API key\n  evidence: 'Send the key in the Authorization header: Authorization: Bearer CARSCOUT_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in CarScout Settings > Account and copy the generated key.\ndocs: https://usecarscout.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/usecarscout-com/authentication/usecarscout-com-authentication.yml
summary_line: 2 schemes
tags:
- Car Scout
- Used Cars
- Market Data
- Alerts
- Automotive
---

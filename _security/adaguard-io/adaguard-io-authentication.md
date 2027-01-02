---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adaguard-io-badges-api-openapi.yml
  format: yaml
  label: ADAGuard Badges API
  slug: adaguard-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-badges-api-openapi.yml
- filename: adaguard-io-public-api-v1-api-openapi.yml
  format: yaml
  label: ADAGuard Public API v1 API
  slug: adaguard-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-public-api-v1-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ADAGuard Authentication
name_suffix: Authentication
oauth_flows: []
overview: ADAGuard declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ADAGuard
provider_slug: adaguard-io
scheme_count: 2
schemes:
- applies_to: REST API https://api.adaguard.io/v1
  in: header
  name: ApiKey
  obtain: https://app.adaguard.io/settings
  parameter: X-API-Key
  plan_required: Professional or higher
  scopes:
  - scans:write
  - scans:delete
  type: apiKey
- applies_to: MCP server https://api.adaguard.io/ai/mcp
  authorization_endpoint: https://api.adaguard.io/ai/authorize
  dynamic_client_registration: https://api.adaguard.io/ai/register
  flows:
  - authorization_code
  - refresh_token
  metadata: https://api.adaguard.io/.well-known/oauth-authorization-server/ai
  name: MCP OAuth
  pkce: S256
  source: https://www.adaguard.io/docs/ai-app
  token_endpoint: https://api.adaguard.io/ai/token
  type: oauth2
slug: adaguard-io-authentication
source_filename: adaguard-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.adaguard.io/llms-full.txt\ndocs: https://www.adaguard.io/docs/api\nname: ADAGuard authentication\nnote: The published OpenAPI declares no securitySchemes; it carries x-api-key as a header parameter on each operation. Schemes below are from the docs and the live OAuth metadata.\nschemes:\n  - name: ApiKey\n    type: apiKey\n    in: header\n    parameter: X-API-Key\n    applies_to: REST API https://api.adaguard.io/v1\n    obtain: https://app.adaguard.io/settings\n    plan_required: Professional or higher\n    scopes: [scans:write, scans:delete]\n  - name: MCP OAuth\n    type: oauth2\n    applies_to: MCP server https://api.adaguard.io/ai/mcp\n    flows: [authorization_code, refresh_token]\n    pkce: S256\n    dynamic_client_registration: https://api.adaguard.io/ai/register\n    authorization_endpoint: https://api.adaguard.io/ai/authorize\n    token_endpoint: https://api.adaguard.io/ai/token\n    metadata: https://api.adaguard.io/.well-known/oauth-authorization-server/ai\n\
  \    source: https://www.adaguard.io/docs/ai-app\n"
source_yaml_url: https://artifacts.apis.io/adaguard-io/authentication/adaguard-io-authentication.yml
summary_line: 2 schemes
tags:
- Accessibility
- Compliance
- Web Accessibility Testing
- ADA
- WCAG
- Software-as-a-Service
- E-Commerce
- Developer Tools
- MCP
---

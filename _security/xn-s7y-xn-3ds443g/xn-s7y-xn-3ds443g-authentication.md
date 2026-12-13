---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xn-s7y-xn-3ds443g-analytics-api-openapi.yml
  format: yaml
  label: Arasaka Oy Analytics API
  slug: xn-s7y-xn-3ds443g-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-analytics-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
  format: yaml
  label: Arasaka Oy Campaign packs API
  slug: xn-s7y-xn-3ds443g-campaign-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-campaign-packs-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-discovery-api-openapi.yml
  format: yaml
  label: Arasaka Oy Discovery API
  slug: xn-s7y-xn-3ds443g-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-discovery-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-links-api-openapi.yml
  format: yaml
  label: Arasaka Oy Links API
  slug: xn-s7y-xn-3ds443g-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-links-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-mcp-api-openapi.yml
  format: yaml
  label: Arasaka Oy MCP API
  slug: xn-s7y-xn-3ds443g-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-mcp-api-openapi.yml
- filename: xn-s7y-xn-3ds443g-oauth-api-openapi.yml
  format: yaml
  label: Arasaka Oy OAuth API
  slug: xn-s7y-xn-3ds443g-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/openapi/xn-s7y-xn-3ds443g-oauth-api-openapi.yml
auth_types: []
description: Authentication schemes for Arasaka Oy API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Arasaka Oy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arasaka Oy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Arasaka Oy
provider_slug: xn-s7y-xn-3ds443g
scheme_count: 2
schemes:
- evidence: 'Anonymous for light use: send sealed `X-Duan-Client-Id` or keep `duan_anon`'
  header: X-Duan-Client-Id
  location: header
  name: X-Duan-Client-Id
  type: apiKey
- authorize_url: GET /oauth/authorize
  evidence: 'OAuth access token — Authorization: Bearer after the browser consent.'
  flows:
  - authorization_code
  - refresh_token
  header: Authorization
  location: header
  name: Authorization
  scopes:
  - links:read
  - links:create
  - links:update
  - links:disable
  - analytics:read
  - batches:create
  token_url: POST /oauth/token
  type: http-bearer
slug: xn-s7y-xn-3ds443g-authentication
source_filename: xn-s7y-xn-3ds443g-authentication.yml
source_heading: Authentication Profile
source_url: https://xn--s7y.xn--3ds443g/en/docs/auth
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://xn--s7y.xn--3ds443g/en/docs/auth\nsources:\n- https://xn--s7y.xn--3ds443g/en/docs/auth\n- https://xn--s7y.xn--3ds443g/en/docs\ndescription: Authentication schemes for Arasaka Oy API\nschemes:\n- type: apiKey\n  name: X-Duan-Client-Id\n  evidence: 'Anonymous for light use: send sealed `X-Duan-Client-Id` or keep `duan_anon`'\n  location: header\n  header: X-Duan-Client-Id\n- type: http-bearer\n  name: Authorization\n  evidence: 'OAuth access token — Authorization: Bearer after the browser consent.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  - refresh_token\n  token_url: POST /oauth/token\n  authorize_url: GET /oauth/authorize\n  scopes:\n  - links:read\n  - links:create\n  - links:update\n  - links:disable\n  - analytics:read\n  - batches:create\ndocs: https://xn--s7y.xn--3ds443g/en/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/xn-s7y-xn-3ds443g/authentication/xn-s7y-xn-3ds443g-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Short Links
- QR Codes
- Finland
---

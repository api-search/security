---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: normstack-io-attestations-api-openapi.yml
  format: yaml
  label: NormStack Attestations API
  slug: normstack-io-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-attestations-api-openapi.yml
- filename: normstack-io-badge-api-openapi.yml
  format: yaml
  label: NormStack Badge API
  slug: normstack-io-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-badge-api-openapi.yml
- filename: normstack-io-crawl-api-openapi.yml
  format: yaml
  label: NormStack Crawl API
  slug: normstack-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-crawl-api-openapi.yml
- filename: normstack-io-health-api-openapi.yml
  format: yaml
  label: NormStack Health API
  slug: normstack-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-health-api-openapi.yml
- filename: normstack-io-mcp-api-openapi.yml
  format: yaml
  label: NormStack MCP API
  slug: normstack-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-mcp-api-openapi.yml
- filename: normstack-io-pipeline-api-openapi.yml
  format: yaml
  label: NormStack Pipeline API
  slug: normstack-io-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-pipeline-api-openapi.yml
- filename: normstack-io-scan-api-openapi.yml
  format: yaml
  label: NormStack Scan API
  slug: normstack-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-scan-api-openapi.yml
- filename: normstack-io-well-known-api-openapi.yml
  format: yaml
  label: NormStack .well Known API
  slug: normstack-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NormStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: NormStack secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: NormStack
provider_slug: normstack-io
scheme_count: 2
schemes:
- description: NormStack paid plan API Token (Starter, Pro, or Agency) from /dashboard.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/normstack-io-openapi.yml
  type: http
- description: NormStack API Token from /dashboard.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/normstack-io-openapi.yml
  type: apiKey
slug: normstack-io-authentication
source_filename: normstack-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://normstack.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: NormStack paid plan API Token (Starter, Pro, or Agency) from /dashboard.\n  sources:\n  - openapi/normstack-io-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: NormStack API Token from /dashboard.\n  sources:\n  - openapi/normstack-io-openapi.yml\ndocs: https://normstack.io/docs\nnotes:\n- Public scanning endpoints work without authentication (rate-limited per IP). Pass your workspace API key in the X-API-Key header to attribute scans to your account and unlock higher limits (up to 10 pages per crawl on paid tiers).\n- 'Pipeline gate authenticates with a SHA-256 hashed scoped Pipeline Token (nsp_live_... minted in /dashboard) sent as Authorization: Bearer.'\n- 'MCP server: Authorization: Bearer <YOUR_NORMSTACK_API_TOKEN>\
  \ (Starter, Pro, or Agency plan) or X-API-Key (https://normstack.io/mcp-server, https://normstack.io/.well-known/mcp.json).'\n- https://normstack.io/.well-known/oauth-protected-resource (HTTP 200) names authorization_servers [https://normstack.io] and scopes compliance:read, compliance:scan; https://normstack.io/.well-known/oauth-authorization-server returned 404.\nkey_prefixes:\n- prefix: nsk_live_\n  use: workspace API key (X-API-Key)\n- prefix: nsp_live_\n  use: scoped CI/CD Pipeline Token\n"
source_yaml_url: https://artifacts.apis.io/normstack-io/authentication/normstack-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Compliance
- Accessibility
- WCAG
- GDPR
- Security
- AI Act
- MCP
- CI/CD
---

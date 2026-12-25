---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proxyempire-io-filters-api-openapi.yml
  format: yaml
  label: ProxyEmpire Filters API
  slug: proxyempire-io-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-filters-api-openapi.yml
- filename: proxyempire-io-isp-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire ISP Proxies API
  slug: proxyempire-io-isp-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-isp-proxies-api-openapi.yml
- filename: proxyempire-io-proxies-api-openapi.yml
  format: yaml
  label: ProxyEmpire Proxies API
  slug: proxyempire-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-proxies-api-openapi.yml
- filename: proxyempire-io-sub-users-api-openapi.yml
  format: yaml
  label: ProxyEmpire Sub Users API
  slug: proxyempire-io-sub-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-sub-users-api-openapi.yml
- filename: proxyempire-io-user-api-openapi.yml
  format: yaml
  label: ProxyEmpire User API
  slug: proxyempire-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxyempire-io/openapi/proxyempire-io-user-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ProxyEmpire Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProxyEmpire secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ProxyEmpire
provider_slug: proxyempire-io
scheme_count: 1
schemes:
- description: 'ProxyEmpire personal access token (opaque string, not a JWT). Created in the dashboard under Settings → API Tokens and sent on every request as `Authorization: Bearer <token>`.'
  name: BearerAuth
  obtain: Dashboard, Settings → API Tokens
  scheme: bearer
  scoping: Tokens carry one or more abilities (read, create, update, delete, isp-orders); see scopes/proxyempire-io-scopes.yml
  sources:
  - openapi/proxyempire-io-openapi.yml
  token_format: opaque
  type: http
slug: proxyempire-io-authentication
source_filename: proxyempire-io-authentication.yml
source_heading: Authentication Profile
source_url: openapi/proxyempire-io-openapi.yml
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://panel.proxyempire.io/docs/openapi.json\ndocs: https://panel.proxyempire.io/docs\nsources:\n- openapi/proxyempire-io-openapi.yml\n- https://panel.proxyempire.io/docs/openapi.json\n- https://proxyempire.io/mcp-server/\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'ProxyEmpire personal access token (opaque string, not a JWT). Created in the dashboard under Settings → API Tokens and sent on every request as `Authorization: Bearer <token>`.'\n  token_format: opaque\n  obtain: Dashboard, Settings → API Tokens\n  scoping: Tokens carry one or more abilities (read, create, update, delete, isp-orders); see scopes/proxyempire-io-scopes.yml\n  sources:\n  - openapi/proxyempire-io-openapi.yml\nfailure_modes:\n- status: 401\n  meaning: Missing or invalid token (Unauthenticated).\n- status: 403\n  meaning: Token lacks the required ability, account banned/deactivated (\"\
  Your account is not active.\"), or account email not verified.\nnon_interactive: true\nmcp:\n  endpoint: https://panel.proxyempire.io/mcp\n  methods:\n  - OAuth connect flow (claude.ai, Claude Desktop) granting read-only access\n  - Personal access token as Authorization Bearer header (command-line clients such as Claude Code), carrying the token's full abilities\n  source: https://panel.proxyempire.io/docs/openapi.json\n"
source_yaml_url: https://artifacts.apis.io/proxyempire-io/authentication/proxyempire-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Proxies
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Web Scraping
- MCP
---

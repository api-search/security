---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: chinakit-io-me-api-openapi.yml
  format: yaml
  label: ChinaKit Me API
  slug: chinakit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-me-api-openapi.yml
- filename: chinakit-io-tools-api-openapi.yml
  format: yaml
  label: ChinaKit Tools API
  slug: chinakit-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-tools-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ChinaKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: ChinaKit secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ChinaKit
provider_slug: chinakit-io
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/chinakit-io-openapi.yml
  type: apiKey
- name: BearerAuth
  scheme: bearer
  sources:
  - openapi/chinakit-io-openapi.yml
  type: http
slug: chinakit-io-authentication
source_filename: chinakit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/chinakit-io-openapi.yml; https://github.com/AbigailDavised/chinakit-mcp README\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/chinakit-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/chinakit-io-openapi.yml\ndocs: https://github.com/AbigailDavised/chinakit-mcp\nnote: Only GET /api/v1/me declares security, and it lists an empty alternative ({}) so the key is optional; the tool endpoints\n  declare none. The MCP server is documented as zero-authentication (\"zero API keys required\"). /api/v1/me was not called.\n"
source_yaml_url: https://artifacts.apis.io/chinakit-io/authentication/chinakit-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Travel
- Visa
- Immigration
- Compliance
- Tax
- Payments
- China
- MCP
---

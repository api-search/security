---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: andro-io-apps-api-openapi.yml
  format: yaml
  label: Andro.io Apps API
  slug: andro-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-apps-api-openapi.yml
- filename: andro-io-categories-api-openapi.yml
  format: yaml
  label: Andro.io Categories API
  slug: andro-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-categories-api-openapi.yml
- filename: andro-io-developers-api-openapi.yml
  format: yaml
  label: Andro.io Developers API
  slug: andro-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andro-io/openapi/andro-io-developers-api-openapi.yml
auth_types:
- apiKey
- none
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Andro.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Andro.io secures its APIs with apiKey and none across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Andro.io
provider_slug: andro-io
scheme_count: 2
schemes:
- description: Every endpoint works without a key at 60 requests per minute per IP.
  name: anonymous
  sources:
  - https://api.andro.io/
  - openapi/andro-io-openapi.yml (security includes an empty requirement {})
  type: none
- description: With a key, send it in the X-API-Key header for 600 requests per minute. Need a key? Contact us.
  in: header
  key_issuance: https://andro.io/contact
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/andro-io-openapi.yml
  - https://api.andro.io/
  - https://mcp.andro.io/
  type: apiKey
slug: andro-io-authentication
source_filename: andro-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.andro.io/\ndocs: https://api.andro.io/\nsummary:\n  types:\n  - apiKey\n  - none\n  api_key_in:\n  - header\n  optional: true\n  note: \"Every endpoint works without a key at 60 requests per minute per IP. With a key, send it in the X-API-Key header for 600 requests per minute. Keys go in the header only — never in the URL. There are no cookies or sessions.\"\nschemes:\n- name: anonymous\n  type: none\n  description: \"Every endpoint works without a key at 60 requests per minute per IP.\"\n  sources:\n  - https://api.andro.io/\n  - openapi/andro-io-openapi.yml (security includes an empty requirement {})\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: \"With a key, send it in the X-API-Key header for 600 requests per minute. Need a key? Contact us.\"\n  key_issuance: https://andro.io/contact\n  sources:\n  - openapi/andro-io-openapi.yml\n  - https://api.andro.io/\n  - https://mcp.andro.io/\n"
source_yaml_url: https://artifacts.apis.io/andro-io/authentication/andro-io-authentication.yml
summary_line: apiKey/none · 2 schemes
tags:
- Android
- Mobile App
- App Catalog
- Google Play
- App Discovery
- Developers
- MCP
- Read Only
---

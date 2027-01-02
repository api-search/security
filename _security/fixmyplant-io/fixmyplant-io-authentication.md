---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fixmyplant-io-account-api-openapi.yml
  format: yaml
  label: FixMyPlant Account API
  slug: fixmyplant-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-account-api-openapi.yml
- filename: fixmyplant-io-actions-api-openapi.yml
  format: yaml
  label: FixMyPlant Actions API
  slug: fixmyplant-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-actions-api-openapi.yml
- filename: fixmyplant-io-agent-api-api-openapi.yml
  format: yaml
  label: FixMyPlant Agent API
  slug: fixmyplant-io-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-agent-api-api-openapi.yml
- filename: fixmyplant-io-mcp-api-openapi.yml
  format: yaml
  label: FixMyPlant MCP API
  slug: fixmyplant-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-mcp-api-openapi.yml
- filename: fixmyplant-io-pricing-api-openapi.yml
  format: yaml
  label: FixMyPlant Pricing API
  slug: fixmyplant-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-pricing-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FixMyPlant Authentication
name_suffix: Authentication
oauth_flows: []
overview: FixMyPlant secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FixMyPlant
provider_slug: fixmyplant-io
scheme_count: 2
schemes:
- description: Optional scoped key (company:read, pricing:read, search:read). Issue one at POST /agent-api/v1/keys.
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/fixmyplant-io-openapi.yml
  type: apiKey
- description: API key. Free-tier operations also work without a key (rate limited).
  name: bearerKey
  scheme: bearer
  sources:
  - openapi/fixmyplant-io-openapi.yml
  type: http
slug: fixmyplant-io-authentication
source_filename: fixmyplant-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/fixmyplant-io-openapi.yml; https://fixmyplant.io/agents\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Optional scoped key (company:read, pricing:read, search:read). Issue\n    one at POST /agent-api/v1/keys.\n  sources:\n  - openapi/fixmyplant-io-openapi.yml\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: API key. Free-tier operations also work without a key (rate limited).\n  sources:\n  - openapi/fixmyplant-io-openapi.yml\ndocs: https://fixmyplant.io/agents\nscopes_documented:\n- read\n- write\n- billing\n- admin\nnote: 'Docs: Bearer keys with scopes read, write, billing, admin. Revoked keys return\n  401; a missing scope returns 403. Keys are issued via POST /agent-api/v1/keys (not\n  called).'\n"
source_yaml_url: https://artifacts.apis.io/fixmyplant-io/authentication/fixmyplant-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Plants
- Gardening
- Plant Identification
- Pet Safety
- Artificial Intelligence
- MCP
- Consumer App
---

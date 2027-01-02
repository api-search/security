---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: alphader-com-alphader-market-data-rest-api-api-openapi.yml
  format: yaml
  label: Alphader Alphader Market Data REST API
  slug: alphader-com-alphader-market-data-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-alphader-market-data-rest-api-api-openapi.yml
- filename: alphader-com-brief-api-openapi.yml
  format: yaml
  label: Alphader Brief API
  slug: alphader-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-brief-api-openapi.yml
- filename: alphader-com-catalog-api-openapi.yml
  format: yaml
  label: Alphader Catalog API
  slug: alphader-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-catalog-api-openapi.yml
- filename: alphader-com-endpoints-api-openapi.yml
  format: yaml
  label: Alphader Endpoints API
  slug: alphader-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-endpoints-api-openapi.yml
- filename: alphader-com-health-api-openapi.yml
  format: yaml
  label: Alphader Health API
  slug: alphader-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-health-api-openapi.yml
- filename: alphader-com-llms-txt-api-openapi.yml
  format: yaml
  label: Alphader Llms.txt API
  slug: alphader-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-llms-txt-api-openapi.yml
- filename: alphader-com-mcp-api-openapi.yml
  format: yaml
  label: Alphader MCP API
  slug: alphader-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-mcp-api-openapi.yml
- filename: alphader-com-openapi-json-api-openapi.yml
  format: yaml
  label: Alphader Openapi.json API
  slug: alphader-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-openapi-json-api-openapi.yml
- filename: alphader-com-series-api-openapi.yml
  format: yaml
  label: Alphader Series API
  slug: alphader-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-series-api-openapi.yml
- filename: alphader-com-views-api-openapi.yml
  format: yaml
  label: Alphader Views API
  slug: alphader-com-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-views-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Alphader Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alphader secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Alphader
provider_slug: alphader-com
scheme_count: 2
schemes:
- description: Alphader API key generated in Console -> Account. Keys begin with the prefix alphader_ and are shown once at creation. A key in the query string is not read.
  in: header
  name: ApiKeyHeader
  parameter: X-API-KEY
  sources:
  - openapi/alphader-com-openapi.json
  - https://alphader.com/docs#authentication
  type: apiKey
- description: 'Same Alphader API key passed as Authorization: Bearer <key>. If both headers are sent, X-API-KEY takes precedence.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/alphader-com-openapi.json
  - https://alphader.com/docs#authentication
  type: http
slug: alphader-com-authentication
source_filename: alphader-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://alphader.com/docs#authentication\ndocs: https://alphader.com/docs#authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: 'Alphader API key generated in Console -> Account. Keys begin with\n    the prefix alphader_ and are shown once at creation. A key in the query string\n    is not read.'\n  sources:\n  - openapi/alphader-com-openapi.json\n  - https://alphader.com/docs#authentication\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Same Alphader API key passed as Authorization: Bearer <key>. If both\n    headers are sent, X-API-KEY takes precedence.'\n  sources:\n  - openapi/alphader-com-openapi.json\n  - https://alphader.com/docs#authentication\nnotes:\n- key_prefix: alphader_\n- Keys are organisation keys; a subset of routes (saved views on /v1/views) require\n  a\
  \ customer-account key and return 403 account_key_required when called with any\n  other key.\n- Browsers cannot call /v1 directly - the API sends no CORS headers; call it from\n  a server, script or agent.\n- /mcp accepts the same key in either header. initialize, ping, notifications and\n  tools/list work without a key for discovery; every tools/call requires a key.\n"
source_yaml_url: https://artifacts.apis.io/alphader-com/authentication/alphader-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Cryptocurrency
- Derivatives
- Options
- Perpetuals
- Futures
- Market Data
- Volatility
- Analytics
- REST API
- MCP
- Trading
---

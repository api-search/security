---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tgmcharts-com-charts-api-openapi.yml
  format: yaml
  label: TGMCharts Charts API
  slug: tgmcharts-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-charts-api-openapi.yml
- filename: tgmcharts-com-keys-api-openapi.yml
  format: yaml
  label: TGMCharts Keys API
  slug: tgmcharts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-keys-api-openapi.yml
- filename: tgmcharts-com-mcp-api-openapi.yml
  format: yaml
  label: TGMCharts MCP API
  slug: tgmcharts-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-mcp-api-openapi.yml
- filename: tgmcharts-com-series-api-openapi.yml
  format: yaml
  label: TGMCharts Series API
  slug: tgmcharts-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-series-api-openapi.yml
- filename: tgmcharts-com-statements-api-openapi.yml
  format: yaml
  label: TGMCharts Statements API
  slug: tgmcharts-com-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-statements-api-openapi.yml
- filename: tgmcharts-com-summary-api-openapi.yml
  format: yaml
  label: TGMCharts Summary API
  slug: tgmcharts-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-summary-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TGMCharts Authentication
name_suffix: Authentication
oauth_flows: []
overview: TGMCharts secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TGMCharts
provider_slug: tgmcharts-com
scheme_count: 1
schemes:
- bearerFormat: tgm_live_…
  description: 'Developer API key (also accepted as an x-api-key header), required for data calls. Free: mint one at https://tgmcharts.com/developers/keys with Google or a confirmed email, no card. Keyed requests are metered against the account''s tier quota and bypass the shared edge cache.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tgmcharts-com-openapi.json
  type: http
slug: tgmcharts-com-authentication
source_filename: tgmcharts-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/tgmcharts-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: tgm_live_…\n  description: 'Developer API key (also accepted as an x-api-key header), required for data\n    calls. Free: mint one at https://tgmcharts.com/developers/keys with Google or a confirmed\n    email, no card. Keyed requests are metered against the account''s tier quota and bypass\n    the shared edge cache.'\n  sources:\n  - openapi/tgmcharts-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tgmcharts-com/authentication/tgmcharts-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Stock Data
- Artificial Intelligence
- Investor
---

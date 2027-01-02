---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tradingagentapp-com-bulk-api-openapi.yml
  format: yaml
  label: Trading Agent Data Bulk API
  slug: tradingagentapp-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-bulk-api-openapi.yml
- filename: tradingagentapp-com-fundamentals-api-openapi.yml
  format: yaml
  label: Trading Agent Data Fundamentals API
  slug: tradingagentapp-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-fundamentals-api-openapi.yml
- filename: tradingagentapp-com-reference-api-openapi.yml
  format: yaml
  label: Trading Agent Data Reference API
  slug: tradingagentapp-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingagentapp-com/openapi/tradingagentapp-com-reference-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Trading Agent Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trading Agent Data secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Trading Agent Data
provider_slug: tradingagentapp-com
scheme_count: 2
schemes:
- description: 'Authorization: Bearer <key>. The public demo key is the word demo. Your own keys (ta_live_…) are at https://www.tradingagentapp.com/account/api-keys.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/tradingagentapp-com-openapi.json
  type: http
- description: The same key in the x-api-key header.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/tradingagentapp-com-openapi.json
  type: apiKey
slug: tradingagentapp-com-authentication
source_filename: tradingagentapp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/tradingagentapp-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <key>. The public demo key is the word demo. Your own\n    keys (ta_live_…) are at https://www.tradingagentapp.com/account/api-keys.'\n  sources:\n  - openapi/tradingagentapp-com-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key in the x-api-key header.\n  sources:\n  - openapi/tradingagentapp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradingagentapp-com/authentication/tradingagentapp-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Financial Data
- API
- Data Licensing
- Market Research
---

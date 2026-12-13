---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tradingcalc-io-primitive-api-openapi.yml
  format: yaml
  label: TradingCalc Primitive API
  slug: tradingcalc-io-primitive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-primitive-api-openapi.yml
- filename: tradingcalc-io-system-api-openapi.yml
  format: yaml
  label: TradingCalc System API
  slug: tradingcalc-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-system-api-openapi.yml
- filename: tradingcalc-io-workflow-api-openapi.yml
  format: yaml
  label: TradingCalc Workflow API
  slug: tradingcalc-io-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingcalc-io/openapi/tradingcalc-io-workflow-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TradingCalc Authentication
name_suffix: Authentication
oauth_flows: []
overview: TradingCalc secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TradingCalc
provider_slug: tradingcalc-io
scheme_count: 1
schemes:
- description: Optional API key. Anonymous callers get a smaller daily quota; the quota is shared with /api/mcp.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tradingcalc-io-openapi.json
  type: http
slug: tradingcalc-io-authentication
source_filename: tradingcalc-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradingcalc-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Optional API key. Anonymous callers get a smaller daily quota; the quota is shared\n    with /api/mcp.\n  sources:\n  - openapi/tradingcalc-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradingcalc-io/authentication/tradingcalc-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Calculators
- Options
- Foreign Exchange
- Cryptocurrency
---

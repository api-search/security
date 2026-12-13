---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tradestarinsider-com-activist-api-openapi.yml
  format: yaml
  label: TradeStar Insider Activist API
  slug: tradestarinsider-com-activist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-activist-api-openapi.yml
- filename: tradestarinsider-com-amendments-api-openapi.yml
  format: yaml
  label: TradeStar Insider Amendments API
  slug: tradestarinsider-com-amendments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-amendments-api-openapi.yml
- filename: tradestarinsider-com-fund-api-openapi.yml
  format: yaml
  label: TradeStar Insider Fund API
  slug: tradestarinsider-com-fund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-fund-api-openapi.yml
- filename: tradestarinsider-com-health-api-openapi.yml
  format: yaml
  label: TradeStar Insider Health API
  slug: tradestarinsider-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-health-api-openapi.yml
- filename: tradestarinsider-com-public-api-openapi.yml
  format: yaml
  label: TradeStar Insider Public API
  slug: tradestarinsider-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-public-api-openapi.yml
- filename: tradestarinsider-com-signals-api-openapi.yml
  format: yaml
  label: TradeStar Insider Signals API
  slug: tradestarinsider-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-signals-api-openapi.yml
- filename: tradestarinsider-com-usaspending-api-openapi.yml
  format: yaml
  label: TradeStar Insider Usaspending API
  slug: tradestarinsider-com-usaspending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-usaspending-api-openapi.yml
- filename: tradestarinsider-com-verify-api-openapi.yml
  format: yaml
  label: TradeStar Insider Verify API
  slug: tradestarinsider-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradestarinsider-com/openapi/tradestarinsider-com-verify-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TradeStar Insider Authentication
name_suffix: Authentication
oauth_flows: []
overview: TradeStar Insider secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TradeStar Insider
provider_slug: tradestarinsider-com
scheme_count: 1
schemes:
- description: Origin-side check that the request came through the RapidAPI gateway.
  in: header
  name: RapidAPIProxySecret
  parameter: X-RapidAPI-Proxy-Secret
  sources:
  - openapi/tradestarinsider-com-openapi.json
  type: apiKey
slug: tradestarinsider-com-authentication
source_filename: tradestarinsider-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradestarinsider-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RapidAPIProxySecret\n  type: apiKey\n  in: header\n  parameter: X-RapidAPI-Proxy-Secret\n  description: Origin-side check that the request came through the RapidAPI gateway.\n  sources:\n  - openapi/tradestarinsider-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradestarinsider-com/authentication/tradestarinsider-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Finance
- Data
- SEC
- Insider Trading
---

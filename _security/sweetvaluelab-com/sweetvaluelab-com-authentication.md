---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sweetvaluelab-com-account-api-openapi.yml
  format: yaml
  label: SweetValueLab Account API
  slug: sweetvaluelab-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-account-api-openapi.yml
- filename: sweetvaluelab-com-ai-bubble-api-openapi.yml
  format: yaml
  label: SweetValueLab AI bubble API
  slug: sweetvaluelab-com-ai-bubble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-ai-bubble-api-openapi.yml
- filename: sweetvaluelab-com-authoring-api-openapi.yml
  format: yaml
  label: SweetValueLab Authoring API
  slug: sweetvaluelab-com-authoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-authoring-api-openapi.yml
- filename: sweetvaluelab-com-calendar-api-openapi.yml
  format: yaml
  label: SweetValueLab Calendar API
  slug: sweetvaluelab-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-calendar-api-openapi.yml
- filename: sweetvaluelab-com-long-tail-api-openapi.yml
  format: yaml
  label: SweetValueLab Long tail API
  slug: sweetvaluelab-com-long-tail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-long-tail-api-openapi.yml
- filename: sweetvaluelab-com-partners-api-openapi.yml
  format: yaml
  label: SweetValueLab Partners API
  slug: sweetvaluelab-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-partners-api-openapi.yml
- filename: sweetvaluelab-com-rates-api-openapi.yml
  format: yaml
  label: SweetValueLab Rates API
  slug: sweetvaluelab-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-rates-api-openapi.yml
- filename: sweetvaluelab-com-restaurants-api-openapi.yml
  format: yaml
  label: SweetValueLab Restaurants API
  slug: sweetvaluelab-com-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-restaurants-api-openapi.yml
- filename: sweetvaluelab-com-sector-boards-api-openapi.yml
  format: yaml
  label: SweetValueLab Sector boards API
  slug: sweetvaluelab-com-sector-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sector-boards-api-openapi.yml
- filename: sweetvaluelab-com-sentiment-api-openapi.yml
  format: yaml
  label: SweetValueLab Sentiment API
  slug: sweetvaluelab-com-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sentiment-api-openapi.yml
- filename: sweetvaluelab-com-stocks-api-openapi.yml
  format: yaml
  label: SweetValueLab Stocks API
  slug: sweetvaluelab-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-stocks-api-openapi.yml
- filename: sweetvaluelab-com-superinvestors-api-openapi.yml
  format: yaml
  label: SweetValueLab Superinvestors API
  slug: sweetvaluelab-com-superinvestors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-superinvestors-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SweetValueLab Authentication
name_suffix: Authentication
oauth_flows: []
overview: SweetValueLab secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SweetValueLab
provider_slug: sweetvaluelab-com
scheme_count: 1
schemes:
- bearerFormat: svl_…
  description: 'A personal API token, minted once by a signed-in person at https://sweetvaluelab.com/account/tokens and shown only then. Sent as `Authorization: Bearer svl_…`, never in a URL. It does not expire on its own and stops working the moment it is revoked. The byline of everything written with it is the account that minted it; no request can name another author. The read endpoints under `/v1/` take no cr'
  name: personalToken
  scheme: bearer
  sources:
  - openapi/sweetvaluelab-com-openapi.json
  type: http
slug: sweetvaluelab-com-authentication
source_filename: sweetvaluelab-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sweetvaluelab-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: personalToken\n  type: http\n  scheme: bearer\n  bearerFormat: svl_…\n  description: 'A personal API token, minted once by a signed-in person at https://sweetvaluelab.com/account/tokens\n    and shown only then. Sent as `Authorization: Bearer svl_…`, never in a URL. It does not\n    expire on its own and stops working the moment it is revoked. The byline of everything written\n    with it is the account that minted it; no request can name another author. The read endpoints\n    under `/v1/` take no cr'\n  sources:\n  - openapi/sweetvaluelab-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sweetvaluelab-com/authentication/sweetvaluelab-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Finance
- Stocks
- Data
- Tools
- Investor
---

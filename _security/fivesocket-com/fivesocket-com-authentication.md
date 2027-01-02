---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fivesocket-com-accounts-api-openapi.yml
  format: yaml
  label: FiveSocket Accounts API
  slug: fivesocket-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivesocket-com/openapi/fivesocket-com-accounts-api-openapi.yml
- filename: fivesocket-com-market-api-openapi.yml
  format: yaml
  label: FiveSocket Market API
  slug: fivesocket-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivesocket-com/openapi/fivesocket-com-market-api-openapi.yml
- filename: fivesocket-com-ready-api-openapi.yml
  format: yaml
  label: FiveSocket Ready API
  slug: fivesocket-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivesocket-com/openapi/fivesocket-com-ready-api-openapi.yml
- filename: fivesocket-com-server-verifications-api-openapi.yml
  format: yaml
  label: FiveSocket Server Verifications API
  slug: fivesocket-com-server-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fivesocket-com/openapi/fivesocket-com-server-verifications-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: FiveSocket Authentication
name_suffix: Authentication
oauth_flows: []
overview: FiveSocket secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FiveSocket
provider_slug: fivesocket-com
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/fivesocket-com-openapi.json
  type: http
slug: fivesocket-com-authentication
source_filename: fivesocket-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: derived\nsource: openapi/fivesocket-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/fivesocket-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/fivesocket-com/authentication/fivesocket-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Fintech
- Trading
- Meta Trader
- Cloud
- Forex
- API
- MetaTrader
---

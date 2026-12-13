---
anonymous_access: false
api_key_in: []
api_specs:
- filename: redbark-com-accounts-api-openapi.yml
  format: yaml
  label: Redbark Accounts API
  slug: redbark-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-accounts-api-openapi.yml
- filename: redbark-com-balances-api-openapi.yml
  format: yaml
  label: Redbark Balances API
  slug: redbark-com-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-balances-api-openapi.yml
- filename: redbark-com-categories-api-openapi.yml
  format: yaml
  label: Redbark Categories API
  slug: redbark-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-categories-api-openapi.yml
- filename: redbark-com-connections-api-openapi.yml
  format: yaml
  label: Redbark Connections API
  slug: redbark-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-connections-api-openapi.yml
- filename: redbark-com-health-api-openapi.yml
  format: yaml
  label: Redbark Health API
  slug: redbark-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-health-api-openapi.yml
- filename: redbark-com-holdings-api-openapi.yml
  format: yaml
  label: Redbark Holdings API
  slug: redbark-com-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-holdings-api-openapi.yml
- filename: redbark-com-trades-api-openapi.yml
  format: yaml
  label: Redbark Trades API
  slug: redbark-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-trades-api-openapi.yml
- filename: redbark-com-transactions-api-openapi.yml
  format: yaml
  label: Redbark Transactions API
  slug: redbark-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbark-com/openapi/redbark-com-transactions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Redbark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Redbark secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Redbark
provider_slug: redbark-com
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 'API key authentication. Use: Authorization: Bearer YOUR_API_KEY'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/redbark-com-openapi.json
  type: http
slug: redbark-com-authentication
source_filename: redbark-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/redbark-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'API key authentication. Use: Authorization: Bearer YOUR_API_KEY'\n  sources:\n  - openapi/redbark-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/redbark-com/authentication/redbark-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Finance
- Banking
- Data Sync
- Automation
---

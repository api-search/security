---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stratumapis-com-suites-api-openapi.yml
  format: yaml
  label: Stratum Suites API
  slug: stratumapis-com-suites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-suites-api-openapi.yml
- filename: stratumapis-com-transactions-api-openapi.yml
  format: yaml
  label: Stratum Transactions API
  slug: stratumapis-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-transactions-api-openapi.yml
- filename: stratumapis-com-webhooks-api-openapi.yml
  format: yaml
  label: Stratum Webhooks API
  slug: stratumapis-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratumapis-com/openapi/stratumapis-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Stratum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stratum secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Stratum
provider_slug: stratumapis-com
scheme_count: 1
schemes:
- description: Your account key from the dashboard.
  in: header
  name: accountKey
  parameter: X-Stratum-Key
  sources:
  - openapi/transactions-openapi.json
  type: apiKey
slug: stratumapis-com-authentication
source_filename: stratumapis-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/transactions-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: accountKey\n  type: apiKey\n  in: header\n  parameter: X-Stratum-Key\n  description: Your account key from the dashboard.\n  sources:\n  - openapi/transactions-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stratumapis-com/authentication/stratumapis-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AML
- Compliance
- United Kingdom
- Finance
---

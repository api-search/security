---
anonymous_access: false
api_key_in: []
api_specs:
- filename: si5-com-br-products-api-openapi.yml
  format: yaml
  label: SI5 Products API
  slug: si5-com-br-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/si5-com-br/openapi/si5-com-br-products-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SI5 Global Authentication
name_suffix: Authentication
oauth_flows: []
overview: SI5 Global secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SI5 Global
provider_slug: si5-com-br
scheme_count: 1
schemes:
- description: 'API token created at https://global.si5.com.br/conta (free account: 30 lookups per day).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/si5-com-br-openapi.json
  type: http
slug: si5-com-br-authentication
source_filename: si5-com-br-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: derived\nsource: openapi/si5-com-br-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API token created at https://global.si5.com.br/conta (free account: 30 lookups\n    per day).'\n  sources:\n  - openapi/si5-com-br-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/si5-com-br/authentication/si5-com-br-authentication.yml
summary_line: http · 1 scheme
tags:
- Retail
- ERP
- Inventory
- Tax Compliance
- Brazil
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fxcalc-exchange-api-openapi.yml
  format: yaml
  label: fxCalc Exchange API
  slug: fxcalc-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-exchange-api-openapi.yml
- filename: fxcalc-health-api-openapi.yml
  format: yaml
  label: fxCalc Health API
  slug: fxcalc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-health-api-openapi.yml
- filename: fxcalc-quote-api-openapi.yml
  format: yaml
  label: fxCalc Quote API
  slug: fxcalc-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-quote-api-openapi.yml
- filename: fxcalc-symbol-api-openapi.yml
  format: yaml
  label: fxCalc Symbol API
  slug: fxcalc-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxcalc/openapi/fxcalc-symbol-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: fxCalc Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: fxCalc secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: fxCalc
provider_slug: fxcalc
scheme_count: 3
schemes:
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/fxcalc-openapi.yml
  type: apiKey
- flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://api.fxcalc.com/oauth/token
  name: oauth
  sources:
  - openapi/fxcalc-openapi.yml
  type: oauth2
- in: header
  name: widgetKey
  parameter: X-Widget-Key
  sources:
  - openapi/fxcalc-openapi.yml
  type: apiKey
slug: fxcalc-authentication
source_filename: fxcalc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/fxcalc-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/fxcalc-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.fxcalc.com/oauth/token\n    scopes: 1\n  sources:\n  - openapi/fxcalc-openapi.yml\n- name: widgetKey\n  type: apiKey\n  in: header\n  parameter: X-Widget-Key\n  sources:\n  - openapi/fxcalc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fxcalc/authentication/fxcalc-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Finance
- Currency
- Data
- Conversion
---

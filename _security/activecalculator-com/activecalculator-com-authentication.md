---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: activecalculator-com-calculators-api-openapi.yml
  format: yaml
  label: ActiveCalculator Calculators API
  slug: activecalculator-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activecalculator-com/openapi/activecalculator-com-calculators-api-openapi.yml
- filename: activecalculator-com-me-api-openapi.yml
  format: yaml
  label: ActiveCalculator Me API
  slug: activecalculator-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activecalculator-com/openapi/activecalculator-com-me-api-openapi.yml
- filename: activecalculator-com-webhooks-api-openapi.yml
  format: yaml
  label: ActiveCalculator Webhooks API
  slug: activecalculator-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activecalculator-com/openapi/activecalculator-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ActiveCalculator Authentication
name_suffix: Authentication
oauth_flows: []
overview: ActiveCalculator secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ActiveCalculator
provider_slug: activecalculator-com
scheme_count: 1
schemes:
- description: Workspace API key generated in Settings > API Keys; "grants you the same permissions as if you were logged in to your ActiveCalculator account".
  in: header
  name: sec0
  parameter: x-ac-api-key
  sources:
  - openapi/activecalculator-com-openapi.yml
  type: apiKey
slug: activecalculator-com-authentication
source_filename: activecalculator-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://docs.activecalculator.com/api-reference/introduction\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: sec0\n  type: apiKey\n  in: header\n  parameter: x-ac-api-key\n  sources:\n  - openapi/activecalculator-com-openapi.yml\n  description: Workspace API key generated in Settings > API Keys; \"grants you the same permissions as if you were logged in to your ActiveCalculator account\".\ndocs: https://docs.activecalculator.com/api-reference/introduction\nderived_from: openapi/activecalculator-com-openapi.yml\nkey_docs: https://activecalculator.com/help/article/api-keys\n"
source_yaml_url: https://artifacts.apis.io/activecalculator-com/authentication/activecalculator-com-authentication.yml
summary_line: apiKey · header sec0 · 1 scheme
tags:
- Calculator Builder
- Service Business Tools
- Integrations
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rightmoney-com-business-api-openapi.yml
  format: yaml
  label: Right Money Business API
  slug: rightmoney-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-business-api-openapi.yml
- filename: rightmoney-com-onboarding-api-openapi.yml
  format: yaml
  label: Right Money Onboarding API
  slug: rightmoney-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-onboarding-api-openapi.yml
- filename: rightmoney-com-user-api-openapi.yml
  format: yaml
  label: Right Money User API
  slug: rightmoney-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightmoney-com/openapi/rightmoney-com-user-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Right Money Authentication
name_suffix: Authentication
oauth_flows: []
overview: Right Money secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Right Money
provider_slug: rightmoney-com
scheme_count: 1
schemes:
- description: API key for agent access. Issued on request during beta.
  in: header
  name: agentKey
  parameter: X-RM-Agent-Key
  sources:
  - openapi/rightmoney-com-openapi.json
  type: apiKey
slug: rightmoney-com-authentication
source_filename: rightmoney-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rightmoney-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: agentKey\n  type: apiKey\n  in: header\n  parameter: X-RM-Agent-Key\n  description: API key for agent access. Issued on request during beta.\n  sources:\n  - openapi/rightmoney-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rightmoney-com/authentication/rightmoney-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Finance
- Artificial Intelligence
- Budgeting
- Banking
- Personal Finance
---

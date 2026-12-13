---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: zephira-ai-company-identity-api-openapi.yml
  format: yaml
  label: Zephira Company identity API
  slug: zephira-ai-company-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-company-identity-api-openapi.yml
- filename: zephira-ai-complete-profile-api-openapi.yml
  format: yaml
  label: Zephira Complete profile API
  slug: zephira-ai-complete-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-complete-profile-api-openapi.yml
- filename: zephira-ai-financials-api-openapi.yml
  format: yaml
  label: Zephira Financials API
  slug: zephira-ai-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-financials-api-openapi.yml
- filename: zephira-ai-people-ownership-api-openapi.yml
  format: yaml
  label: Zephira People & ownership API
  slug: zephira-ai-people-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephira-ai/openapi/zephira-ai-people-ownership-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zephira Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zephira secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zephira
provider_slug: zephira-ai
scheme_count: 1
schemes:
- description: 'Enter the complete header value: Token YOUR_ZEPHIRA_API_KEY using your dashboard-generated API token. Generate it in Dashboard → API keys. Include Token followed by one space and the token. Existing active production dashboard keys also work.'
  in: header
  name: tokenAuth
  parameter: Authorization
  sources:
  - openapi/zephira-ai-openapi.yml
  type: apiKey
slug: zephira-ai-authentication
source_filename: zephira-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zephira-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: tokenAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Enter the complete header value: Token YOUR_ZEPHIRA_API_KEY using your dashboard-generated\n    API token. Generate it in Dashboard → API keys. Include Token followed by one space and\n    the token. Existing active production dashboard keys also work.'\n  sources:\n  - openapi/zephira-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zephira-ai/authentication/zephira-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data
- Finance
- Real-Time
---

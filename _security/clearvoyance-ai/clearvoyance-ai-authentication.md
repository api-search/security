---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clearvoyance-ai-account-api-openapi.yml
  format: yaml
  label: Clearvoyance Account API
  slug: clearvoyance-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-account-api-openapi.yml
- filename: clearvoyance-ai-accounts-api-openapi.yml
  format: yaml
  label: Clearvoyance Accounts API
  slug: clearvoyance-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-accounts-api-openapi.yml
- filename: clearvoyance-ai-campaigns-api-openapi.yml
  format: yaml
  label: Clearvoyance Campaigns API
  slug: clearvoyance-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-campaigns-api-openapi.yml
- filename: clearvoyance-ai-pricing-api-openapi.yml
  format: yaml
  label: Clearvoyance Pricing API
  slug: clearvoyance-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-pricing-api-openapi.yml
- filename: clearvoyance-ai-surveys-api-openapi.yml
  format: yaml
  label: Clearvoyance Surveys API
  slug: clearvoyance-ai-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-surveys-api-openapi.yml
- filename: clearvoyance-ai-top-ups-api-openapi.yml
  format: yaml
  label: Clearvoyance Top Ups API
  slug: clearvoyance-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearvoyance-ai/openapi/clearvoyance-ai-top-ups-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Clearvoyance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clearvoyance secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Clearvoyance
provider_slug: clearvoyance-ai
scheme_count: 1
schemes:
- description: 'Authorization: Bearer cv_live_… or cv_test_…, from POST /accounts'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/clearvoyance-ai-openapi.yml
  type: http
slug: clearvoyance-ai-authentication
source_filename: clearvoyance-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/clearvoyance-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer cv_live_… or cv_test_…, from POST /accounts'\n  sources:\n  - openapi/clearvoyance-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/clearvoyance-ai/authentication/clearvoyance-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Customer Feedback
- Surveys
- NPS
- Artificial Intelligence
- MCP
- Agents
- Voice
---

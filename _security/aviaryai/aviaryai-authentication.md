---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: aviaryai-actionlogs-api-openapi.yml
  format: yaml
  label: AviaryAI Action Logs API
  slug: aviaryai-actionlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-actionlogs-api-openapi.yml
- filename: aviaryai-actions-api-openapi.yml
  format: yaml
  label: AviaryAI Actions API
  slug: aviaryai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-actions-api-openapi.yml
- filename: aviaryai-callactions-api-openapi.yml
  format: yaml
  label: AviaryAI Call Actions API
  slug: aviaryai-callactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-callactions-api-openapi.yml
- filename: aviaryai-callmetrics-api-openapi.yml
  format: yaml
  label: AviaryAI Call Metrics API
  slug: aviaryai-callmetrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-callmetrics-api-openapi.yml
- filename: aviaryai-calls-api-openapi.yml
  format: yaml
  label: AviaryAI Calls API
  slug: aviaryai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-calls-api-openapi.yml
- filename: aviaryai-customer-data-api-openapi.yml
  format: yaml
  label: AviaryAI Customer Data API
  slug: aviaryai-customer-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-customer-data-api-openapi.yml
- filename: aviaryai-customers-api-openapi.yml
  format: yaml
  label: AviaryAI Customers API
  slug: aviaryai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-customers-api-openapi.yml
- filename: aviaryai-integrations-api-openapi.yml
  format: yaml
  label: AviaryAI Integrations API
  slug: aviaryai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-integrations-api-openapi.yml
- filename: aviaryai-mappings-api-openapi.yml
  format: yaml
  label: AviaryAI Mappings API
  slug: aviaryai-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-mappings-api-openapi.yml
- filename: aviaryai-output-api-openapi.yml
  format: yaml
  label: AviaryAI Output API
  slug: aviaryai-output-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-output-api-openapi.yml
- filename: aviaryai-schedulingrules-api-openapi.yml
  format: yaml
  label: AviaryAI Scheduling Rules API
  slug: aviaryai-schedulingrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-schedulingrules-api-openapi.yml
- filename: aviaryai-use-cases-api-openapi.yml
  format: yaml
  label: AviaryAI Use Cases API
  slug: aviaryai-use-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviaryai/openapi/aviaryai-use-cases-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AviaryAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: AviaryAI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AviaryAI
provider_slug: aviaryai
scheme_count: 1
schemes:
- description: API key for authentication
  in: header
  name: ApiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/aviaryai-openapi.yml
  type: apiKey
slug: aviaryai-authentication
source_filename: aviaryai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/aviaryai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: API key for authentication\n  sources:\n  - openapi/aviaryai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aviaryai/authentication/aviaryai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Voice Agents
- Conversational AI
- Financial Services
- Credit Union
- Banking
- Collection
---

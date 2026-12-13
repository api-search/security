---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: tradesapi-com-batch-jobs-api-openapi.yml
  format: yaml
  label: TradesAPI Batch Jobs API
  slug: tradesapi-com-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-batch-jobs-api-openapi.yml
- filename: tradesapi-com-billing-api-openapi.yml
  format: yaml
  label: TradesAPI Billing API
  slug: tradesapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-billing-api-openapi.yml
- filename: tradesapi-com-export-api-openapi.yml
  format: yaml
  label: TradesAPI Export API
  slug: tradesapi-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-export-api-openapi.yml
- filename: tradesapi-com-health-api-openapi.yml
  format: yaml
  label: TradesAPI Health API
  slug: tradesapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-health-api-openapi.yml
- filename: tradesapi-com-monitoring-api-openapi.yml
  format: yaml
  label: TradesAPI Monitoring API
  slug: tradesapi-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-monitoring-api-openapi.yml
- filename: tradesapi-com-public-api-openapi.yml
  format: yaml
  label: TradesAPI Public API
  slug: tradesapi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-public-api-openapi.yml
- filename: tradesapi-com-resolve-api-openapi.yml
  format: yaml
  label: TradesAPI Resolve API
  slug: tradesapi-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-resolve-api-openapi.yml
- filename: tradesapi-com-search-api-openapi.yml
  format: yaml
  label: TradesAPI Search API
  slug: tradesapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-search-api-openapi.yml
- filename: tradesapi-com-status-api-openapi.yml
  format: yaml
  label: TradesAPI Status API
  slug: tradesapi-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-status-api-openapi.yml
- filename: tradesapi-com-verify-api-openapi.yml
  format: yaml
  label: TradesAPI Verify API
  slug: tradesapi-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-verify-api-openapi.yml
- filename: tradesapi-com-webhooks-api-openapi.yml
  format: yaml
  label: TradesAPI Webhooks API
  slug: tradesapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TradesAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TradesAPI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TradesAPI
provider_slug: tradesapi-com
scheme_count: 1
schemes:
- description: API key for authenticated endpoints. Sign up at /auth/login to get one. Every successful verification consumes one credit.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/tradesapi-com-openapi.json
  type: apiKey
slug: tradesapi-com-authentication
source_filename: tradesapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tradesapi-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key for authenticated endpoints. Sign up at /auth/login to get one. Every\n    successful verification consumes one credit.\n  sources:\n  - openapi/tradesapi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tradesapi-com/authentication/tradesapi-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- License Verification
- B2B SaaS
- Monitoring
- Municipal Licensing
- Compliance
- MCP
---

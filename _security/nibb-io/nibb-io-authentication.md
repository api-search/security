---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nibb-io-captures-api-openapi.yml
  format: yaml
  label: Nibb Captures API
  slug: nibb-io-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-captures-api-openapi.yml
- filename: nibb-io-chat-api-openapi.yml
  format: yaml
  label: Nibb Chat API
  slug: nibb-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-chat-api-openapi.yml
- filename: nibb-io-connections-api-openapi.yml
  format: yaml
  label: Nibb Connections API
  slug: nibb-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-connections-api-openapi.yml
- filename: nibb-io-demo-api-openapi.yml
  format: yaml
  label: Nibb Demo API
  slug: nibb-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-demo-api-openapi.yml
- filename: nibb-io-export-api-openapi.yml
  format: yaml
  label: Nibb Export API
  slug: nibb-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-export-api-openapi.yml
- filename: nibb-io-foods-api-openapi.yml
  format: yaml
  label: Nibb Foods API
  slug: nibb-io-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-foods-api-openapi.yml
- filename: nibb-io-health-api-openapi.yml
  format: yaml
  label: Nibb Health API
  slug: nibb-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-health-api-openapi.yml
- filename: nibb-io-journal-context-api-openapi.yml
  format: yaml
  label: Nibb Journal Context API
  slug: nibb-io-journal-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-journal-context-api-openapi.yml
- filename: nibb-io-mcp-guide-api-openapi.yml
  format: yaml
  label: Nibb MCP Guide API
  slug: nibb-io-mcp-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-mcp-guide-api-openapi.yml
- filename: nibb-io-meal-variants-api-openapi.yml
  format: yaml
  label: Nibb Meal Variants API
  slug: nibb-io-meal-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-meal-variants-api-openapi.yml
- filename: nibb-io-meals-api-openapi.yml
  format: yaml
  label: Nibb Meals API
  slug: nibb-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-meals-api-openapi.yml
- filename: nibb-io-nutrition-api-openapi.yml
  format: yaml
  label: Nibb Nutrition API
  slug: nibb-io-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-nutrition-api-openapi.yml
- filename: nibb-io-photos-api-openapi.yml
  format: yaml
  label: Nibb Photos API
  slug: nibb-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-photos-api-openapi.yml
- filename: nibb-io-progress-report-api-openapi.yml
  format: yaml
  label: Nibb Progress Report API
  slug: nibb-io-progress-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-progress-report-api-openapi.yml
- filename: nibb-io-saved-meals-api-openapi.yml
  format: yaml
  label: Nibb Saved Meals API
  slug: nibb-io-saved-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-saved-meals-api-openapi.yml
- filename: nibb-io-settings-api-openapi.yml
  format: yaml
  label: Nibb Settings API
  slug: nibb-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-settings-api-openapi.yml
- filename: nibb-io-status-api-openapi.yml
  format: yaml
  label: Nibb Status API
  slug: nibb-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-status-api-openapi.yml
- filename: nibb-io-summary-api-openapi.yml
  format: yaml
  label: Nibb Summary API
  slug: nibb-io-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-summary-api-openapi.yml
- filename: nibb-io-sync-api-openapi.yml
  format: yaml
  label: Nibb Sync API
  slug: nibb-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-sync-api-openapi.yml
- filename: nibb-io-weights-api-openapi.yml
  format: yaml
  label: Nibb Weights API
  slug: nibb-io-weights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibb-io/openapi/nibb-io-weights-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nibb Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nibb secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nibb
provider_slug: nibb-io
scheme_count: 1
schemes:
- description: Personal API token or OAuth access token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/nibb-io-openapi.yml
  type: http
slug: nibb-io-authentication
source_filename: nibb-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/nibb-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Personal API token or OAuth access token\n  sources:\n  - openapi/nibb-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nibb-io/authentication/nibb-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Nutrition
- Food Logging
- Calorie Tracking
- Health
- MCP
- Consumer App
---

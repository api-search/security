---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: scaledthought-com-account-api-openapi.yml
  format: yaml
  label: ScaledThought Account API
  slug: scaledthought-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-account-api-openapi.yml
- filename: scaledthought-com-accounts-api-openapi.yml
  format: yaml
  label: ScaledThought Accounts API
  slug: scaledthought-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-accounts-api-openapi.yml
- filename: scaledthought-com-batches-api-openapi.yml
  format: yaml
  label: ScaledThought Batches API
  slug: scaledthought-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-batches-api-openapi.yml
- filename: scaledthought-com-billing-api-openapi.yml
  format: yaml
  label: ScaledThought Billing API
  slug: scaledthought-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-billing-api-openapi.yml
- filename: scaledthought-com-dashboard-api-openapi.yml
  format: yaml
  label: ScaledThought Dashboard API
  slug: scaledthought-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-dashboard-api-openapi.yml
- filename: scaledthought-com-device-api-openapi.yml
  format: yaml
  label: ScaledThought Device API
  slug: scaledthought-com-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-device-api-openapi.yml
- filename: scaledthought-com-files-api-openapi.yml
  format: yaml
  label: ScaledThought Files API
  slug: scaledthought-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-files-api-openapi.yml
- filename: scaledthought-com-fine-tuning-api-openapi.yml
  format: yaml
  label: ScaledThought Fine Tuning API
  slug: scaledthought-com-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-fine-tuning-api-openapi.yml
- filename: scaledthought-com-keys-api-openapi.yml
  format: yaml
  label: ScaledThought Keys API
  slug: scaledthought-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-keys-api-openapi.yml
- filename: scaledthought-com-mcp-api-openapi.yml
  format: yaml
  label: ScaledThought MCP API
  slug: scaledthought-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-mcp-api-openapi.yml
- filename: scaledthought-com-members-api-openapi.yml
  format: yaml
  label: ScaledThought Members API
  slug: scaledthought-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-members-api-openapi.yml
- filename: scaledthought-com-messages-api-openapi.yml
  format: yaml
  label: ScaledThought Messages API
  slug: scaledthought-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-messages-api-openapi.yml
- filename: scaledthought-com-models-api-openapi.yml
  format: yaml
  label: ScaledThought Models API
  slug: scaledthought-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-models-api-openapi.yml
- filename: scaledthought-com-status-api-openapi.yml
  format: yaml
  label: ScaledThought Status API
  slug: scaledthought-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-status-api-openapi.yml
- filename: scaledthought-com-trial-api-openapi.yml
  format: yaml
  label: ScaledThought Trial API
  slug: scaledthought-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-trial-api-openapi.yml
- filename: scaledthought-com-usage-api-openapi.yml
  format: yaml
  label: ScaledThought Usage API
  slug: scaledthought-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-usage-api-openapi.yml
- filename: scaledthought-com-videos-api-openapi.yml
  format: yaml
  label: ScaledThought Videos API
  slug: scaledthought-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-videos-api-openapi.yml
- filename: scaledthought-com-webhooks-api-openapi.yml
  format: yaml
  label: ScaledThought Webhooks API
  slug: scaledthought-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledthought-com/openapi/scaledthought-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: ScaledThought Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScaledThought secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ScaledThought
provider_slug: scaledthought-com
scheme_count: 2
schemes:
- description: st_{region}_{env}_… key
  name: apiKey
  scheme: bearer
  sources:
  - openapi/scaledthought-com-openapi.json
  type: http
- description: st_{region}_{env}_… key
  in: header
  name: anthropicApiKey
  parameter: x-api-key
  sources:
  - openapi/scaledthought-com-openapi.json
  type: apiKey
slug: scaledthought-com-authentication
source_filename: scaledthought-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/scaledthought-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: st_{region}_{env}_… key\n  sources:\n  - openapi/scaledthought-com-openapi.json\n- name: anthropicApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: st_{region}_{env}_… key\n  sources:\n  - openapi/scaledthought-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scaledthought-com/authentication/scaledthought-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Inference
- Open Models
- Token Pricing
- Data Residency
- Agent Tools
- CLI
---

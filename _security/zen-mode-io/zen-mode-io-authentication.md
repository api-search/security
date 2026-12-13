---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zen-mode-io-activity-api-openapi.yml
  format: yaml
  label: ZenMode Activity API
  slug: zen-mode-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-activity-api-openapi.yml
- filename: zen-mode-io-analytics-api-openapi.yml
  format: yaml
  label: ZenMode Analytics API
  slug: zen-mode-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-analytics-api-openapi.yml
- filename: zen-mode-io-conversations-api-openapi.yml
  format: yaml
  label: ZenMode Conversations API
  slug: zen-mode-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-conversations-api-openapi.yml
- filename: zen-mode-io-leads-api-openapi.yml
  format: yaml
  label: ZenMode Leads API
  slug: zen-mode-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-leads-api-openapi.yml
- filename: zen-mode-io-status-api-openapi.yml
  format: yaml
  label: ZenMode Status API
  slug: zen-mode-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-status-api-openapi.yml
- filename: zen-mode-io-suppressions-api-openapi.yml
  format: yaml
  label: ZenMode Suppressions API
  slug: zen-mode-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-suppressions-api-openapi.yml
- filename: zen-mode-io-tasks-api-openapi.yml
  format: yaml
  label: ZenMode Tasks API
  slug: zen-mode-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-tasks-api-openapi.yml
- filename: zen-mode-io-webhooks-api-openapi.yml
  format: yaml
  label: ZenMode Webhooks API
  slug: zen-mode-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zen-mode-io/openapi/zen-mode-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ZenMode Authentication
name_suffix: Authentication
oauth_flows: []
overview: ZenMode secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ZenMode
provider_slug: zen-mode-io
scheme_count: 1
schemes:
- description: An API key created in the dashboard on the API page (/dashboard/api).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/zen-mode-io-openapi-full.json
  - openapi/zen-mode-io-openapi.json
  type: http
slug: zen-mode-io-authentication
source_filename: zen-mode-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zen-mode-io-openapi-full.json, openapi/zen-mode-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key created in the dashboard on the API page (/dashboard/api).\n  sources:\n  - openapi/zen-mode-io-openapi-full.json\n  - openapi/zen-mode-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/zen-mode-io/authentication/zen-mode-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Automation
- Sales
- LinkedIn
- Artificial Intelligence
- Software-as-a-Service
- Marketing
---

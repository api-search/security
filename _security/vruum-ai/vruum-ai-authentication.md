---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vruum-ai-analytics-api-openapi.yml
  format: yaml
  label: Vruum Analytics API
  slug: vruum-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-analytics-api-openapi.yml
- filename: vruum-ai-deals-api-openapi.yml
  format: yaml
  label: Vruum Deals API
  slug: vruum-ai-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-deals-api-openapi.yml
- filename: vruum-ai-facade-api-openapi.yml
  format: yaml
  label: Vruum Facade API
  slug: vruum-ai-facade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-facade-api-openapi.yml
- filename: vruum-ai-intelligence-api-openapi.yml
  format: yaml
  label: Vruum Intelligence API
  slug: vruum-ai-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-intelligence-api-openapi.yml
- filename: vruum-ai-marketing-api-openapi.yml
  format: yaml
  label: Vruum Marketing API
  slug: vruum-ai-marketing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-marketing-api-openapi.yml
- filename: vruum-ai-network-api-openapi.yml
  format: yaml
  label: Vruum Network API
  slug: vruum-ai-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-network-api-openapi.yml
- filename: vruum-ai-outreach-api-openapi.yml
  format: yaml
  label: Vruum Outreach API
  slug: vruum-ai-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-outreach-api-openapi.yml
- filename: vruum-ai-people-api-openapi.yml
  format: yaml
  label: Vruum People API
  slug: vruum-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-people-api-openapi.yml
- filename: vruum-ai-tasks-api-openapi.yml
  format: yaml
  label: Vruum Tasks API
  slug: vruum-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vruum-ai/openapi/vruum-ai-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vruum Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vruum secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vruum
provider_slug: vruum-ai
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Vruum login token or API token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/api.vruum.ai-openapi.json
  - openapi/vruum-ai-openapi.json
  - openapi/vruum.ai-openapi.json
  type: http
slug: vruum-ai-authentication
source_filename: vruum-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/api.vruum.ai-openapi.json, openapi/vruum-ai-openapi.json, openapi/vruum.ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Vruum login token or API token.\n  sources:\n  - openapi/api.vruum.ai-openapi.json\n  - openapi/vruum-ai-openapi.json\n  - openapi/vruum.ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vruum-ai/authentication/vruum-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Sales
- Marketing
- B2B
- Revenue
---

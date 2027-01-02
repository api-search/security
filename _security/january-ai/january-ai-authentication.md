---
anonymous_access: false
api_key_in: []
api_specs:
- filename: january-ai-authentication-api-openapi.yml
  format: yaml
  label: January AI Authentication API
  slug: january-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-authentication-api-openapi.yml
- filename: january-ai-credits-api-openapi.yml
  format: yaml
  label: January AI Credits API
  slug: january-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-credits-api-openapi.yml
- filename: january-ai-extractions-api-openapi.yml
  format: yaml
  label: January AI Extractions API
  slug: january-ai-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-extractions-api-openapi.yml
- filename: january-ai-food-analysis-api-openapi.yml
  format: yaml
  label: January AI Food Analysis API
  slug: january-ai-food-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-analysis-api-openapi.yml
- filename: january-ai-food-logs-api-openapi.yml
  format: yaml
  label: January AI Food Logs API
  slug: january-ai-food-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-logs-api-openapi.yml
- filename: january-ai-foods-api-openapi.yml
  format: yaml
  label: January AI Foods API
  slug: january-ai-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-foods-api-openapi.yml
- filename: january-ai-glucose-api-openapi.yml
  format: yaml
  label: January AI Glucose API
  slug: january-ai-glucose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-glucose-api-openapi.yml
- filename: january-ai-literature-api-openapi.yml
  format: yaml
  label: January AI Literature API
  slug: january-ai-literature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-literature-api-openapi.yml
- filename: january-ai-patients-api-openapi.yml
  format: yaml
  label: January AI Patients API
  slug: january-ai-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-patients-api-openapi.yml
- filename: january-ai-restaurants-api-openapi.yml
  format: yaml
  label: January AI Restaurants API
  slug: january-ai-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-restaurants-api-openapi.yml
- filename: january-ai-water-logs-api-openapi.yml
  format: yaml
  label: January AI Water Logs API
  slug: january-ai-water-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-water-logs-api-openapi.yml
- filename: january-ai-weight-logs-api-openapi.yml
  format: yaml
  label: January AI Weight Logs API
  slug: january-ai-weight-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-weight-logs-api-openapi.yml
- filename: january-ai-chat-completions-api-openapi.yml
  format: yaml
  label: January AI Chat Completions API
  slug: january-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: January AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: January AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: January AI
provider_slug: january-ai
scheme_count: 1
schemes:
- bearerFormat: opaque
  description: 'Your credential, sent as `Authorization: Bearer <credential>`. Two kinds reach this API, and the prefix tells them apart.


    **API key (`sk-…`)** — created in the [Developer Dashboard](https://dashboard.january.ai), it authenticates your whole account. Use it only where you control the machine — never inside a mobile app or a browser. Every endpoint accepts it.


    **Client token (`ct-…`)** — a short-l'
  name: JanuaryCredential
  scheme: bearer
  sources:
  - openapi/january-ai-openapi.json
  type: http
slug: january-ai-authentication
source_filename: january-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/january-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: JanuaryCredential\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: |-\n    Your credential, sent as `Authorization: Bearer <credential>`. Two kinds reach this API, and the prefix tells them apart.\n\n    **API key (`sk-…`)** — created in the [Developer Dashboard](https://dashboard.january.ai), it authenticates your whole account. Use it only where you control the machine — never inside a mobile app or a browser. Every endpoint accepts it.\n\n    **Client token (`ct-…`)** — a short-l\n  sources:\n  - openapi/january-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/january-ai/authentication/january-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Health
- Artificial Intelligence
- Data
---

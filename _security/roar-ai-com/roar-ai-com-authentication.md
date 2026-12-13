---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roar-ai-com-account-api-openapi.yml
  format: yaml
  label: Roar AI Account API
  slug: roar-ai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-account-api-openapi.yml
- filename: roar-ai-com-app-data-api-openapi.yml
  format: yaml
  label: Roar AI App data API
  slug: roar-ai-com-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-app-data-api-openapi.yml
- filename: roar-ai-com-apps-api-openapi.yml
  format: yaml
  label: Roar AI Apps API
  slug: roar-ai-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-apps-api-openapi.yml
- filename: roar-ai-com-assistant-api-openapi.yml
  format: yaml
  label: Roar AI Assistant API
  slug: roar-ai-com-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-assistant-api-openapi.yml
- filename: roar-ai-com-gateway-api-openapi.yml
  format: yaml
  label: Roar AI Gateway API
  slug: roar-ai-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-gateway-api-openapi.yml
- filename: roar-ai-com-keys-api-openapi.yml
  format: yaml
  label: Roar AI Keys API
  slug: roar-ai-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-keys-api-openapi.yml
- filename: roar-ai-com-projects-api-openapi.yml
  format: yaml
  label: Roar AI Projects API
  slug: roar-ai-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-projects-api-openapi.yml
- filename: roar-ai-com-tool-gateway-api-openapi.yml
  format: yaml
  label: Roar AI Tool gateway API
  slug: roar-ai-com-tool-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-tool-gateway-api-openapi.yml
- filename: roar-ai-com-usage-api-openapi.yml
  format: yaml
  label: Roar AI Usage API
  slug: roar-ai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-usage-api-openapi.yml
- filename: roar-ai-com-webhooks-api-openapi.yml
  format: yaml
  label: Roar AI Webhooks API
  slug: roar-ai-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roar-ai-com/openapi/roar-ai-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Roar AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roar AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Roar AI
provider_slug: roar-ai-com
scheme_count: 1
schemes:
- bearerFormat: roar_live_…
  description: A scoped Roar API key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/roar-ai-com-openapi.json
  type: http
slug: roar-ai-com-authentication
source_filename: roar-ai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/roar-ai-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: roar_live_…\n  description: A scoped Roar API key.\n  sources:\n  - openapi/roar-ai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/roar-ai-com/authentication/roar-ai-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Platform
- Cloud
- Hosting
- Models
---

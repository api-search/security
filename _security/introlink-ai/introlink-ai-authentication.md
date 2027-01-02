---
anonymous_access: false
api_key_in: []
api_specs:
- filename: introlink-ai-asks-api-openapi.yml
  format: yaml
  label: IntroLink Asks API
  slug: introlink-ai-asks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-asks-api-openapi.yml
- filename: introlink-ai-campaigns-api-openapi.yml
  format: yaml
  label: IntroLink Campaigns API
  slug: introlink-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-campaigns-api-openapi.yml
- filename: introlink-ai-companies-api-openapi.yml
  format: yaml
  label: IntroLink Companies API
  slug: introlink-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-companies-api-openapi.yml
- filename: introlink-ai-connectors-api-openapi.yml
  format: yaml
  label: IntroLink Connectors API
  slug: introlink-ai-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-connectors-api-openapi.yml
- filename: introlink-ai-graphs-api-openapi.yml
  format: yaml
  label: IntroLink Graphs API
  slug: introlink-ai-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-graphs-api-openapi.yml
- filename: introlink-ai-import-api-openapi.yml
  format: yaml
  label: IntroLink Import API
  slug: introlink-ai-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-import-api-openapi.yml
- filename: introlink-ai-lists-api-openapi.yml
  format: yaml
  label: IntroLink Lists API
  slug: introlink-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-lists-api-openapi.yml
- filename: introlink-ai-people-api-openapi.yml
  format: yaml
  label: IntroLink People API
  slug: introlink-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-people-api-openapi.yml
- filename: introlink-ai-reach-api-openapi.yml
  format: yaml
  label: IntroLink Reach API
  slug: introlink-ai-reach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-reach-api-openapi.yml
- filename: introlink-ai-relationships-api-openapi.yml
  format: yaml
  label: IntroLink Relationships API
  slug: introlink-ai-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-relationships-api-openapi.yml
- filename: introlink-ai-signals-api-openapi.yml
  format: yaml
  label: IntroLink Signals API
  slug: introlink-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-signals-api-openapi.yml
- filename: introlink-ai-targets-api-openapi.yml
  format: yaml
  label: IntroLink Targets API
  slug: introlink-ai-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-targets-api-openapi.yml
- filename: introlink-ai-usage-api-openapi.yml
  format: yaml
  label: IntroLink Usage API
  slug: introlink-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-usage-api-openapi.yml
- filename: introlink-ai-webhooks-api-openapi.yml
  format: yaml
  label: IntroLink Webhooks API
  slug: introlink-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/introlink-ai/openapi/introlink-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: IntroLink Authentication
name_suffix: Authentication
oauth_flows: []
overview: IntroLink secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: IntroLink
provider_slug: introlink-ai
scheme_count: 1
schemes:
- description: 'An API key from IntroLink, under Settings, API: `il_live_` and 32 characters. Only workspace owners and admins make keys. A key reads the network as the person who made it.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/introlink-ai-openapi.json
  type: http
slug: introlink-ai-authentication
source_filename: introlink-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/introlink-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key from IntroLink, under Settings, API: `il_live_` and 32 characters.\n    Only workspace owners and admins make keys. A key reads the network as the person who made\n    it.'\n  sources:\n  - openapi/introlink-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/introlink-ai/authentication/introlink-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Warm Introductions
- AI Assistant
- Sales Enablement
- Networking
---

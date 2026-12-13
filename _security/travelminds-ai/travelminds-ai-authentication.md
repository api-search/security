---
anonymous_access: false
api_key_in: []
api_specs:
- filename: travelminds-ai-account-api-openapi.yml
  format: yaml
  label: TravelMindsAI Account API
  slug: travelminds-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-account-api-openapi.yml
- filename: travelminds-ai-agent-api-openapi.yml
  format: yaml
  label: TravelMindsAI Agent API
  slug: travelminds-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-agent-api-openapi.yml
- filename: travelminds-ai-auth-api-openapi.yml
  format: yaml
  label: TravelMindsAI Auth API
  slug: travelminds-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-auth-api-openapi.yml
- filename: travelminds-ai-billing-api-openapi.yml
  format: yaml
  label: TravelMindsAI Billing API
  slug: travelminds-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-billing-api-openapi.yml
- filename: travelminds-ai-data-api-openapi.yml
  format: yaml
  label: TravelMindsAI Data API
  slug: travelminds-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-data-api-openapi.yml
- filename: travelminds-ai-freshness-api-openapi.yml
  format: yaml
  label: TravelMindsAI Freshness API
  slug: travelminds-ai-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-freshness-api-openapi.yml
- filename: travelminds-ai-public-api-openapi.yml
  format: yaml
  label: TravelMindsAI Public API
  slug: travelminds-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-public-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TravelMindsAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TravelMindsAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TravelMindsAI
provider_slug: travelminds-ai
scheme_count: 1
schemes:
- bearerFormat: tmai_live_…
  description: Your TravelMindsAI API key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/travelminds-ai-openapi.json
  type: http
slug: travelminds-ai-authentication
source_filename: travelminds-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/travelminds-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: tmai_live_…\n  description: Your TravelMindsAI API key.\n  sources:\n  - openapi/travelminds-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/travelminds-ai/authentication/travelminds-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Travel
- Data
- JSON
- Travel Data
---

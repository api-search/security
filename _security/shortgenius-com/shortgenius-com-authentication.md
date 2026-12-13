---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shortgenius-com-audio-api-openapi.yml
  format: yaml
  label: ShortGenius Audio API
  slug: shortgenius-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-audio-api-openapi.yml
- filename: shortgenius-com-connections-api-openapi.yml
  format: yaml
  label: ShortGenius Connections API
  slug: shortgenius-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-connections-api-openapi.yml
- filename: shortgenius-com-credits-api-openapi.yml
  format: yaml
  label: ShortGenius Credits API
  slug: shortgenius-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-credits-api-openapi.yml
- filename: shortgenius-com-health-api-openapi.yml
  format: yaml
  label: ShortGenius Health API
  slug: shortgenius-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-health-api-openapi.yml
- filename: shortgenius-com-images-api-openapi.yml
  format: yaml
  label: ShortGenius Images API
  slug: shortgenius-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-images-api-openapi.yml
- filename: shortgenius-com-music-api-openapi.yml
  format: yaml
  label: ShortGenius Music API
  slug: shortgenius-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-music-api-openapi.yml
- filename: shortgenius-com-series-api-openapi.yml
  format: yaml
  label: ShortGenius Series API
  slug: shortgenius-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-series-api-openapi.yml
- filename: shortgenius-com-videos-api-openapi.yml
  format: yaml
  label: ShortGenius Videos API
  slug: shortgenius-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-videos-api-openapi.yml
- filename: shortgenius-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: ShortGenius Webhook Endpoints API
  slug: shortgenius-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-webhook-endpoints-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ShortGenius Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShortGenius secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ShortGenius
provider_slug: shortgenius-com
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Your ShortGenius API token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/shortgenius-com-openapi.yaml
  type: http
slug: shortgenius-com-authentication
source_filename: shortgenius-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shortgenius-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Your ShortGenius API token\n  sources:\n  - openapi/shortgenius-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/shortgenius-com/authentication/shortgenius-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Video
- Advertising
- Social Media
- Automation
---

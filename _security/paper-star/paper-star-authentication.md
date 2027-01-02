---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paper-star-artifacts-api-openapi.yml
  format: yaml
  label: Paper Star Artifacts API
  slug: paper-star-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-artifacts-api-openapi.yml
- filename: paper-star-ashby-api-openapi.yml
  format: yaml
  label: Paper Star Ashby API
  slug: paper-star-ashby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-ashby-api-openapi.yml
- filename: paper-star-calendar-api-openapi.yml
  format: yaml
  label: Paper Star Calendar API
  slug: paper-star-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-calendar-api-openapi.yml
- filename: paper-star-desktop-integrations-api-openapi.yml
  format: yaml
  label: Paper Star Desktop Integrations API
  slug: paper-star-desktop-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-desktop-integrations-api-openapi.yml
- filename: paper-star-desktop-release-control-api-openapi.yml
  format: yaml
  label: Paper Star Desktop Release Control API
  slug: paper-star-desktop-release-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-desktop-release-control-api-openapi.yml
- filename: paper-star-feedback-api-openapi.yml
  format: yaml
  label: Paper Star Feedback API
  slug: paper-star-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-feedback-api-openapi.yml
- filename: paper-star-flags-api-openapi.yml
  format: yaml
  label: Paper Star Flags API
  slug: paper-star-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-flags-api-openapi.yml
- filename: paper-star-ghost-api-openapi.yml
  format: yaml
  label: Paper Star Ghost API
  slug: paper-star-ghost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-ghost-api-openapi.yml
- filename: paper-star-granola-api-openapi.yml
  format: yaml
  label: Paper Star Granola API
  slug: paper-star-granola-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-granola-api-openapi.yml
- filename: paper-star-llm-api-openapi.yml
  format: yaml
  label: Paper Star Llm API
  slug: paper-star-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-llm-api-openapi.yml
- filename: paper-star-mobile-api-openapi.yml
  format: yaml
  label: Paper Star Mobile API
  slug: paper-star-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-mobile-api-openapi.yml
- filename: paper-star-public-api-api-openapi.yml
  format: yaml
  label: Paper Star Public API
  slug: paper-star-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-public-api-api-openapi.yml
- filename: paper-star-realtime-api-openapi.yml
  format: yaml
  label: Paper Star Realtime API
  slug: paper-star-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-realtime-api-openapi.yml
- filename: paper-star-screen-recordings-api-openapi.yml
  format: yaml
  label: Paper Star Screen Recordings API
  slug: paper-star-screen-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-screen-recordings-api-openapi.yml
- filename: paper-star-stt-api-openapi.yml
  format: yaml
  label: Paper Star Stt API
  slug: paper-star-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-stt-api-openapi.yml
- filename: paper-star-subscription-api-openapi.yml
  format: yaml
  label: Paper Star Subscription API
  slug: paper-star-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-subscription-api-openapi.yml
- filename: paper-star-sync-api-openapi.yml
  format: yaml
  label: Paper Star Sync API
  slug: paper-star-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-sync-api-openapi.yml
- filename: paper-star-tts-api-openapi.yml
  format: yaml
  label: Paper Star Tts API
  slug: paper-star-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-tts-api-openapi.yml
- filename: paper-star-workflows-api-openapi.yml
  format: yaml
  label: Paper Star Workflows API
  slug: paper-star-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Paper Star Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paper Star secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Paper Star
provider_slug: paper-star
scheme_count: 1
schemes:
- description: 'An Echo API key from api_key_create, sent as `Authorization: Bearer echo_sk_...`'
  name: api_key_auth
  scheme: bearer
  sources:
  - openapi/paper-star-openapi.yml
  type: http
slug: paper-star-authentication
source_filename: paper-star-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/paper-star-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: api_key_auth\n  type: http\n  scheme: bearer\n  description: 'An Echo API key from api_key_create, sent as `Authorization: Bearer echo_sk_...`'\n  sources:\n  - openapi/paper-star-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/paper-star/authentication/paper-star-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Meetings
- Transcription
- Speech-to-Text
- AI Agents
- MCP
- Note Taking
- Voice AI
---

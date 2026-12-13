---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: argil-assets-api-openapi.yml
  format: yaml
  label: Argil Assets API
  slug: argil-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-assets-api-openapi.yml
- filename: argil-avatars-api-openapi.yml
  format: yaml
  label: Argil Avatars API
  slug: argil-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-avatars-api-openapi.yml
- filename: argil-videos-api-openapi.yml
  format: yaml
  label: Argil Videos API
  slug: argil-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-videos-api-openapi.yml
- filename: argil-voices-api-openapi.yml
  format: yaml
  label: Argil Voices API
  slug: argil-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-voices-api-openapi.yml
- filename: argil-webhooks-api-openapi.yml
  format: yaml
  label: Argil Webhooks API
  slug: argil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhooks-api-openapi.yml
- filename: argil-account-api-openapi.yml
  format: yaml
  label: Argil Account API
  slug: argil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-account-api-openapi.yml
- filename: argil-apps-api-openapi.yml
  format: yaml
  label: Argil Apps API
  slug: argil-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-apps-api-openapi.yml
- filename: argil-conversations-api-openapi.yml
  format: yaml
  label: Argil Conversations API
  slug: argil-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-conversations-api-openapi.yml
- filename: argil-elements-api-openapi.yml
  format: yaml
  label: Argil Elements API
  slug: argil-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-elements-api-openapi.yml
- filename: argil-generations-api-openapi.yml
  format: yaml
  label: Argil Generations API
  slug: argil-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-generations-api-openapi.yml
- filename: argil-models-api-openapi.yml
  format: yaml
  label: Argil Models API
  slug: argil-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-models-api-openapi.yml
- filename: argil-responses-api-openapi.yml
  format: yaml
  label: Argil Responses API
  slug: argil-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-responses-api-openapi.yml
- filename: argil-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Argil Webhook endpoints API
  slug: argil-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-endpoints-api-openapi.yml
- filename: argil-webhook-events-api-openapi.yml
  format: yaml
  label: Argil Webhook events API
  slug: argil-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-events-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Argil Authentication
name_suffix: Authentication
oauth_flows: []
overview: Argil secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Argil
provider_slug: argil
scheme_count: 1
schemes:
- description: API key issued in the Argil dashboard.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/argil-openapi.yml
  type: apiKey
slug: argil-authentication
source_filename: argil-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/argil-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key issued in the Argil dashboard.\n  sources:\n  - openapi/argil-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/argil/authentication/argil-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Video Generation
- Avatars
- Voice Cloning
- Content Automation
---

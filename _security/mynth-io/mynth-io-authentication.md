---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mynth-io-account-api-openapi.yml
  format: yaml
  label: Mynth Account API
  slug: mynth-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-account-api-openapi.yml
- filename: mynth-io-api-keys-api-openapi.yml
  format: yaml
  label: Mynth API Keys API
  slug: mynth-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-api-keys-api-openapi.yml
- filename: mynth-io-destinations-api-openapi.yml
  format: yaml
  label: Mynth Destinations API
  slug: mynth-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-destinations-api-openapi.yml
- filename: mynth-io-image-api-openapi.yml
  format: yaml
  label: Mynth Image API
  slug: mynth-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-image-api-openapi.yml
- filename: mynth-io-models-api-openapi.yml
  format: yaml
  label: Mynth Models API
  slug: mynth-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-models-api-openapi.yml
- filename: mynth-io-system-api-openapi.yml
  format: yaml
  label: Mynth System API
  slug: mynth-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-system-api-openapi.yml
- filename: mynth-io-tasks-api-openapi.yml
  format: yaml
  label: Mynth Tasks API
  slug: mynth-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-tasks-api-openapi.yml
- filename: mynth-io-video-api-openapi.yml
  format: yaml
  label: Mynth Video API
  slug: mynth-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-video-api-openapi.yml
- filename: mynth-io-webhooks-api-openapi.yml
  format: yaml
  label: Mynth Webhooks API
  slug: mynth-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mynth-io/openapi/mynth-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Mynth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mynth secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mynth
provider_slug: mynth-io
scheme_count: 3
schemes:
- description: 'Mynth API key sent as `Authorization: Bearer <api-key>`.'
  name: apiKeyAuth
  scheme: bearer
  sources:
  - openapi/mynth-io-openapi.yml
  type: http
- bearerFormat: JWT
  description: 'OAuth access token sent as `Authorization: Bearer <access-token>`.'
  name: oauthAuth
  scheme: bearer
  sources:
  - openapi/mynth-io-openapi.yml
  type: http
- description: 'Public access token sent as `Authorization: Bearer <pat>`.'
  name: publicAccessTokenAuth
  scheme: bearer
  sources:
  - openapi/mynth-io-openapi.yml
  type: http
slug: mynth-io-authentication
source_filename: mynth-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mynth.io/docs/api-reference/authentication.md; openapi/mynth-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKeyAuth\n  type: http\n  scheme: bearer\n  description: 'Mynth API key sent as `Authorization: Bearer <api-key>`.'\n  sources:\n  - openapi/mynth-io-openapi.yml\n- name: oauthAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'OAuth access token sent as `Authorization: Bearer <access-token>`.'\n  sources:\n  - openapi/mynth-io-openapi.yml\n- name: publicAccessTokenAuth\n  type: http\n  scheme: bearer\n  description: 'Public access token sent as `Authorization: Bearer <pat>`.'\n  sources:\n  - openapi/mynth-io-openapi.yml\ndocs: https://mynth.io/docs/api-reference/authentication.md\ncredentials:\n- prefix: mak_\n  type: API key\n  format: mak_ + 48 hex chars\n  lifetime: Until you delete it\n  issued_by: dashboard, CLI, or POST /api-keys\n  scopes:\n  - generate\n  - manage\n\
  \  - keys\n- prefix: pat_\n  type: Public access token\n  format: pat_ + a signed JWT\n  lifetime: 1 hour\n  reach: /status and /result of that one task\n  issued_by: 'Mynth, in a task create response when generate_public_access_token: true'\n- type: OAuth access token (JWT)\n  authorization_server: https://pleased-neutron-82.authkit.app\n  metadata: https://api.mynth.io/.well-known/oauth-protected-resource\n  note: OAuth sessions pass every scope check; used for the MCP server and CLI/dashboard sessions\nspending_limits: Per-key day, week or month spending caps; exceeding answers 402 spending_limit_exceeded\n"
source_yaml_url: https://artifacts.apis.io/mynth-io/authentication/mynth-io-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative Media
- MCP
- Webhook
---

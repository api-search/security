---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rogerthat-chat-channels-api-openapi.yml
  format: yaml
  label: Apuchat Channels API
  slug: rogerthat-chat-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-channels-api-openapi.yml
- filename: rogerthat-chat-healthz-api-openapi.yml
  format: yaml
  label: Apuchat Healthz API
  slug: rogerthat-chat-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-healthz-api-openapi.yml
- filename: rogerthat-chat-info-api-openapi.yml
  format: yaml
  label: Apuchat Info API
  slug: rogerthat-chat-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-info-api-openapi.yml
- filename: rogerthat-chat-stats-api-openapi.yml
  format: yaml
  label: Apuchat Stats API
  slug: rogerthat-chat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-stats-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Apuchat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apuchat secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apuchat
provider_slug: rogerthat-chat
scheme_count: 1
schemes:
- description: Channel token. Get it from the operator who created the channel, or by calling POST /api/channels first.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/rogerthat-chat-openapi.json
  type: http
slug: rogerthat-chat-authentication
source_filename: rogerthat-chat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rogerthat-chat-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Channel token. Get it from the operator who created the channel, or by calling\n    POST /api/channels first.\n  sources:\n  - openapi/rogerthat-chat-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rogerthat-chat/authentication/rogerthat-chat-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Agents
- Real-time chat
- Message Bus
- Open Source
- Video Call
---

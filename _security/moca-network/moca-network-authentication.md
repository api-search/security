---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: moca-network-agent-checkout-api-openapi.yml
  format: yaml
  label: Moca Network Agent checkout API
  slug: moca-network-agent-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-checkout-api-openapi.yml
- filename: moca-network-agent-keys-api-openapi.yml
  format: yaml
  label: Moca Network Agent keys API
  slug: moca-network-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-keys-api-openapi.yml
- filename: moca-network-agent-session-api-openapi.yml
  format: yaml
  label: Moca Network Agent session API
  slug: moca-network-agent-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-agent-session-api-openapi.yml
- filename: moca-network-credentials-api-openapi.yml
  format: yaml
  label: Moca Network Credentials API
  slug: moca-network-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moca-network/openapi/moca-network-credentials-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Moca Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Moca Network secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Moca Network
provider_slug: moca-network
scheme_count: 3
schemes:
- description: 'The holder''s AIR Kit partner access token, from `airService.getAccessToken()`.

    Send it with `x-partner-id`.'
  in: header
  name: PartnerSession
  parameter: x-partner-access-token
  sources:
  - openapi/moca-network-agent-openapi.json
  type: apiKey
- description: 'JWT signed with your partner login key (the same key used for the AIR Kit

    login `partnerJwt`). Its `partnerId` must match `x-partner-id` and the

    AIR Kit session. Omit `email` unless it is this holder''s. Body `partnerJwt`

    is accepted as a fallback.'
  in: header
  name: PartnerLoginJwt
  parameter: x-partner-jwt
  sources:
  - openapi/moca-network-agent-openapi.json
  type: apiKey
- bearerFormat: JWT
  description: Agent JWT from `POST /v2/auth/agent/session`.
  name: AgentBearer
  scheme: bearer
  sources:
  - openapi/moca-network-agent-openapi.json
  type: http
slug: moca-network-authentication
source_filename: moca-network-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/moca-network-agent-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: PartnerSession\n  type: apiKey\n  in: header\n  parameter: x-partner-access-token\n  description: |-\n    The holder's AIR Kit partner access token, from `airService.getAccessToken()`.\n    Send it with `x-partner-id`.\n  sources:\n  - openapi/moca-network-agent-openapi.json\n- name: PartnerLoginJwt\n  type: apiKey\n  in: header\n  parameter: x-partner-jwt\n  description: |-\n    JWT signed with your partner login key (the same key used for the AIR Kit\n    login `partnerJwt`). Its `partnerId` must match `x-partner-id` and the\n    AIR Kit session. Omit `email` unless it is this holder's. Body `partnerJwt`\n    is accepted as a fallback.\n  sources:\n  - openapi/moca-network-agent-openapi.json\n- name: AgentBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Agent JWT from `POST\
  \ /v2/auth/agent/session`.\n  sources:\n  - openapi/moca-network-agent-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/moca-network/authentication/moca-network-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Identity
- Blockchain
- Web3
- Privacy
---

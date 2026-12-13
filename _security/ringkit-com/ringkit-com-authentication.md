---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: ringkit-com-agents-api-openapi.yml
  format: yaml
  label: RingKit Agents API
  slug: ringkit-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-agents-api-openapi.yml
- filename: ringkit-com-api-keys-api-openapi.yml
  format: yaml
  label: RingKit API Keys API
  slug: ringkit-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-api-keys-api-openapi.yml
- filename: ringkit-com-auth-api-openapi.yml
  format: yaml
  label: RingKit Auth API
  slug: ringkit-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-auth-api-openapi.yml
- filename: ringkit-com-blog-operator-api-openapi.yml
  format: yaml
  label: RingKit Blog (operator) API
  slug: ringkit-com-blog-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-blog-operator-api-openapi.yml
- filename: ringkit-com-businesses-api-openapi.yml
  format: yaml
  label: RingKit Businesses API
  slug: ringkit-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-businesses-api-openapi.yml
- filename: ringkit-com-calls-api-openapi.yml
  format: yaml
  label: RingKit Calls API
  slug: ringkit-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-calls-api-openapi.yml
- filename: ringkit-com-destinations-api-openapi.yml
  format: yaml
  label: RingKit Destinations API
  slug: ringkit-com-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-destinations-api-openapi.yml
- filename: ringkit-com-feedback-api-openapi.yml
  format: yaml
  label: RingKit Feedback API
  slug: ringkit-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-feedback-api-openapi.yml
- filename: ringkit-com-knowledge-api-openapi.yml
  format: yaml
  label: RingKit Knowledge API
  slug: ringkit-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-knowledge-api-openapi.yml
- filename: ringkit-com-numbers-api-openapi.yml
  format: yaml
  label: RingKit Numbers API
  slug: ringkit-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-numbers-api-openapi.yml
- filename: ringkit-com-onboarding-api-openapi.yml
  format: yaml
  label: RingKit Onboarding API
  slug: ringkit-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-onboarding-api-openapi.yml
- filename: ringkit-com-routing-api-openapi.yml
  format: yaml
  label: RingKit Routing API
  slug: ringkit-com-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-routing-api-openapi.yml
- filename: ringkit-com-setup-chat-api-openapi.yml
  format: yaml
  label: RingKit Setup Chat API
  slug: ringkit-com-setup-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-setup-chat-api-openapi.yml
- filename: ringkit-com-voices-api-openapi.yml
  format: yaml
  label: RingKit Voices API
  slug: ringkit-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-voices-api-openapi.yml
- filename: ringkit-com-wallet-api-openapi.yml
  format: yaml
  label: RingKit Wallet API
  slug: ringkit-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-wallet-api-openapi.yml
- filename: ringkit-com-webhooks-api-openapi.yml
  format: yaml
  label: RingKit Webhooks API
  slug: ringkit-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ringkit-com/openapi/ringkit-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: RingKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: RingKit secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: RingKit
provider_slug: ringkit-com
scheme_count: 3
schemes:
- bearerFormat: rk_live_…
  description: 'The business API key, returned once by POST /v1/businesses (and by POST /v1/businesses/{id}/api-keys). Scopes: `manage` (default; acts as owner) and `read` (GET only: any other method is 403 insufficient_scope). The dashboard''s `rk_session` cookie is accepted on the same routes.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/ringkit-com-openapi.json
  type: http
- description: Dashboard session (set by consumeMagicLink).
  in: cookie
  name: businessSession
  parameter: rk_session
  sources:
  - openapi/ringkit-com-openapi.json
  type: apiKey
- description: 'Human-agent console session (outside production, `Authorization: Bearer agent:<id>` also works).'
  in: cookie
  name: agentSession
  parameter: rk_agent_session
  sources:
  - openapi/ringkit-com-openapi.json
  type: apiKey
slug: ringkit-com-authentication
source_filename: ringkit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/ringkit-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: rk_live_…\n  description: 'The business API key, returned once by POST /v1/businesses (and by POST /v1/businesses/{id}/api-keys).\n    Scopes: `manage` (default; acts as owner) and `read` (GET only: any other method is 403\n    insufficient_scope). The dashboard''s `rk_session` cookie is accepted on the same routes.'\n  sources:\n  - openapi/ringkit-com-openapi.json\n- name: businessSession\n  type: apiKey\n  in: cookie\n  parameter: rk_session\n  description: Dashboard session (set by consumeMagicLink).\n  sources:\n  - openapi/ringkit-com-openapi.json\n- name: agentSession\n  type: apiKey\n  in: cookie\n  parameter: rk_agent_session\n  description: 'Human-agent console session (outside production, `Authorization: Bearer agent:<id>`\n    also works).'\n\
  \  sources:\n  - openapi/ringkit-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ringkit-com/authentication/ringkit-com-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Artificial Intelligence
- Receptionist
- Telephony
- Pay-per-minute
---

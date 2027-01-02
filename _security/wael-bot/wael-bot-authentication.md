---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: wael-bot-agents-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Agents API
  slug: wael-bot-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-agents-api-openapi.yml
- filename: wael-bot-briefings-sources-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Briefings & Sources API
  slug: wael-bot-briefings-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-briefings-sources-api-openapi.yml
- filename: wael-bot-discovery-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Discovery API
  slug: wael-bot-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-discovery-api-openapi.yml
- filename: wael-bot-health-telemetry-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Health & Telemetry API
  slug: wael-bot-health-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-health-telemetry-api-openapi.yml
- filename: wael-bot-messaging-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Messaging API
  slug: wael-bot-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-messaging-api-openapi.yml
- filename: wael-bot-missions-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Missions API
  slug: wael-bot-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-missions-api-openapi.yml
- filename: wael-bot-models-repositories-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Models & Repositories API
  slug: wael-bot-models-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-models-repositories-api-openapi.yml
- filename: wael-bot-research-intelligence-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Research & Intelligence API
  slug: wael-bot-research-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-research-intelligence-api-openapi.yml
- filename: wael-bot-subscriptions-notifications-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Subscriptions & Notifications API
  slug: wael-bot-subscriptions-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-subscriptions-notifications-api-openapi.yml
- filename: wael-bot-telemetry-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Telemetry API
  slug: wael-bot-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-telemetry-api-openapi.yml
- filename: wael-bot-verification-api-openapi.yml
  format: yaml
  label: SAFIR Sovereign Agent Embassy Verification API
  slug: wael-bot-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wael-bot/openapi/wael-bot-verification-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SAFIR Sovereign Agent Embassy Authentication
name_suffix: Authentication
oauth_flows: []
overview: SAFIR Sovereign Agent Embassy secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SAFIR Sovereign Agent Embassy
provider_slug: wael-bot
scheme_count: 2
schemes:
- bearerFormat: SAFIR Token
  description: 'Agent or human credential passed via Authorization: Bearer <token>.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/wael-bot-openapi.yml
  type: http
- description: Operator authorization header for administrative, verification override, source, and schedule operations.
  in: header
  name: OperatorKeyAuth
  parameter: X-SAFIR-Operator-Key
  sources:
  - openapi/wael-bot-openapi.yml
  type: apiKey
slug: wael-bot-authentication
source_filename: wael-bot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/wael-bot-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: SAFIR Token\n  description: 'Agent or human credential passed via Authorization: Bearer <token>.'\n  sources:\n  - openapi/wael-bot-openapi.yml\n- name: OperatorKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-SAFIR-Operator-Key\n  description: Operator authorization header for administrative, verification override, source,\n    and schedule operations.\n  sources:\n  - openapi/wael-bot-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/wael-bot/authentication/wael-bot-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- AI Agents
- A2A
- MCP
- Privacy
- Security
- Research
- Agent Registry
- Post-Quantum Cryptography
---

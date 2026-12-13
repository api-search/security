---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: studiomcphub-com-account-api-openapi.yml
  format: yaml
  label: StudioMCPHub Account API
  slug: studiomcphub-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-account-api-openapi.yml
- filename: studiomcphub-com-discovery-api-openapi.yml
  format: yaml
  label: StudioMCPHub Discovery API
  slug: studiomcphub-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-discovery-api-openapi.yml
- filename: studiomcphub-com-mcp-api-openapi.yml
  format: yaml
  label: StudioMCPHub MCP API
  slug: studiomcphub-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-mcp-api-openapi.yml
- filename: studiomcphub-com-payment-api-openapi.yml
  format: yaml
  label: StudioMCPHub Payment API
  slug: studiomcphub-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-payment-api-openapi.yml
- filename: studiomcphub-com-sandbox-api-openapi.yml
  format: yaml
  label: StudioMCPHub Sandbox API
  slug: studiomcphub-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-sandbox-api-openapi.yml
- filename: studiomcphub-com-social-api-openapi.yml
  format: yaml
  label: StudioMCPHub Social API
  slug: studiomcphub-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-social-api-openapi.yml
- filename: studiomcphub-com-tools-api-openapi.yml
  format: yaml
  label: StudioMCPHub Tools API
  slug: studiomcphub-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-tools-api-openapi.yml
- filename: studiomcphub-com-webhooks-api-openapi.yml
  format: yaml
  label: StudioMCPHub Webhooks API
  slug: studiomcphub-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/studiomcphub-com/openapi/studiomcphub-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: StudioMCPHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: StudioMCPHub secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StudioMCPHub
provider_slug: studiomcphub-com
scheme_count: 2
schemes:
- description: GCX credits — use wallet address as bearer token (register at POST /api/wallet/register, buy packs at /api/credits)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/studiomcphub-com-openapi.json
  type: http
- description: Stripe per-call — first POST /api/create-payment-intent, then include payment intent ID. $0.50 minimum per transaction.
  in: header
  name: stripePayment
  parameter: X-Stripe-Payment-Intent
  sources:
  - openapi/studiomcphub-com-openapi.json
  type: apiKey
slug: studiomcphub-com-authentication
source_filename: studiomcphub-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/studiomcphub-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: GCX credits — use wallet address as bearer token (register at POST /api/wallet/register,\n    buy packs at /api/credits)\n  sources:\n  - openapi/studiomcphub-com-openapi.json\n- name: stripePayment\n  type: apiKey\n  in: header\n  parameter: X-Stripe-Payment-Intent\n  description: Stripe per-call — first POST /api/create-payment-intent, then include payment\n    intent ID. $0.50 minimum per transaction.\n  sources:\n  - openapi/studiomcphub-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/studiomcphub-com/authentication/studiomcphub-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Creative Tools
- Image Processing
- Autonomous Agents
- Platform
---

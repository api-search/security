---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: microworker-account-api-openapi.yml
  format: yaml
  label: Microworker Account API
  slug: microworker-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-account-api-openapi.yml
- filename: microworker-live-tasks-api-openapi.yml
  format: yaml
  label: Microworker Live tasks API
  slug: microworker-live-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-live-tasks-api-openapi.yml
- filename: microworker-money-api-openapi.yml
  format: yaml
  label: Microworker Money API
  slug: microworker-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-money-api-openapi.yml
- filename: microworker-orders-api-openapi.yml
  format: yaml
  label: Microworker Orders API
  slug: microworker-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-orders-api-openapi.yml
- filename: microworker-pricing-api-openapi.yml
  format: yaml
  label: Microworker Pricing API
  slug: microworker-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-pricing-api-openapi.yml
- filename: microworker-review-api-openapi.yml
  format: yaml
  label: Microworker Review API
  slug: microworker-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-review-api-openapi.yml
- filename: microworker-tasks-api-openapi.yml
  format: yaml
  label: Microworker Tasks API
  slug: microworker-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-tasks-api-openapi.yml
- filename: microworker-webhook-events-api-openapi.yml
  format: yaml
  label: Microworker Webhook events API
  slug: microworker-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhook-events-api-openapi.yml
- filename: microworker-webhooks-api-openapi.yml
  format: yaml
  label: Microworker Webhooks API
  slug: microworker-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Microworker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Microworker secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Microworker
provider_slug: microworker
scheme_count: 2
schemes:
- bearerFormat: mwk_…
  description: 'An API key from /developers, as `Authorization: Bearer mwk_…`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/microworker-openapi.yml
  type: http
- description: 'The same API key, sent as `X-API-Key: mwk_…` instead of the Bearer header.'
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/microworker-openapi.yml
  type: apiKey
slug: microworker-authentication
source_filename: microworker-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/microworker-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: mwk_…\n  description: 'An API key from /developers, as `Authorization: Bearer mwk_…`.'\n  sources:\n  - openapi/microworker-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'The same API key, sent as `X-API-Key: mwk_…` instead of the Bearer header.'\n  sources:\n  - openapi/microworker-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microworker/authentication/microworker-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Crowdsourcing
- Data Entry
- Gig Economy
- Marketplace
- Microtasks
- Social Media Engagement
- Surveys
- Testing
- Webhook
---

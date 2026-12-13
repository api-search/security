---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: wavehouse-cloud-api-keys-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud API Keys API
  slug: wavehouse-cloud-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-api-keys-api-openapi.yml
- filename: wavehouse-cloud-auth-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Auth API
  slug: wavehouse-cloud-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-auth-api-openapi.yml
- filename: wavehouse-cloud-billing-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Billing API
  slug: wavehouse-cloud-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-billing-api-openapi.yml
- filename: wavehouse-cloud-engine-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Engine API
  slug: wavehouse-cloud-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-engine-api-openapi.yml
- filename: wavehouse-cloud-exports-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Exports API
  slug: wavehouse-cloud-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-exports-api-openapi.yml
- filename: wavehouse-cloud-imports-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Imports API
  slug: wavehouse-cloud-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-imports-api-openapi.yml
- filename: wavehouse-cloud-invites-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Invites API
  slug: wavehouse-cloud-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-invites-api-openapi.yml
- filename: wavehouse-cloud-me-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Me API
  slug: wavehouse-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-me-api-openapi.yml
- filename: wavehouse-cloud-members-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Members API
  slug: wavehouse-cloud-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-members-api-openapi.yml
- filename: wavehouse-cloud-orgs-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Orgs API
  slug: wavehouse-cloud-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-orgs-api-openapi.yml
- filename: wavehouse-cloud-plans-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Plans API
  slug: wavehouse-cloud-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-plans-api-openapi.yml
- filename: wavehouse-cloud-projects-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Projects API
  slug: wavehouse-cloud-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-projects-api-openapi.yml
- filename: wavehouse-cloud-public-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Public API
  slug: wavehouse-cloud-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-public-api-openapi.yml
- filename: wavehouse-cloud-settings-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Settings API
  slug: wavehouse-cloud-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-settings-api-openapi.yml
- filename: wavehouse-cloud-telemetry-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Telemetry API
  slug: wavehouse-cloud-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-telemetry-api-openapi.yml
- filename: wavehouse-cloud-tickets-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Tickets API
  slug: wavehouse-cloud-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-tickets-api-openapi.yml
- filename: wavehouse-cloud-transfers-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Transfers API
  slug: wavehouse-cloud-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-transfers-api-openapi.yml
- filename: wavehouse-cloud-udp-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Udp API
  slug: wavehouse-cloud-udp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-udp-api-openapi.yml
- filename: wavehouse-cloud-webhooks-api-openapi.yml
  format: yaml
  label: WaveHouse Cloud Webhooks API
  slug: wavehouse-cloud-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavehouse-cloud/openapi/wavehouse-cloud-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: WaveHouse Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: WaveHouse Cloud secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: WaveHouse Cloud
provider_slug: wavehouse-cloud
scheme_count: 3
schemes:
- description: 'An API key (project-scoped programmatic access). Alternative to Authorization: Bearer.'
  in: header
  name: api_key
  parameter: X-API-Key
  sources:
  - openapi/openapi.json
  - openapi/wavehouse-cloud-openapi.json
  type: apiKey
- description: Customer browser session cookie, set by the hosted sign-on flow (GET /v1/auth/login → callback). Used by the web console; programmatic clients use an API key or a bearer JWT instead.
  in: cookie
  name: session
  parameter: whc_session
  sources:
  - openapi/openapi.json
  - openapi/wavehouse-cloud-openapi.json
  type: apiKey
- bearerFormat: access token (JWT) or API key
  description: An issued bearer credential (a hosted sign-in access token or an API key). Verified server-side; resolves to the customer's org, role, and (for a key) allowed project scope.
  name: workos_bearer
  scheme: bearer
  sources:
  - openapi/openapi.json
  - openapi/wavehouse-cloud-openapi.json
  type: http
slug: wavehouse-cloud-authentication
source_filename: wavehouse-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/openapi.json, openapi/wavehouse-cloud-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'An API key (project-scoped programmatic access). Alternative to Authorization:\n    Bearer.'\n  sources:\n  - openapi/openapi.json\n  - openapi/wavehouse-cloud-openapi.json\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: whc_session\n  description: Customer browser session cookie, set by the hosted sign-on flow (GET /v1/auth/login\n    → callback). Used by the web console; programmatic clients use an API key or a bearer JWT\n    instead.\n  sources:\n  - openapi/openapi.json\n  - openapi/wavehouse-cloud-openapi.json\n- name: workos_bearer\n  type: http\n  scheme: bearer\n  bearerFormat: access token (JWT) or API key\n  description: An issued bearer credential (a hosted sign-in access\
  \ token or an API key). Verified\n    server-side; resolves to the customer's org, role, and (for a key) allowed project scope.\n  sources:\n  - openapi/openapi.json\n  - openapi/wavehouse-cloud-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wavehouse-cloud/authentication/wavehouse-cloud-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Cloud
- Analytics
- ClickHouse
- Managed Service
- Real-Time
---

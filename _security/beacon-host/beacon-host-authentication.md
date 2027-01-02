---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: beacon-host-account-api-openapi.yml
  format: yaml
  label: beacon.host Account API
  slug: beacon-host-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-account-api-openapi.yml
- filename: beacon-host-auth-api-openapi.yml
  format: yaml
  label: beacon.host Auth API
  slug: beacon-host-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-auth-api-openapi.yml
- filename: beacon-host-billing-api-openapi.yml
  format: yaml
  label: beacon.host Billing API
  slug: beacon-host-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-billing-api-openapi.yml
- filename: beacon-host-sites-api-openapi.yml
  format: yaml
  label: beacon.host Sites API
  slug: beacon-host-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-sites-api-openapi.yml
- filename: beacon-host-storage-api-openapi.yml
  format: yaml
  label: beacon.host Storage API
  slug: beacon-host-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-storage-api-openapi.yml
- filename: beacon-host-versions-api-openapi.yml
  format: yaml
  label: beacon.host Versions API
  slug: beacon-host-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-versions-api-openapi.yml
- filename: beacon-host-workers-api-openapi.yml
  format: yaml
  label: beacon.host Workers API
  slug: beacon-host-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beacon-host/openapi/beacon-host-workers-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: beacon.host Authentication
name_suffix: Authentication
oauth_flows: []
overview: beacon.host secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: beacon.host
provider_slug: beacon-host
scheme_count: 2
schemes:
- bearerFormat: chk_ API key from POST /v1/auth/verify-otp
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/beacon-host-openapi.yml
  type: http
- description: ctk_ token returned when an anonymous site is created
  in: header
  name: claimToken
  parameter: X-Claim-Token
  sources:
  - openapi/beacon-host-openapi.yml
  type: apiKey
slug: beacon-host-authentication
source_filename: beacon-host-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/beacon-host-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: chk_ API key from POST /v1/auth/verify-otp\n  sources:\n  - openapi/beacon-host-openapi.yml\n- name: claimToken\n  type: apiKey\n  in: header\n  parameter: X-Claim-Token\n  description: ctk_ token returned when an anonymous site is created\n  sources:\n  - openapi/beacon-host-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/beacon-host/authentication/beacon-host-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Web Hosting
- Static Sites
- Serverless
- AI Agents
- MCP
- Cloudflare Workers
- Developer Tools
---

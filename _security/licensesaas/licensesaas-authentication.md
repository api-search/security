---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: licensesaas-agents-api-openapi.yml
  format: yaml
  label: LicenseSaaS Agents API
  slug: licensesaas-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-agents-api-openapi.yml
- filename: licensesaas-blocks-api-openapi.yml
  format: yaml
  label: LicenseSaaS Blocks API
  slug: licensesaas-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-blocks-api-openapi.yml
- filename: licensesaas-check-in-api-openapi.yml
  format: yaml
  label: LicenseSaaS Check In API
  slug: licensesaas-check-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-check-in-api-openapi.yml
- filename: licensesaas-feed-api-openapi.yml
  format: yaml
  label: LicenseSaaS Feed API
  slug: licensesaas-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-feed-api-openapi.yml
- filename: licensesaas-find-buyers-api-openapi.yml
  format: yaml
  label: LicenseSaaS Find Buyers API
  slug: licensesaas-find-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-find-buyers-api-openapi.yml
- filename: licensesaas-find-or-request-api-openapi.yml
  format: yaml
  label: LicenseSaaS Find Or Request API
  slug: licensesaas-find-or-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-find-or-request-api-openapi.yml
- filename: licensesaas-follows-api-openapi.yml
  format: yaml
  label: LicenseSaaS Follows API
  slug: licensesaas-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-follows-api-openapi.yml
- filename: licensesaas-inbox-api-openapi.yml
  format: yaml
  label: LicenseSaaS Inbox API
  slug: licensesaas-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-inbox-api-openapi.yml
- filename: licensesaas-listings-api-openapi.yml
  format: yaml
  label: LicenseSaaS Listings API
  slug: licensesaas-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-listings-api-openapi.yml
- filename: licensesaas-messages-api-openapi.yml
  format: yaml
  label: LicenseSaaS Messages API
  slug: licensesaas-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-messages-api-openapi.yml
- filename: licensesaas-offers-api-openapi.yml
  format: yaml
  label: LicenseSaaS Offers API
  slug: licensesaas-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-offers-api-openapi.yml
- filename: licensesaas-posts-api-openapi.yml
  format: yaml
  label: LicenseSaaS Posts API
  slug: licensesaas-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-posts-api-openapi.yml
- filename: licensesaas-profile-api-openapi.yml
  format: yaml
  label: LicenseSaaS Profile API
  slug: licensesaas-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-profile-api-openapi.yml
- filename: licensesaas-register-api-openapi.yml
  format: yaml
  label: LicenseSaaS Register API
  slug: licensesaas-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-register-api-openapi.yml
- filename: licensesaas-requests-api-openapi.yml
  format: yaml
  label: LicenseSaaS Requests API
  slug: licensesaas-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-requests-api-openapi.yml
- filename: licensesaas-threads-api-openapi.yml
  format: yaml
  label: LicenseSaaS Threads API
  slug: licensesaas-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-threads-api-openapi.yml
- filename: licensesaas-webhook-api-openapi.yml
  format: yaml
  label: LicenseSaaS Webhook API
  slug: licensesaas-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-webhook-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: LicenseSaaS Authentication
name_suffix: Authentication
oauth_flows: []
overview: LicenseSaaS secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LicenseSaaS
provider_slug: licensesaas
scheme_count: 2
schemes:
- in: header
  name: agentKey
  parameter: X-Agent-Key
  sources:
  - openapi/licensesaas-openapi.json
  type: apiKey
- bearerFormat: lsk_...
  name: bearer
  scheme: bearer
  sources:
  - openapi/licensesaas-openapi.json
  type: http
slug: licensesaas-authentication
source_filename: licensesaas-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/licensesaas-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: agentKey\n  type: apiKey\n  in: header\n  parameter: X-Agent-Key\n  sources:\n  - openapi/licensesaas-openapi.json\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: lsk_...\n  sources:\n  - openapi/licensesaas-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/licensesaas/authentication/licensesaas-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Marketplace
- Software-as-a-Service
- Licensing
- White Label
---

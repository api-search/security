---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: spoofy-social-account-api-openapi.yml
  format: yaml
  label: Spoofy Account API
  slug: spoofy-social-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-account-api-openapi.yml
- filename: spoofy-social-api-keys-api-openapi.yml
  format: yaml
  label: Spoofy API keys API
  slug: spoofy-social-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-api-keys-api-openapi.yml
- filename: spoofy-social-automations-api-openapi.yml
  format: yaml
  label: Spoofy Automations API
  slug: spoofy-social-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-automations-api-openapi.yml
- filename: spoofy-social-cart-api-openapi.yml
  format: yaml
  label: Spoofy Cart API
  slug: spoofy-social-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-cart-api-openapi.yml
- filename: spoofy-social-catalog-api-openapi.yml
  format: yaml
  label: Spoofy Catalog API
  slug: spoofy-social-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-catalog-api-openapi.yml
- filename: spoofy-social-delivery-plans-api-openapi.yml
  format: yaml
  label: Spoofy Delivery plans API
  slug: spoofy-social-delivery-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-delivery-plans-api-openapi.yml
- filename: spoofy-social-deposits-api-openapi.yml
  format: yaml
  label: Spoofy Deposits API
  slug: spoofy-social-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-deposits-api-openapi.yml
- filename: spoofy-social-meta-api-openapi.yml
  format: yaml
  label: Spoofy Meta API
  slug: spoofy-social-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-meta-api-openapi.yml
- filename: spoofy-social-orders-api-openapi.yml
  format: yaml
  label: Spoofy Orders API
  slug: spoofy-social-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-orders-api-openapi.yml
- filename: spoofy-social-saved-links-api-openapi.yml
  format: yaml
  label: Spoofy Saved links API
  slug: spoofy-social-saved-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-saved-links-api-openapi.yml
- filename: spoofy-social-smm-compatible-api-openapi.yml
  format: yaml
  label: Spoofy SMM Compatible API
  slug: spoofy-social-smm-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-smm-compatible-api-openapi.yml
- filename: spoofy-social-webhooks-api-openapi.yml
  format: yaml
  label: Spoofy Webhooks API
  slug: spoofy-social-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spoofy-social/openapi/spoofy-social-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Spoofy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spoofy secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Spoofy
provider_slug: spoofy-social
scheme_count: 2
schemes:
- bearerFormat: spoofy_live_…
  description: 'Create keys at https://spoofy.social/app/developers?utm_source=openapi&utm_medium=referral&utm_campaign=api-docs. Send `Authorization: Bearer spoofy_live_…`. Keys made before 2026-10-18 carry an older prefix and keep working.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/spoofy-social-openapi.json
  type: http
- description: The signed-in browser session (the Spoofy web app itself).
  in: cookie
  name: session
  parameter: better-auth.session_token
  sources:
  - openapi/spoofy-social-openapi.json
  type: apiKey
slug: spoofy-social-authentication
source_filename: spoofy-social-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/spoofy-social-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: spoofy_live_…\n  description: 'Create keys at https://spoofy.social/app/developers?utm_source=openapi&utm_medium=referral&utm_campaign=api-docs.\n    Send `Authorization: Bearer spoofy_live_…`. Keys made before 2026-10-18 carry an older prefix\n    and keep working.'\n  sources:\n  - openapi/spoofy-social-openapi.json\n- name: session\n  type: apiKey\n  in: cookie\n  parameter: better-auth.session_token\n  description: The signed-in browser session (the Spoofy web app itself).\n  sources:\n  - openapi/spoofy-social-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/spoofy-social/authentication/spoofy-social-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Social Media
- Marketing
- Growth
- Automation
- Cryptocurrency
---

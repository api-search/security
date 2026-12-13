---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sendquotenow-com-invoices-api-openapi.yml
  format: yaml
  label: SendQuoteNow Invoices API
  slug: sendquotenow-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-invoices-api-openapi.yml
- filename: sendquotenow-com-quotes-api-openapi.yml
  format: yaml
  label: SendQuoteNow Quotes API
  slug: sendquotenow-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-quotes-api-openapi.yml
- filename: sendquotenow-com-x402-api-openapi.yml
  format: yaml
  label: SendQuoteNow X402 API
  slug: sendquotenow-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendquotenow-com/openapi/sendquotenow-com-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SendQuoteNow Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendQuoteNow secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SendQuoteNow
provider_slug: sendquotenow-com
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/sendquotenow-com-openapi.json
  type: apiKey
- description: 'Same value as ApiKeyAuth, sent as "Authorization: Bearer sqn_live_..." — the form custom AI-agent connectors (Muse, Claude, ChatGPT) typically expect.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/sendquotenow-com-openapi.json
  type: http
slug: sendquotenow-com-authentication
source_filename: sendquotenow-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sendquotenow-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/sendquotenow-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Same value as ApiKeyAuth, sent as \"Authorization: Bearer sqn_live_...\" — the\n    form custom AI-agent connectors (Muse, Claude, ChatGPT) typically expect.'\n  sources:\n  - openapi/sendquotenow-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sendquotenow-com/authentication/sendquotenow-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Quote Generator
- Invoicing
- Contractors
- Service Businesses
- Mobile
- Multi-Currency
---

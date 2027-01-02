---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: ogfetch-dev-account-api-openapi.yml
  format: yaml
  label: ogfetch Account API
  slug: ogfetch-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-account-api-openapi.yml
- filename: ogfetch-dev-checkout-api-openapi.yml
  format: yaml
  label: ogfetch Checkout API
  slug: ogfetch-dev-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-checkout-api-openapi.yml
- filename: ogfetch-dev-fetch-api-openapi.yml
  format: yaml
  label: ogfetch Fetch API
  slug: ogfetch-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-fetch-api-openapi.yml
- filename: ogfetch-dev-pricing-api-openapi.yml
  format: yaml
  label: ogfetch Pricing API
  slug: ogfetch-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-pricing-api-openapi.yml
- filename: ogfetch-dev-signup-api-openapi.yml
  format: yaml
  label: ogfetch Signup API
  slug: ogfetch-dev-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-signup-api-openapi.yml
- filename: ogfetch-dev-top-up-api-openapi.yml
  format: yaml
  label: ogfetch Top Up API
  slug: ogfetch-dev-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ogfetch-dev/openapi/ogfetch-dev-top-up-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ogfetch Authentication
name_suffix: Authentication
oauth_flows: []
overview: ogfetch secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ogfetch
provider_slug: ogfetch-dev
scheme_count: 3
schemes:
- description: API key from /v1/signup or the dashboard.
  example: 'Authorization: Bearer ogf_your_key_here'
  name: bearer
  scheme: bearer
  sources:
  - openapi/ogfetch-dev-openapi.yml
  - https://ogfetch.dev/docs/
  type: http
- in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/ogfetch-dev-openapi.yml
  - https://ogfetch.dev/docs/
  type: apiKey
- in: query
  name: api_key query parameter
  note: Documented in prose only ("You can also pass it as the api_key query parameter."); not declared in the OpenAPI securitySchemes.
  parameter: api_key
  sources:
  - https://ogfetch.dev/docs/
  type: apiKey
slug: ogfetch-dev-authentication
source_filename: ogfetch-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://ogfetch.dev/docs/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://ogfetch.dev/docs/\nsources:\n- https://ogfetch.dev/docs/\n- https://ogfetch.dev/agents/\n- openapi/ogfetch-dev-openapi.yml\ndocs: https://ogfetch.dev/docs/\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\n  key_prefix: ogf_\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key from /v1/signup or the dashboard.\n  example: 'Authorization: Bearer ogf_your_key_here'\n  sources:\n  - openapi/ogfetch-dev-openapi.yml\n  - https://ogfetch.dev/docs/\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/ogfetch-dev-openapi.yml\n  - https://ogfetch.dev/docs/\n- name: api_key query parameter\n  type: apiKey\n  in: query\n  parameter: api_key\n  note: 'Documented in prose only (\"You can also pass it as the api_key query parameter.\"); not declared in the OpenAPI securitySchemes.'\n  sources:\n  - https://ogfetch.dev/docs/\nkey_issuance:\n\
  \  self_serve: true\n  operation: createAccount\n  description: 'One unauthenticated POST /v1/signup returns an API key with 20 free credits; the key is only shown once. Limited to 3 signups per IP per day. No email verification.'\n  source: https://ogfetch.dev/agents/\nmcp_auth: 'The MCP server at https://ogfetch.dev/v1/mcp accepts an Authorization: Bearer header, or can be used without a key and the key passed as the api_key tool argument.'\n"
source_yaml_url: https://artifacts.apis.io/ogfetch-dev/authentication/ogfetch-dev-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- URL Metadata
- Open Graph
- Link Previews
- Web Scraping
- SEO
- AI Agents
- MCP
---

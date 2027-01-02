---
anonymous_access: false
api_key_in: []
api_specs:
- filename: printdash-io-artwork-api-openapi.yml
  format: yaml
  label: Printdash Artwork API
  slug: printdash-io-artwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-artwork-api-openapi.yml
- filename: printdash-io-catalogue-api-openapi.yml
  format: yaml
  label: Printdash Catalogue API
  slug: printdash-io-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-catalogue-api-openapi.yml
- filename: printdash-io-pricing-api-openapi.yml
  format: yaml
  label: Printdash Pricing API
  slug: printdash-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printdash-io/openapi/printdash-io-pricing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Printdash Authentication
name_suffix: Authentication
oauth_flows: []
overview: Printdash secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Printdash
provider_slug: printdash-io
scheme_count: 1
schemes:
- description: An OAuth access token from Printdash's sign-in for AI apps. Discovered from {server}/oauth-protected-resource (RFC 9728); the authorization server supports dynamic client registration and PKCE.
  name: bearer
  scheme: bearer
  sources:
  - openapi/printdash-io-openapi.yml
  type: http
slug: printdash-io-authentication
source_filename: printdash-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://printdash.io/developers; openapi/printdash-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: An OAuth access token from Printdash's sign-in for AI apps. Discovered from {server}/oauth-protected-resource (RFC 9728); the authorization server supports dynamic client registration and PKCE.\n  sources:\n  - openapi/printdash-io-openapi.yml\ndocs: https://printdash.io/developers\noauth:\n  flow: OAuth 2.1 authorization code with PKCE and dynamic client registration, sign-in in the customer browser on printdash.io\n  protected_resource: https://api.printdash.io/functions/v1/mcp/.well-known/oauth-protected-resource\n  authorization_server: https://jdvldatxcowaqwsefnpm.supabase.co/auth/v1\n  bearer_methods:\n  - header\n  note: Public product, price, delivery and artwork-help tools work without signing in; account tools start the sign-in. Connected apps can\
  \ be disconnected under Profile > Security > Connected apps.\n"
source_yaml_url: https://artifacts.apis.io/printdash-io/authentication/printdash-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Printing
- Print on Demand
- E-Commerce
- MCP
- AI Agents
- Pricing
- Australia
---

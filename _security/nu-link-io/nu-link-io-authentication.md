---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nu-link-io-advertisers-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Advertisers API
  slug: nu-link-io-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-advertisers-api-openapi.yml
- filename: nu-link-io-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Brands API
  slug: nu-link-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-brands-api-openapi.yml
- filename: nu-link-io-catalog-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Catalog API
  slug: nu-link-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-catalog-api-openapi.yml
- filename: nu-link-io-channels-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Channels API
  slug: nu-link-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-channels-api-openapi.yml
- filename: nu-link-io-direct-brands-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Direct Brands API
  slug: nu-link-io-direct-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-direct-brands-api-openapi.yml
- filename: nu-link-io-links-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Links API
  slug: nu-link-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-links-api-openapi.yml
- filename: nu-link-io-oauth-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network OAuth API
  slug: nu-link-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-oauth-api-openapi.yml
- filename: nu-link-io-registrations-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Registrations API
  slug: nu-link-io-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-registrations-api-openapi.yml
- filename: nu-link-io-transactions-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network Transactions API
  slug: nu-link-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-transactions-api-openapi.yml
- filename: nu-link-io-well-known-api-openapi.yml
  format: yaml
  label: Nulink Affiliate Network .well Known API
  slug: nu-link-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nu-link-io/openapi/nu-link-io-well-known-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nulink Affiliate Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nulink Affiliate Network secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nulink Affiliate Network
provider_slug: nu-link-io
scheme_count: 1
schemes:
- description: Opaque account API token (`nlt_...`) or OAuth 2.1 access token (`nlo_...`), not a JWT
  name: apiToken
  scheme: bearer
  sources:
  - openapi/nu-link-io-openapi.yml
  type: http
slug: nu-link-io-authentication
source_filename: nu-link-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://nu-link.io/llms-full.txt\nsummary:\n  types:\n  - http\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  description: Opaque account API token (`nlt_...`) or OAuth 2.1 access token (`nlo_...`),\n    not a JWT\n  sources:\n  - openapi/nu-link-io-openapi.yml\ndocs: https://nu-link.io/developers/\nderived_from: openapi/nu-link-io-openapi.yml\noauth:\n  documented: true\n  version: OAuth 2.1\n  flow: authorization_code with PKCE (S256)\n  dynamic_client_registration: RFC 7591 at POST https://api.nu-link.io/oauth/register\n  token_endpoint: https://api.nu-link.io/oauth/token\n  revocation_endpoint: https://api.nu-link.io/oauth/revoke\n  metadata:\n  - https://api.nu-link.io/.well-known/oauth-authorization-server\n  - https://mcp.nu-link.io/.well-known/oauth-protected-resource\n  token_response: '{ \"access_token\": \"nlo_...\", \"token_type\": \"Bearer\", \"expires_in\":\n    3600, \"scope\": \"...\" }'\n  scopes:\
  \ scopes/nu-link-io-scopes.yml\n  note: The OpenAPI models OAuth tokens under an http bearer scheme, not an oauth2\n    securityScheme.\ntoken_notes:\n- Account API tokens (nlt_) are created by an approved publisher at platform.nu-link.io\n  under Account -> API tokens and carry all four scopes.\n- Brand API tokens (nlb_) are issued in the Brand Portal (brands.nu-link.io) under\n  Developers.\n- Registration status tokens (nlr_) are returned by POST /api/v1/registrations and\n  are valid for 7 days.\n- JWTs are not accepted.\n"
source_yaml_url: https://artifacts.apis.io/nu-link-io/authentication/nu-link-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Affiliate Marketing
- Advertising
- Publishers
- Link Tracking
- Commissions
- MCP
- Model Context Protocol
- AI Agents
- eCommerce
---

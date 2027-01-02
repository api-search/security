---
anonymous_access: false
api_key_in: []
api_specs:
- filename: remitly-payouts-openapi-generated.yml
  format: yaml
  label: Remitly Payouts API Payee accounts A Remitly account for each payee. Payees register for API
  slug: payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-payouts-openapi-generated.yml
- filename: remitly-transfers-openapi-generated.yml
  format: yaml
  label: Remitly Transfers API Direct transfers Cross-border sending inside your product. You col API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-transfers-openapi-generated.yml
auth_types: []
description: Authentication uses OAuth2 client‑credentials flow to obtain a short‑lived JWT which is sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Remitly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remitly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Remitly
provider_slug: remitly
scheme_count: 2
schemes:
- evidence: Every call to either API carries a bearer token from the OAuth2 client credentials flow.
  header: Authorization
  how_to_obtain: Exchange the client_id and client_secret for a short‑lived JWT via a POST to the token endpoint with grant_type=client_credentials.
  location: header
  name: Bearer
  token_url: '{host}/oauth/token'
  type: http-bearer
- evidence: Every call to either API carries a bearer token from the OAuth2 client credentials flow.
  flows:
  - client_credentials
  how_to_obtain: At onboarding Remitly issues a client_id and a client_secret for each environment; exchange them for a token as described.
  name: OAuth2 Client Credentials
  token_url: '{host}/oauth/token'
  type: oauth2
slug: remitly-authentication
source_filename: remitly-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.remitly.com/docs/getting-started/
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.remitly.com/docs/getting-started/\nsources:\n- https://developer.remitly.com/docs/getting-started/\n- https://developer.remitly.com/docs/getting-started/\n- https://developer.remitly.com/docs/getting-started/authentication-and-security/\n- https://developer.remitly.com/docs/getting-started/request-signing/\ndescription: Authentication uses OAuth2 client‑credentials flow to obtain a short‑lived JWT which is sent as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every call to either API carries a bearer token from the OAuth2 client credentials flow.\n  location: header\n  header: Authorization\n  token_url: '{host}/oauth/token'\n  how_to_obtain: Exchange the client_id and client_secret for a short‑lived JWT via a POST to the token endpoint with grant_type=client_credentials.\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence:\
  \ Every call to either API carries a bearer token from the OAuth2 client credentials flow.\n  flows:\n  - client_credentials\n  token_url: '{host}/oauth/token'\n  how_to_obtain: At onboarding Remitly issues a client_id and a client_secret for each environment; exchange them for a token as described.\ndocs: https://developer.remitly.com/docs/getting-started/\n"
source_yaml_url: https://artifacts.apis.io/remitly/authentication/remitly-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Money Transfer
- Remittances
- Cross-Border Payments
- Payments
- Financial Services
---

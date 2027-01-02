---
anonymous_access: false
api_key_in: []
api_specs:
- filename: airchn-org-openapi-generated.yml
  format: yaml
  label: ACC Open Platform API
  slug: airchn-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airchn-org/openapi/_ae-authored/airchn-org-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ACC AirSpace Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACC AirSpace declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ACC AirSpace
provider_slug: airchn-org
scheme_count: 2
schemes:
- applies_to:
  - ACD Pay webshop order APIs
  - ACD Transfer remittance operations
  description: After enabling your webshop, you receive a public key (pk_) and secret key (sk_). Pass via the X-Api-Key header.
  header: X-Api-Key
  in: header
  key_prefixes:
    public: pk_
    secret: sk_
  name: ApiKeyAuth
  rotation: POST /api/webshop/reset-key regenerates both keys; old keys are invalidated immediately.
  type: apiKey
- applies_to:
  - wallet
  - webshop account/orders management
  - transfer settlement account
  bearerFormat: JWT
  description: Get a JWT token via the login endpoint and pass it in the Authorization header. Token is valid for 7 days; re-login to obtain a new one when expired.
  name: BearerAuth
  scheme: bearer
  token_endpoint: /api/auth/login
  token_lifetime: 7 days
  type: http
slug: airchn-org-authentication
source_filename: airchn-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.airchn.org/docs\ndocs: https://www.airchn.org/docs\nsummary: 'Two schemes: an X-Api-Key header carrying a merchant public key (pk_, create-order only, safe for front-end SDKs) or secret key (sk_, backend-only, order queries and webhook signature verification); and a Bearer JWT obtained from POST /api/auth/login (username/password or phone + SMS code), valid for 7 days. ACD Transfer agent operations are documented as X-Api-Key, settlement-account operations as Bearer.'\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  key_prefixes:\n    public: pk_\n    secret: sk_\n  description: After enabling your webshop, you receive a public key (pk_) and secret key (sk_). Pass via the X-Api-Key header.\n  applies_to:\n  - ACD Pay webshop order APIs\n  - ACD Transfer remittance operations\n  rotation: POST /api/webshop/reset-key regenerates both keys; old keys are invalidated immediately.\n\
  - name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  token_endpoint: /api/auth/login\n  token_lifetime: 7 days\n  description: Get a JWT token via the login endpoint and pass it in the Authorization header. Token is valid for 7 days; re-login to obtain a new one when expired.\n  applies_to:\n  - wallet\n  - webshop account/orders management\n  - transfer settlement account\n"
source_yaml_url: https://artifacts.apis.io/airchn-org/authentication/airchn-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Commerce
- Remittances
- Wallets
- Webhook
- AI Agents
- A2A
---

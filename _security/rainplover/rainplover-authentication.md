---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rainplover-account-api-openapi.yml
  format: yaml
  label: Rainplover Account API
  slug: rainplover-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-account-api-openapi.yml
- filename: rainplover-accounts-api-openapi.yml
  format: yaml
  label: Rainplover Accounts API
  slug: rainplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-accounts-api-openapi.yml
- filename: rainplover-alerts-api-openapi.yml
  format: yaml
  label: Rainplover Alerts API
  slug: rainplover-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-alerts-api-openapi.yml
- filename: rainplover-earthquakes-api-openapi.yml
  format: yaml
  label: Rainplover Earthquakes API
  slug: rainplover-earthquakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-earthquakes-api-openapi.yml
- filename: rainplover-forecast-api-openapi.yml
  format: yaml
  label: Rainplover Forecast API
  slug: rainplover-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-forecast-api-openapi.yml
- filename: rainplover-places-api-openapi.yml
  format: yaml
  label: Rainplover Places API
  slug: rainplover-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-places-api-openapi.yml
- filename: rainplover-pricing-api-openapi.yml
  format: yaml
  label: Rainplover Pricing API
  slug: rainplover-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-pricing-api-openapi.yml
- filename: rainplover-subscriptions-api-openapi.yml
  format: yaml
  label: Rainplover Subscriptions API
  slug: rainplover-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-subscriptions-api-openapi.yml
- filename: rainplover-usage-api-openapi.yml
  format: yaml
  label: Rainplover Usage API
  slug: rainplover-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainplover/openapi/rainplover-usage-api-openapi.yml
auth_types: []
description: Authentication methods as published on the page
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Rainplover Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rainplover declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Rainplover
provider_slug: rainplover
scheme_count: 3
schemes:
- evidence: POST /v1/accounts. Shown once.
  header: Authorization
  how_to_obtain: POST /v1/accounts. Shown once.
  location: header
  name: api-key
  type: http-bearer
- authorize_url: https://rainplover.com/v1/oauth/authorize
  evidence: '"authorizationUrl": "https://rainplover.com/v1/oauth/authorize"'
  grant_types:
  - authorization_code
  - refresh_token
  how_to_obtain: OAuth flow using PKCE in browser.
  metadata: https://rainplover.com/.well-known/oauth-authorization-server
  name: oauth2
  note: OAuth tokens carry these scopes and work only on this site. API keys are not scoped.
  scopes:
  - weather:read
  - weather:subscribe
  - account:read
  token_url: https://rainplover.com/v1/oauth/token
  type: oauth2
- evidence: No account? Call any data route without a key and it answers 402 with x402 payment requirements; pay and retry the same request.
  headers:
  - PAYMENT-REQUIRED (response)
  - X-PAYMENT (x402 v1)
  - PAYMENT-SIGNATURE (x402 v2)
  how_to_obtain: Pay per call in USDC on Base; no account needed.
  location: header
  name: x402
  observed: GET /v1/forecast without a key returned 402 with a PAYMENT-REQUIRED header on 2026-12-18
  type: x402
slug: rainplover-authentication
source_filename: rainplover-authentication.yml
source_heading: Authentication Profile
source_url: https://rainplover.com/.well-known/api-onboarding
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rainplover.com/.well-known/api-onboarding\nsources:\n- https://rainplover.com/.well-known/api-onboarding\n- https://rainplover.com/developers/\n- https://rainplover.com/.well-known/oauth-authorization-server\n- https://rainplover.com/problems/\ndescription: Authentication methods as published on the page\nschemes:\n- type: http-bearer\n  name: api-key\n  evidence: POST /v1/accounts. Shown once.\n  location: header\n  header: Authorization\n  how_to_obtain: POST /v1/accounts. Shown once.\n- type: oauth2\n  name: oauth2\n  evidence: '\"authorizationUrl\": \"https://rainplover.com/v1/oauth/authorize\"'\n  token_url: https://rainplover.com/v1/oauth/token\n  authorize_url: https://rainplover.com/v1/oauth/authorize\n  scopes:\n  - weather:read\n  - weather:subscribe\n  - account:read\n  how_to_obtain: OAuth flow using PKCE in browser.\n  grant_types:\n  - authorization_code\n\
  \  - refresh_token\n  metadata: https://rainplover.com/.well-known/oauth-authorization-server\n  note: OAuth tokens carry these scopes and work only on this site. API keys are not scoped.\n- type: x402\n  name: x402\n  location: header\n  evidence: No account? Call any data route without a key and it answers 402 with x402 payment requirements; pay and retry the same\n    request.\n  headers:\n  - PAYMENT-REQUIRED (response)\n  - X-PAYMENT (x402 v1)\n  - PAYMENT-SIGNATURE (x402 v2)\n  how_to_obtain: Pay per call in USDC on Base; no account needed.\n  observed: GET /v1/forecast without a key returned 402 with a PAYMENT-REQUIRED header on 2026-12-18\ndocs: https://rainplover.com/developers/\n"
source_yaml_url: https://artifacts.apis.io/rainplover/authentication/rainplover-authentication.yml
summary_line: 3 schemes
tags:
- Weather API
- Alerts
- Earthquakes
- AI Agents
- Developers
- Subscription
- Data
---

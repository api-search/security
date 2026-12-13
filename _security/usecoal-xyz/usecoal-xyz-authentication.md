---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usecoal-xyz-openapi-generated.yml
  format: yaml
  label: Coal API
  slug: usecoal-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecoal-xyz/openapi/_ae-authored/usecoal-xyz-openapi-generated.yml
auth_types: []
description: 'Coal provides two authentication models: Merchant API keys using the x-api-key header for server‑to‑server requests, and Privy Bearer tokens using the Authorization header for dashboard/console APIs.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Coal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coal declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Coal
provider_slug: usecoal-xyz
scheme_count: 2
schemes:
- evidence: 'Merchant API requests use the x-api-key header:'
  header: x-api-key
  how_to_obtain: Keys are created in the Console, shown once at creation time, and stored server‑side only as a hash.
  location: header
  name: Merchant API Key
  type: apiKey
- evidence: Coal's dashboard and console APIs are authenticated with Privy. When a user signs in through the browser, Privy issues a Bearer token that Coal sends automatically for console requests.
  header: Authorization
  how_to_obtain: Obtained automatically after a user signs in through the browser; the token is handled by the Coal frontend.
  location: header
  name: Privy Bearer Token
  type: http-bearer
slug: usecoal-xyz-authentication
source_filename: usecoal-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://www.usecoal.xyz/docs/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.usecoal.xyz/docs/authentication\nsources:\n- https://www.usecoal.xyz/docs/authentication\n- https://www.usecoal.xyz/docs/multi-token\n- https://www.usecoal.xyz/docs/auth-capture\n- https://www.usecoal.xyz/docs/quickstart\ndescription: 'Coal provides two authentication models: Merchant API keys using the x-api-key header for server‑to‑server requests, and Privy Bearer\n  tokens using the Authorization header for dashboard/console APIs.'\nschemes:\n- type: apiKey\n  name: Merchant API Key\n  evidence: 'Merchant API requests use the x-api-key header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Keys are created in the Console, shown once at creation time, and stored server‑side only as a hash.\n- type: http-bearer\n  name: Privy Bearer Token\n  evidence: Coal's dashboard and console APIs are authenticated with Privy. When a user signs in through the browser,\
  \ Privy issues a Bearer token\n    that Coal sends automatically for console requests.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtained automatically after a user signs in through the browser; the token is handled by the Coal frontend.\nnote: No OAuth flows, JWT specifics, or additional scopes are documented on the provided pages.\ndocs: https://www.usecoal.xyz/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/usecoal-xyz/authentication/usecoal-xyz-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Cryptocurrency
- Paywalls
- Subscription
- Revenue Splits
- Non-custodial
---

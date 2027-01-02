---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hyperdash-com-account-api-openapi.yml
  format: yaml
  label: Hyperdash Account API
  slug: hyperdash-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-account-api-openapi.yml
- filename: hyperdash-com-accounts-api-openapi.yml
  format: yaml
  label: Hyperdash Accounts API
  slug: hyperdash-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-accounts-api-openapi.yml
- filename: hyperdash-com-builders-api-openapi.yml
  format: yaml
  label: Hyperdash Builders API
  slug: hyperdash-com-builders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-builders-api-openapi.yml
- filename: hyperdash-com-cohorts-api-openapi.yml
  format: yaml
  label: Hyperdash Cohorts API
  slug: hyperdash-com-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-cohorts-api-openapi.yml
- filename: hyperdash-com-dexs-api-openapi.yml
  format: yaml
  label: Hyperdash Dexs API
  slug: hyperdash-com-dexs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-dexs-api-openapi.yml
- filename: hyperdash-com-info-api-openapi.yml
  format: yaml
  label: Hyperdash Info API
  slug: hyperdash-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-info-api-openapi.yml
- filename: hyperdash-com-jobs-api-openapi.yml
  format: yaml
  label: Hyperdash Jobs API
  slug: hyperdash-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-jobs-api-openapi.yml
- filename: hyperdash-com-leaderboards-api-openapi.yml
  format: yaml
  label: Hyperdash Leaderboards API
  slug: hyperdash-com-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-leaderboards-api-openapi.yml
- filename: hyperdash-com-lending-api-openapi.yml
  format: yaml
  label: Hyperdash Lending API
  slug: hyperdash-com-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-lending-api-openapi.yml
- filename: hyperdash-com-liquidations-api-openapi.yml
  format: yaml
  label: Hyperdash Liquidations API
  slug: hyperdash-com-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-liquidations-api-openapi.yml
- filename: hyperdash-com-markets-api-openapi.yml
  format: yaml
  label: Hyperdash Markets API
  slug: hyperdash-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-markets-api-openapi.yml
- filename: hyperdash-com-network-api-openapi.yml
  format: yaml
  label: Hyperdash Network API
  slug: hyperdash-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-network-api-openapi.yml
- filename: hyperdash-com-outcomes-api-openapi.yml
  format: yaml
  label: Hyperdash Outcomes API
  slug: hyperdash-com-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-outcomes-api-openapi.yml
- filename: hyperdash-com-positions-api-openapi.yml
  format: yaml
  label: Hyperdash Positions API
  slug: hyperdash-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-positions-api-openapi.yml
- filename: hyperdash-com-referrals-api-openapi.yml
  format: yaml
  label: Hyperdash Referrals API
  slug: hyperdash-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-referrals-api-openapi.yml
- filename: hyperdash-com-snapshots-api-openapi.yml
  format: yaml
  label: Hyperdash Snapshots API
  slug: hyperdash-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-snapshots-api-openapi.yml
- filename: hyperdash-com-spot-api-openapi.yml
  format: yaml
  label: Hyperdash Spot API
  slug: hyperdash-com-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-spot-api-openapi.yml
- filename: hyperdash-com-staking-api-openapi.yml
  format: yaml
  label: Hyperdash Staking API
  slug: hyperdash-com-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-staking-api-openapi.yml
- filename: hyperdash-com-traders-api-openapi.yml
  format: yaml
  label: Hyperdash Traders API
  slug: hyperdash-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-traders-api-openapi.yml
- filename: hyperdash-com-vaults-api-openapi.yml
  format: yaml
  label: Hyperdash Vaults API
  slug: hyperdash-com-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperdash-com/openapi/hyperdash-com-vaults-api-openapi.yml
auth_types:
- http-bearer
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hyperdash Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyperdash secures its APIs with http-bearer across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Hyperdash
provider_slug: hyperdash-com
scheme_count: 1
schemes:
- evidence: 'Or send your key as the header `Authorization: Bearer <YOUR_TRADING_API_KEY>`.'
  header: Authorization
  how_to_obtain: Create a key at https://hyperdash.com/api (requires two‑factor authentication).
  location: header
  name: Authorization Bearer
  type: http-bearer
slug: hyperdash-com-authentication
source_filename: hyperdash-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hyperdash.com/trading-api/keys-and-security.md
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hyperdash.com/trading-api/keys-and-security.md\nsources:\n- https://docs.hyperdash.com/trading-api/keys-and-security.md\n- https://docs.hyperdash.com/data-api/authentication.md\n- https://docs.hyperdash.com/onboarding-deposits.md\n- https://docs.hyperdash.com/trading-api/quickstart.md\nschemes:\n- type: http-bearer\n  name: Authorization Bearer\n  evidence: 'Or send your key as the header `Authorization: Bearer <YOUR_TRADING_API_KEY>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key at https://hyperdash.com/api (requires two‑factor authentication).\ndocs: https://docs.hyperdash.com/trading-api/keys-and-security.md\n"
source_yaml_url: https://artifacts.apis.io/hyperdash-com/authentication/hyperdash-com-authentication.yml
summary_line: http-bearer · 1 scheme
tags:
- Trading
- Crypto
- Derivatives
- Analytics
- Platform
---

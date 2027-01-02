---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wallbit-account-details-api-openapi.yml
  format: yaml
  label: Wallbit Account Details API
  slug: wallbit-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-account-details-api-openapi.yml
- filename: wallbit-api-key-api-openapi.yml
  format: yaml
  label: Wallbit API Key API
  slug: wallbit-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-api-key-api-openapi.yml
- filename: wallbit-assets-api-openapi.yml
  format: yaml
  label: Wallbit Assets API
  slug: wallbit-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-assets-api-openapi.yml
- filename: wallbit-balance-api-openapi.yml
  format: yaml
  label: Wallbit Balance API
  slug: wallbit-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-balance-api-openapi.yml
- filename: wallbit-cards-api-openapi.yml
  format: yaml
  label: Wallbit Cards API
  slug: wallbit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-cards-api-openapi.yml
- filename: wallbit-fees-api-openapi.yml
  format: yaml
  label: Wallbit Fees API
  slug: wallbit-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-fees-api-openapi.yml
- filename: wallbit-operations-api-openapi.yml
  format: yaml
  label: Wallbit Operations API
  slug: wallbit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-operations-api-openapi.yml
- filename: wallbit-rates-api-openapi.yml
  format: yaml
  label: Wallbit Rates API
  slug: wallbit-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-rates-api-openapi.yml
- filename: wallbit-trades-api-openapi.yml
  format: yaml
  label: Wallbit Trades API
  slug: wallbit-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-trades-api-openapi.yml
- filename: wallbit-transactions-api-openapi.yml
  format: yaml
  label: Wallbit Transactions API
  slug: wallbit-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-transactions-api-openapi.yml
- filename: wallbit-wallets-api-openapi.yml
  format: yaml
  label: Wallbit Wallets API
  slug: wallbit-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallbit/openapi/wallbit-wallets-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wallbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wallbit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Wallbit
provider_slug: wallbit
scheme_count: 1
schemes:
- evidence: 'All requests require an `X-API-Key` header:'
  header: X-API-Key
  how_to_obtain: Create an API Key via the Wallbit dashboard (Agents → Create agent).
  location: header
  name: X-API-Key
  type: apiKey
slug: wallbit-authentication
source_filename: wallbit-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.wallbit.io/docs/quickstart
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.wallbit.io/docs/quickstart\nsources:\n- https://developer.wallbit.io/docs/quickstart\n- https://developer.wallbit.io/docs/ai-tools/cursor\n- https://developer.wallbit.io/docs/ai-tools/claude-code\n- https://developer.wallbit.io/docs/ai-tools/windsurf\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'All requests require an `X-API-Key` header:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API Key via the Wallbit dashboard (Agents → Create agent).\ndocs: https://developer.wallbit.io/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/wallbit/authentication/wallbit-authentication.yml
summary_line: 1 scheme
tags:
- Banking
- Neobank
- Fintech
- Investing
- Trading
- Stocks
- Payments
- Cards
- Cryptocurrency
- Agents
---

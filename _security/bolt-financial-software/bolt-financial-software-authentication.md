---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bolt-financial-software-account-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Account API
  slug: bolt-financial-software-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-account-api-openapi.yml
- filename: bolt-financial-software-configuration-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Configuration API
  slug: bolt-financial-software-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-configuration-api-openapi.yml
- filename: bolt-financial-software-oauth-api-openapi.yml
  format: yaml
  label: Bolt Financial Software OAuth API
  slug: bolt-financial-software-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-oauth-api-openapi.yml
- filename: bolt-financial-software-orders-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Orders API
  slug: bolt-financial-software-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-orders-api-openapi.yml
- filename: bolt-financial-software-statements-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Statements API
  slug: bolt-financial-software-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-statements-api-openapi.yml
- filename: bolt-financial-software-testing-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Testing API
  slug: bolt-financial-software-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-testing-api-openapi.yml
- filename: bolt-financial-software-transactions-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Transactions API
  slug: bolt-financial-software-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-transactions-api-openapi.yml
- filename: bolt-financial-software-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Webhooks API
  slug: bolt-financial-software-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bolt Financial Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bolt Financial Software declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bolt Financial Software
provider_slug: bolt-financial-software
scheme_count: 2
schemes:
- evidence: Send your API key in `X-API-Key` on authenticated outbound REST calls.
  header: X-API-Key
  how_to_obtain: Copy the API key from Administration > Developers > API in the Merchant Dashboard.
  location: header
  name: API key
  type: apiKey
- evidence: Third‑party apps use the OAuth 2.0 authorization code flow to access Bolt Account data.
  how_to_obtain: Obtain a publishable key and API key from the Merchant Dashboard and use the authorization code flow as described in the OAuth documentation.
  name: OAuth 2.0
  scopes:
  - bolt.account.manage
  - bolt.account.view
  - openid
  token_url: https://api.boltapp.com/v1/oauth/token
  type: oauth2
slug: bolt-financial-software-authentication
source_filename: bolt-financial-software-authentication.yml
source_heading: Authentication Profile
source_url: https://help.boltapp.com/llms/getting-started/api-keys.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.boltapp.com/llms/getting-started/api-keys.md\nsources:\n- https://help.boltapp.com/llms/getting-started/api-keys.md\n- https://help.boltapp.com/llms/api-reference/authentication.md\n- https://help.boltapp.com/developers/tools/api-keys/\n- https://help.boltapp.com/llms/api-reference/endpoints/oauth/oauthtoken.md\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Send your API key in `X-API-Key` on authenticated outbound REST calls.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Copy the API key from Administration > Developers > API in the Merchant Dashboard.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Third‑party apps use the OAuth 2.0 authorization code flow to access Bolt Account data.\n  token_url: https://api.boltapp.com/v1/oauth/token\n  scopes:\n  - bolt.account.manage\n  - bolt.account.view\n  - openid\n  how_to_obtain: Obtain a publishable\
  \ key and API key from the Merchant Dashboard and use the authorization code flow as described in the OAuth\n    documentation.\ndocs: https://help.boltapp.com/llms/getting-started/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/bolt-financial-software/authentication/bolt-financial-software-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Checkout
- Fraud Prevention
---

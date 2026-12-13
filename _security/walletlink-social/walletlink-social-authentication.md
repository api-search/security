---
anonymous_access: false
api_key_in: []
api_specs:
- filename: walletlink-social-account-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Account API
  slug: walletlink-social-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-account-api-openapi.yml
- filename: walletlink-social-jobs-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Jobs API
  slug: walletlink-social-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-jobs-api-openapi.yml
- filename: walletlink-social-lookups-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Lookups API
  slug: walletlink-social-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-lookups-api-openapi.yml
- filename: walletlink-social-reverse-lookups-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Reverse lookups API
  slug: walletlink-social-reverse-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-reverse-lookups-api-openapi.yml
auth_types: []
description: Authentication for WalletLink API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Starl3xx Labs LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: Starl3xx Labs LLC declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Starl3xx Labs LLC
provider_slug: walletlink-social
scheme_count: 1
schemes:
- evidence: The `Bearer` prefix is optional. A bare key in the `Authorization` header works too.
  header: Authorization
  how_to_obtain: Create an API key in the account menu on walletlink.social; the key is prefixed with `wts_live_` and used as the bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: walletlink-social-authentication
source_filename: walletlink-social-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.walletlink.social/quickstart.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.walletlink.social/quickstart.md\nsources:\n- https://docs.walletlink.social/quickstart.md\ndescription: Authentication for WalletLink API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The `Bearer` prefix is optional. A bare key in the `Authorization` header works too.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the account menu on walletlink.social; the key is prefixed with `wts_live_` and used as the bearer token.\nnote: No other authentication schemes (apiKey, oauth2, etc.) are documented on the page.\ndocs: https://docs.walletlink.social/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/walletlink-social/authentication/walletlink-social-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Identity
- Social
- EVM
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vendora-openapi-generated.yml
  format: yaml
  label: Vendora Reporting API
  slug: reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendora/openapi/_ae-authored/vendora-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vendora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vendora declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vendora
provider_slug: vendora
scheme_count: 1
schemes:
- expiry_options:
  - 30 days
  - 90 days
  - 1 year
  - never
  header: 'Authorization: Bearer <token>'
  issued_in: Portal Profile page, API tokens card (Generate token)
  max_tokens_per_user: 20
  name: bearer
  permissions: The token acts as the user and carries the user's current portal permissions, re-checked on every request.
  revocation: Revoking takes effect on the next request.
  scheme: bearer
  storage: Vendora stores only a hashed version; the token is shown once.
  token_prefix: vnd_api_
  type: http
slug: vendora-authentication
source_filename: vendora-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.vendora.io/en/articles/16649174-download-reporting-data-by-api\ndocs: https://help.vendora.io/en/articles/16649174-download-reporting-data-by-api\nname: Vendora authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  token_prefix: vnd_api_\n  issued_in: Portal Profile page, API tokens card (Generate token)\n  expiry_options: [30 days, 90 days, 1 year, never]\n  max_tokens_per_user: 20\n  revocation: Revoking takes effect on the next request.\n  permissions: The token acts as the user and carries the user's current portal permissions, re-checked on every request.\n  storage: Vendora stores only a hashed version; the token is shown once.\nnon_interactive: true\noauth: false\nnotes: No separate API account or application is required; any Vendora login that can view reports can generate a token.\n"
source_yaml_url: https://artifacts.apis.io/vendora/authentication/vendora-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Point-of-Sale
- Grocery
- Retail
- E-Commerce
- Inventory
- Loyalty
- Reporting
---

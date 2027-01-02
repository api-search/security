---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plumter-openapi-generated.yml
  format: yaml
  label: Plumter Business API
  slug: plumter-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumter/openapi/_ae-authored/plumter-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plumter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plumter declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plumter
provider_slug: plumter
scheme_count: 2
schemes:
- description: Your Plumter Public Key
  header: X-PLUM-PK
  in: header
  name: PlumPublicKey
  type: apiKey
- description: Your Plumter Secret Key
  header: X-PLUM-SK
  in: header
  name: PlumSecretKey
  type: apiKey
slug: plumter-authentication
source_filename: plumter-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Plumter authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.plumter.com/\ndocs: https://docs.plumter.com/\nschemes:\n- name: PlumPublicKey\n  type: apiKey\n  in: header\n  header: X-PLUM-PK\n  description: Your Plumter Public Key\n- name: PlumSecretKey\n  type: apiKey\n  in: header\n  header: X-PLUM-SK\n  description: Your Plumter Secret Key\ncombined: Both headers are sent together on every request.\nquote: 'To Authorize requests, simply send the two headers below with the request: X-PLUM-PK: \"Your Plumter Public Key\" X-PLUM-SK: \"Your Plumter Secret\n  Key\"'\nkey_prefixes:\n  test_public: PLUM_PUBLIC_TEST_\n  test_secret: PLUM_SEC_TEST_\nsdk_token:\n  operation: getToken\n  path: /v2/auth/token\n  note: Collection request \"SDK/auth/get token\" returns a JWT (\"SDK token generated successfully\"); documented only, not called.\nkey_management: Keys are issued from the developer section of the Plumter dashboard (per the webhook setup note\
  \ in the docs).\n"
source_yaml_url: https://artifacts.apis.io/plumter/authentication/plumter-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Cross-Border Payments
- Foreign Exchange
- Fintech
- Payouts
- Wallets
- B2B
---

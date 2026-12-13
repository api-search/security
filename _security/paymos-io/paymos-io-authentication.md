---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paymos-io-openapi-generated.yml
  format: yaml
  label: Paymos API
  slug: paymos-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymos-io/openapi/_ae-authored/paymos-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Paymos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paymos declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Paymos
provider_slug: paymos-io
scheme_count: 1
schemes:
- evidence: 'Authenticate every Merchant API request with HMAC-SHA256: required headers, canonical payload construction, timestamps, and replay protection.'
  header: Authorization
  how_to_obtain: Generated in the dashboard
  location: header
  name: HMAC-SHA256
  type: other
slug: paymos-io-authentication
source_filename: paymos-io-authentication.yml
source_heading: Authentication Profile
source_url: https://paymos.io/docs/authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://paymos.io/docs/authentication\nsources:\n- https://paymos.io/docs/authentication\n- https://paymos.io/docs/api-keys\n- https://paymos.io/ru/docs/authentication\n- https://paymos.io/ru/docs/api-keys\nschemes:\n- type: other\n  name: HMAC-SHA256\n  evidence: 'Authenticate every Merchant API request with HMAC-SHA256: required headers, canonical payload construction, timestamps, and replay\n    protection.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generated in the dashboard\ndocs: https://paymos.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/paymos-io/authentication/paymos-io-authentication.yml
summary_line: 1 scheme
tags:
- Crypto Payments
- Stablecoins
- Payment Gateway
- Hosted Checkout
- Embedded Checkout
- Mass Payouts
- REST API
- Merchant Services
---

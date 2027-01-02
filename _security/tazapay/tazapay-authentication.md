---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tazapay-openapi-generated.yml
  format: yaml
  label: Tazapay API
  slug: tazapay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tazapay/openapi/_ae-authored/tazapay-openapi-generated.yml
auth_types: []
description: Authentication methods for Tazapay API and webhooks
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tazapay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tazapay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tazapay
provider_slug: tazapay
scheme_count: 1
schemes:
- evidence: Each webhook request includes a signature in the HTTP request header `Signature`, generated using the event ID, payload, and timestamp.
  header: Signature
  how_to_obtain: The secret key used to generate the HMAC signature is available on the merchant dashboard under Settings > Webhooks > secret token.
  location: header
  name: Webhook HMAC Signature
  type: other
slug: tazapay-authentication
source_filename: tazapay-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.tazapay.com/api-reference/appendix/webhook-authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.tazapay.com/api-reference/appendix/webhook-authentication.md\nsources:\n- https://developer.tazapay.com/api-reference/appendix/webhook-authentication.md\n- https://developer.tazapay.com/api-reference/api-overview/authentication.md\n- https://developer.tazapay.com/getting-started/overview/get-started-with-tazapay.md\n- https://developer.tazapay.com/getting-started/overview/overview.md\ndescription: Authentication methods for Tazapay API and webhooks\nschemes:\n- type: other\n  name: Webhook HMAC Signature\n  evidence: Each webhook request includes a signature in the HTTP request header `Signature`, generated using the event ID, payload, and timestamp.\n  location: header\n  header: Signature\n  how_to_obtain: The secret key used to generate the HMAC signature is available on the merchant dashboard under Settings > Webhooks > secret\n    token.\ndocs: https://developer.tazapay.com/api-reference/appendix/webhook-authentication.md\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/tazapay/authentication/tazapay-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Payment Gateway
- Cross-Border Payments
- Stablecoin Services
- Global Collections
- Payouts
- Fintech Infrastructure
---

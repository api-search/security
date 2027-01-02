---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nomod-openapi-generated.yml
  format: yaml
  label: Nomod API
  slug: nomod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomod/openapi/_ae-authored/nomod-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nomod Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nomod declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nomod
provider_slug: nomod
scheme_count: 1
schemes:
- description: Every request to the Nomod REST API at https://api.nomod.com must include an API key in the X-API-KEY header. Keys are created and managed from the Nomod App / Dashboard under Settings > Tools & customisations > Apps & APIs, scoped at creation time to the Nomod API, Nomod Hosted Checkout, or both. A missing or invalid key returns HTTP 401 with error code "not_authenticated".
  evidence: https://nomod.com/docs/api-reference/authentication
  example_value: REDACTED_STRIPE_KEY.EqkGuzuCQ0qQvgwdrnu43TtMDwTlppxU
  in: header
  name: X-API-KEY
  type: apiKey
slug: nomod-authentication
source_filename: nomod-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://nomod.com/docs/api-reference/authentication\nname: Nomod API authentication\nschemes:\n- type: apiKey\n  in: header\n  name: X-API-KEY\n  description: >-\n    Every request to the Nomod REST API at https://api.nomod.com must include\n    an API key in the X-API-KEY header. Keys are created and managed from the\n    Nomod App / Dashboard under Settings > Tools & customisations > Apps & APIs,\n    scoped at creation time to the Nomod API, Nomod Hosted Checkout, or both.\n    A missing or invalid key returns HTTP 401 with error code \"not_authenticated\".\n  example_value: \"REDACTED_STRIPE_KEY.EqkGuzuCQ0qQvgwdrnu43TtMDwTlppxU\"\n  evidence: https://nomod.com/docs/api-reference/authentication\nnotes:\n- Keys can be rotated and revoked from the Dashboard (see https://nomod.com/docs/nomod-api).\n  Revoking a key disables it immediately and takes any integration using it offline.\n- The X-API-KEY header is also used for Nomod\
  \ Hosted Checkout when the key was\n  created with that scope. WooCommerce and Zapier integrations use their own keys.\n- \"Dashboard sign-in itself uses two-factor authentication at every login,\n  per https://nomod.com/docs/security-privacy; that is UI auth, not API auth.\"\n- Nomod MCP (https://mcp-merchant.nomod.com/mcp) uses a separate OAuth-style\n  browser-based consent flow with 90-day access expiry; it is not the same\n  credential as the REST API key and is documented at\n  https://nomod.com/docs/nomod-mcp/connecting-an-ai-assistant.\n"
source_yaml_url: https://artifacts.apis.io/nomod/authentication/nomod-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Point-of-Sale
- Payment Links
- Invoicing
- Hosted Checkout
- Tap to Pay
- Webhook
- Small Business
- United Arab Emirates
- Fintech
---

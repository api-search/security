---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rebill-openapi-generated.yml
  format: yaml
  label: Rebill API
  slug: rebill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebill/openapi/_ae-authored/rebill-openapi-generated.yml
auth_types: []
description: Authentication methods for Rebill API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rebill Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rebill declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rebill
provider_slug: rebill
scheme_count: 1
schemes:
- evidence: Every request to the Rebill API must include an API key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: 'Keys are managed on my.rebill.com: open Developer Center, then API Keys, and click Create API KEY.'
  location: header
  name: API Key
  type: apiKey
slug: rebill-authentication
source_filename: rebill-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rebill.com/api/reference/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rebill.com/api/reference/authentication.md\nsources:\n- https://docs.rebill.com/api/reference/authentication.md\n- https://docs.rebill.com/api/reference/authentication.md\n- https://docs.rebill.com/api/quickstart.md\n- https://docs.rebill.com/sdk/quickstart.md\ndescription: Authentication methods for Rebill API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request to the Rebill API must include an API key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: 'Keys are managed on my.rebill.com: open Developer Center, then API Keys, and click Create API KEY.'\nnote: No OAuth2, HTTP Bearer, HTTP Basic, JWT, HMAC, MTLS, or other schemes are documented.\ndocs: https://docs.rebill.com/api/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rebill/authentication/rebill-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Subscription
- Recurring Billing
- Checkout
- Latin America
- Fintech
- Payment Links
---

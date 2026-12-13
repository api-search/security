---
anonymous_access: false
api_key_in: []
api_specs:
- filename: afriexapp-com-balance-api-openapi.yml
  format: yaml
  label: Afriex Balance API
  slug: afriexapp-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-balance-api-openapi.yml
- filename: afriexapp-com-checkout-sessions-api-openapi.yml
  format: yaml
  label: Afriex Checkout Sessions API
  slug: afriexapp-com-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-checkout-sessions-api-openapi.yml
- filename: afriexapp-com-customers-api-openapi.yml
  format: yaml
  label: Afriex Customers API
  slug: afriexapp-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-customers-api-openapi.yml
- filename: afriexapp-com-marketplace-api-openapi.yml
  format: yaml
  label: Afriex Marketplace API
  slug: afriexapp-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-marketplace-api-openapi.yml
- filename: afriexapp-com-media-api-openapi.yml
  format: yaml
  label: Afriex Media API
  slug: afriexapp-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-media-api-openapi.yml
- filename: afriexapp-com-payment-batches-api-openapi.yml
  format: yaml
  label: Afriex Payment Batches API
  slug: afriexapp-com-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-payment-batches-api-openapi.yml
- filename: afriexapp-com-payment-methods-api-openapi.yml
  format: yaml
  label: Afriex Payment Methods API
  slug: afriexapp-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-payment-methods-api-openapi.yml
- filename: afriexapp-com-rates-api-openapi.yml
  format: yaml
  label: Afriex Rates API
  slug: afriexapp-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-rates-api-openapi.yml
- filename: afriexapp-com-sandbox-helpers-api-openapi.yml
  format: yaml
  label: Afriex Sandbox helpers API
  slug: afriexapp-com-sandbox-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-sandbox-helpers-api-openapi.yml
- filename: afriexapp-com-sme-registration-api-openapi.yml
  format: yaml
  label: Afriex SME Registration API
  slug: afriexapp-com-sme-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-sme-registration-api-openapi.yml
- filename: afriexapp-com-transactions-api-openapi.yml
  format: yaml
  label: Afriex Transactions API
  slug: afriexapp-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-transactions-api-openapi.yml
- filename: afriexapp-com-webhooks-api-openapi.yml
  format: yaml
  label: Afriex Webhooks API
  slug: afriexapp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/afriexapp-com/openapi/afriexapp-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses an API key sent in the request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Afriex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Afriex declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Afriex
provider_slug: afriexapp-com
scheme_count: 1
schemes:
- evidence: Every API endpoint needs an API key. Send it in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Log in to the Dashboard, go to Developer → API Keys, generate a key and store it securely.
  location: header
  name: API Key
  type: apiKey
slug: afriexapp-com-authentication
source_filename: afriexapp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.afriex.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.afriex.com/api-reference/authentication.md\nsources:\n- https://docs.afriex.com/api-reference/authentication.md\n- https://docs.afriex.com/quickstart.md\ndescription: Authentication uses an API key sent in the request header.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every API endpoint needs an API key. Send it in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Log in to the Dashboard, go to Developer → API Keys, generate a key and store it securely.\nnote: No OAuth2, HTTP Bearer, or other authentication schemes are documented.\ndocs: https://docs.afriex.com/api-reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/afriexapp-com/authentication/afriexapp-com-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Cross‑border Transfers
- FX Management
- Local Bank Accounts
- Programmable Payouts
- Fintech Infrastructure
---

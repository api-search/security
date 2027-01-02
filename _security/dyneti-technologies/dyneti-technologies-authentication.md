---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dyneti-technologies-openapi-generated.yml
  format: yaml
  label: Dyneti Technologies API
  slug: dyneti-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dyneti-technologies/openapi/_ae-authored/dyneti-technologies-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dyneti Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dyneti Technologies declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dyneti Technologies
provider_slug: dyneti-technologies
scheme_count: 1
schemes:
- evidence: Authenticate the request by setting the X-API-KEY header to the Payment Token API Key provided by Dyneti in the prerequisites
  header: X-API-KEY
  how_to_obtain: Request both a Shareable API Key and a Payment Token API Key from Dyneti.
  location: header
  name: Payment Token API Key
  type: apiKey
slug: dyneti-technologies-authentication
source_filename: dyneti-technologies-authentication.yml
source_heading: Authentication Profile
source_url: http://docs.dyneti.com/dyscan-protect/web/advanced-usage/generate-a-stripe-token-from-a-scan
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: http://docs.dyneti.com/dyscan-protect/web/advanced-usage/generate-a-stripe-token-from-a-scan\nsources:\n- http://docs.dyneti.com/dyscan-protect/web/advanced-usage/generate-a-stripe-token-from-a-scan\n- http://docs.dyneti.com/dyscan/web/advanced-usage/generate-a-stripe-token-from-a-scan\n- http://docs.dyneti.com/dyscan/web/advanced-usage/generate-a-worldpay-token-from-a-scan\n- http://docs.dyneti.com/dyscan/web/advanced-usage/retrieve-a-worldpay-token\nschemes:\n- type: apiKey\n  name: Payment Token API Key\n  evidence: Authenticate the request by setting the X-API-KEY header to the Payment Token API Key provided by Dyneti in the prerequisites\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Request both a Shareable API Key and a Payment Token API Key from Dyneti.\ndocs: http://docs.dyneti.com/dyscan-protect/web/advanced-usage/generate-a-stripe-token-from-a-scan\n"
source_yaml_url: https://artifacts.apis.io/dyneti-technologies/authentication/dyneti-technologies-authentication.yml
summary_line: 1 scheme
tags:
- Credit Card Scanning
- Fraud Prevention
- Checkout Conversion
- Payments
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: telebase-io-openapi.yml
  format: yaml
  label: SIM Swap API
  slug: sim-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telebase-io/openapi/telebase-io-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Telebase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Telebase declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Telebase
provider_slug: telebase-io
scheme_count: 1
schemes:
- evidence: You pass a phone number in E.164 format, include your Bearer token, and get back carrier, country, number type, number validity and a SIM swap field in a single JSON response.
  header: Authorization
  how_to_obtain: Create your own API key in the dashboard; sandbox keys start with tb_test_ and live keys with tb_live_.
  location: header
  name: Bearer token
  type: http-bearer
slug: telebase-io-authentication
source_filename: telebase-io-authentication.yml
source_heading: Authentication Profile
source_url: https://telebase.io/quickstart-first-lookup
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://telebase.io/quickstart-first-lookup\nsources:\n- https://telebase.io/quickstart-first-lookup\n- https://telebase.io/wwft-phone-validation-netherlands\n- https://telebase.io/detecting-money-mule-accounts-at-onboarding\n- https://telebase.io/neobank-onboarding-phone-intelligence\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: You pass a phone number in E.164 format, include your Bearer token, and get back carrier, country, number type, number validity and\n    a SIM swap field in a single JSON response.\n  location: header\n  header: Authorization\n  how_to_obtain: Create your own API key in the dashboard; sandbox keys start with tb_test_ and live keys with tb_live_.\ndocs: https://telebase.io/quickstart-first-lookup\n"
source_yaml_url: https://artifacts.apis.io/telebase-io/authentication/telebase-io-authentication.yml
summary_line: 1 scheme
tags:
- SIM Swap
- Fraud Prevention
- Identity Verification
- KYC
- Neobanks
- Crypto Exchanges
---

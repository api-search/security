---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rateexchanger-io-openapi-generated.yml
  format: yaml
  label: RateExchanger API
  slug: rateexchanger-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateexchanger-io/openapi/_ae-authored/rateexchanger-io-openapi-generated.yml
auth_types: []
description: Clients authenticate by including an API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RateExchanger Authentication
name_suffix: Authentication
oauth_flows: []
overview: RateExchanger declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RateExchanger
provider_slug: rateexchanger-io
scheme_count: 1
schemes:
- evidence: 'curl "https://rateexchanger.io/api/exchange" \ -H "Authorization: Bearer YOUR_KEY "'
  header: Authorization
  how_to_obtain: Create an account, verify your email and create your API key.
  location: header
  name: Bearer
  type: http-bearer
slug: rateexchanger-io-authentication
source_filename: rateexchanger-io-authentication.yml
source_heading: Authentication Profile
source_url: https://rateexchanger.io/signup
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rateexchanger.io/signup\nsources:\n- https://rateexchanger.io/signup\ndescription: Clients authenticate by including an API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl \"https://rateexchanger.io/api/exchange\" \\ -H \"Authorization: Bearer YOUR_KEY \"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an account, verify your email and create your API key.\ndocs: https://rateexchanger.io/signup\n"
source_yaml_url: https://artifacts.apis.io/rateexchanger-io/authentication/rateexchanger-io-authentication.yml
summary_line: 1 scheme
tags:
- Currency Exchange
- API
- Fintech
- Marketplace
- WordPress Plugin
- Historical Rates
- Webhooks
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: keyflight-io-pnr-api-openapi.yml
  format: yaml
  label: KeyFlight PNR Converter PNR API
  slug: keyflight-io-pnr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflight-io/openapi/keyflight-io-pnr-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: KeyFlight PNR Converter Authentication
name_suffix: Authentication
oauth_flows: []
overview: KeyFlight PNR Converter secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: KeyFlight PNR Converter
provider_slug: keyflight-io
scheme_count: 1
schemes:
- description: 'The API key from the KeyFlight subscription: `Authorization: Bearer kfp_…`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/keyflight-io-openapi.json
  - openapi/keyflight-io-openapi.yml
  type: http
slug: keyflight-io-authentication
source_filename: keyflight-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/keyflight-io-openapi.json, openapi/keyflight-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'The API key from the KeyFlight subscription: `Authorization: Bearer kfp_…`.'\n  sources:\n  - openapi/keyflight-io-openapi.json\n  - openapi/keyflight-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/keyflight-io/authentication/keyflight-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Flights
- Visa
- PNR
- Dummy Ticket
- Travel
---

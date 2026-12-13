---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signalband-net-account-api-openapi.yml
  format: yaml
  label: Signal Band Account API
  slug: signalband-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-account-api-openapi.yml
- filename: signalband-net-checkout-api-openapi.yml
  format: yaml
  label: Signal Band Checkout API
  slug: signalband-net-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-checkout-api-openapi.yml
- filename: signalband-net-engines-api-openapi.yml
  format: yaml
  label: Signal Band Engines API
  slug: signalband-net-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-engines-api-openapi.yml
- filename: signalband-net-offers-api-openapi.yml
  format: yaml
  label: Signal Band Offers API
  slug: signalband-net-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-offers-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Signal Band Authentication
name_suffix: Authentication
oauth_flows: []
overview: Signal Band secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Signal Band
provider_slug: signalband-net
scheme_count: 1
schemes:
- description: sb_live_... API key from a purchase
  name: bearer
  scheme: bearer
  sources:
  - openapi/signalband-net-openapi.json
  type: http
slug: signalband-net-authentication
source_filename: signalband-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/signalband-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: sb_live_... API key from a purchase\n  sources:\n  - openapi/signalband-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/signalband-net/authentication/signalband-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Decision Intelligence
- Software-as-a-Service
- Cybersecurity
- Data Analytics
- Australia
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tickpick-catalog-api-openapi.yml
  format: yaml
  label: TickPick Catalog API
  slug: tickpick-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickpick/openapi/tickpick-catalog-api-openapi.yml
- filename: tickpick-inventory-api-openapi.yml
  format: yaml
  label: TickPick Inventory API
  slug: tickpick-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickpick/openapi/tickpick-inventory-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TickPick Authentication
name_suffix: Authentication
oauth_flows: []
overview: TickPick secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TickPick
provider_slug: tickpick
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Your TickPick account's access token (a JWT), the same one you use for inventory.
  name: Bearer
  scheme: bearer
  sources:
  - openapi/tickpick-openapi.yml
  type: http
slug: tickpick-authentication
source_filename: tickpick-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/tickpick-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Your TickPick account's access token (a JWT), the same one you use for inventory.\n  sources:\n  - openapi/tickpick-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tickpick/authentication/tickpick-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Ticketing
- Ticket Marketplace
- Live Events
- Concerts
- Sports
- Ticket Brokers
- Inventory
---

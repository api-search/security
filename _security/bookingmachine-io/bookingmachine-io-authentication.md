---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bookingmachine-io-account-api-openapi.yml
  format: yaml
  label: BookingMachine Account API
  slug: bookingmachine-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-account-api-openapi.yml
- filename: bookingmachine-io-booking-api-openapi.yml
  format: yaml
  label: BookingMachine Booking API
  slug: bookingmachine-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-booking-api-openapi.yml
- filename: bookingmachine-io-businesses-api-openapi.yml
  format: yaml
  label: BookingMachine Businesses API
  slug: bookingmachine-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-businesses-api-openapi.yml
- filename: bookingmachine-io-partner-api-openapi.yml
  format: yaml
  label: BookingMachine Partner API
  slug: bookingmachine-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-partner-api-openapi.yml
- filename: bookingmachine-io-prices-and-times-api-openapi.yml
  format: yaml
  label: BookingMachine Prices and times API
  slug: bookingmachine-io-prices-and-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-prices-and-times-api-openapi.yml
- filename: bookingmachine-io-reviews-api-openapi.yml
  format: yaml
  label: BookingMachine Reviews API
  slug: bookingmachine-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-reviews-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BookingMachine Authentication
name_suffix: Authentication
oauth_flows: []
overview: BookingMachine secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BookingMachine
provider_slug: bookingmachine-io
scheme_count: 2
schemes:
- description: A business’s API key, or a partner’s.
  name: bearer
  scheme: bearer
  sources:
  - openapi/bookingmachine-io-openapi.yml
  type: http
- description: The same key, for tools that cannot set `Authorization`.
  in: header
  name: apiKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/bookingmachine-io-openapi.yml
  type: apiKey
slug: bookingmachine-io-authentication
source_filename: bookingmachine-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/bookingmachine-io-openapi.yml; upgraded from https://bookingmachine.io/developers/api-keys\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A business’s API key, or a partner’s.\n  sources:\n  - openapi/bookingmachine-io-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: The same key, for tools that cannot set `Authorization`.\n  sources:\n  - openapi/bookingmachine-io-openapi.yml\ndocs: https://bookingmachine.io/developers/api-keys\nkey_format:\n  prefix: bm_live_\n  note: shown once when made; only a hash is stored, so a lost key is replaced, not recovered\nanonymous_access: Reading a business and asking for a booking need no key.\nkey_scopes:\n- scope: write:bookings\n  description: Hold times and make bookings directly, with no confirmation link to the customer; change\
  \ a booking status and move it to a new time.\n- scope: read:bookings\n  description: Read the business’s bookings, with the customer on each.\n- scope: read:customers\n  description: Read the business’s customer list.\n- scope: write:customers\n  description: Add a customer.\n- scope: read:quotes\n  description: Read the quotes the business has written or been asked for.\n- scope: write:quotes\n  description: Write a quote for a customer and email it to them.\n- scope: manage:webhooks\n  description: Add, list and remove the business’s webhook endpoints.\nkey_types:\n- business API key (made by the owner under Settings, AI agents & API, on a plan that includes API access)\n- partner key (creates businesses and acts for the ones it made; X-Business names the business on /account operations)\nnotes: GET /account needs no scope and is the call to check a key with. A wrong, revoked or expired key is refused (401 api_key_invalid), never served as anonymous.\n  Never put a key in a URL.\n"
source_yaml_url: https://artifacts.apis.io/bookingmachine-io/authentication/bookingmachine-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Booking
- Scheduling
- Appointments
- Local Services
- Quotes
- Payments
- MCP
- AI Agents
---

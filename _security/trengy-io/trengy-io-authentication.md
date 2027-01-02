---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trengy-io-account-api-openapi.yml
  format: yaml
  label: Trengy Account API
  slug: trengy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-account-api-openapi.yml
- filename: trengy-io-energy-api-openapi.yml
  format: yaml
  label: Trengy Energy API
  slug: trengy-io-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trengy-io/openapi/trengy-io-energy-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trengy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trengy secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Trengy
provider_slug: trengy-io
scheme_count: 2
schemes:
- description: 'Your API key (trg_live_...). Never in the URL: a key in the query string is refused with 400.'
  in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/trengy-openapi.json
  type: apiKey
- description: 'The same key as Authorization: Bearer trg_live_...'
  name: Bearer
  scheme: bearer
  sources:
  - openapi/trengy-openapi.json
  type: http
slug: trengy-io-authentication
source_filename: trengy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://trengy.io/developers\n- openapi/_original/trengy-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: 'Your API key (trg_live_...). Never in the URL: a key in the query string is refused with 400.'\n  sources:\n  - openapi/trengy-openapi.json\n- name: Bearer\n  type: http\n  scheme: bearer\n  description: 'The same key as Authorization: Bearer trg_live_...'\n  sources:\n  - openapi/trengy-openapi.json\ndocs: https://trengy.io/developers\nkey_management:\n  create: https://trengy.io/account/api-keys\n  rights:\n  - read only\n  - read and buy\n  max_keys_per_account: 10\n  spend_limit: TRX limit per 24 hours, 100 by default, or no limit\n  allowed_recipients: up to 100 addresses per key\n  revocation: on the site or in the Telegram bot; stops working at once\nanonymous_operations:\n- getEnergyInfo\n\
  - getDepositOrder\n- claimDepositOrder\n"
source_yaml_url: https://artifacts.apis.io/trengy-io/authentication/trengy-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Tron Energy
- USDT transfers
- Telegram Bot
- Energy Rental
- TRON
- MCP
- Blockchain
---

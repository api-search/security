---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pmwallets-com-account-api-openapi.yml
  format: yaml
  label: PMWallets Account API
  slug: pmwallets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-account-api-openapi.yml
- filename: pmwallets-com-board-api-openapi.yml
  format: yaml
  label: PMWallets Board API
  slug: pmwallets-com-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-board-api-openapi.yml
- filename: pmwallets-com-exports-api-openapi.yml
  format: yaml
  label: PMWallets Exports API
  slug: pmwallets-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-exports-api-openapi.yml
- filename: pmwallets-com-plans-api-openapi.yml
  format: yaml
  label: PMWallets Plans API
  slug: pmwallets-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-plans-api-openapi.yml
- filename: pmwallets-com-push-api-openapi.yml
  format: yaml
  label: PMWallets Push API
  slug: pmwallets-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-push-api-openapi.yml
- filename: pmwallets-com-signals-api-openapi.yml
  format: yaml
  label: PMWallets Signals API
  slug: pmwallets-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-signals-api-openapi.yml
- filename: pmwallets-com-status-api-openapi.yml
  format: yaml
  label: PMWallets Status API
  slug: pmwallets-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-status-api-openapi.yml
- filename: pmwallets-com-unlocks-api-openapi.yml
  format: yaml
  label: PMWallets Unlocks API
  slug: pmwallets-com-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pmwallets-com/openapi/pmwallets-com-unlocks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PMWallets Authentication
name_suffix: Authentication
oauth_flows: []
overview: PMWallets secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PMWallets
provider_slug: pmwallets-com
scheme_count: 1
schemes:
- description: 'API key `pmw_<12 hex>_<64 hex>` from https://pmwallets.com/keys. `Authorization: Bearer <key>` is accepted too.'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/pmwallets-com-openapi.json
  type: apiKey
slug: pmwallets-com-authentication
source_filename: pmwallets-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pmwallets-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'API key `pmw_<12 hex>_<64 hex>` from https://pmwallets.com/keys. `Authorization:\n    Bearer <key>` is accepted too.'\n  sources:\n  - openapi/pmwallets-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pmwallets-com/authentication/pmwallets-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Polymarket
- Leaderboards
- Cryptocurrency
- Finance
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fanfuel-ru-agents-api-openapi.yml
  format: yaml
  label: FanFuel Agents API
  slug: fanfuel-ru-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanfuel-ru/openapi/fanfuel-ru-agents-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FanFuel Authentication
name_suffix: Authentication
oauth_flows: []
overview: FanFuel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FanFuel
provider_slug: fanfuel-ru
scheme_count: 1
schemes:
- evidence: Use GET /api/v1/agents/tools with the same Bearer token to discover allowed actions.
  header: Authorization
  location: header
  name: bearer
  type: http-bearer
slug: fanfuel-ru-authentication
source_filename: fanfuel-ru-authentication.yml
source_heading: Authentication Profile
source_url: https://fanfuel.ru/api/v1/agents/openapi.json
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://fanfuel.ru/api/v1/agents/openapi.json\nsources:\n- https://fanfuel.ru/api/v1/agents/openapi.json\nschemes:\n- type: http-bearer\n  name: bearer\n  evidence: Use GET /api/v1/agents/tools with the same Bearer token to discover allowed actions.\n  location: header\n  header: Authorization\ndocs: https://fanfuel.ru/api/v1/agents/openapi.json\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/fanfuel-ru/authentication/fanfuel-ru-authentication.yml
summary_line: 1 scheme
tags:
- Company
- DigitalGoods
- Marketplace
- AI
- Russian
---

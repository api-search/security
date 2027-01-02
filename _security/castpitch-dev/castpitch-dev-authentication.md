---
anonymous_access: false
api_key_in: []
api_specs:
- filename: castpitch-dev-tools-api-openapi.yml
  format: yaml
  label: CastPitch Tools API
  slug: castpitch-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/castpitch-dev/openapi/castpitch-dev-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CastPitch Authentication
name_suffix: Authentication
oauth_flows: []
overview: CastPitch secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CastPitch
provider_slug: castpitch-dev
scheme_count: 1
schemes:
- format: Bearer cp_live_<your_token>
  header: Authorization
  key_prefix: cp_live_
  name: BearerAuth
  obtain: Workspace key from https://castpitch.dev (verify email for 50 free starter credits)
  scheme: bearer
  sources:
  - openapi/castpitch-dev-openapi.yml
  type: http
slug: castpitch-dev-authentication
source_filename: castpitch-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/castpitch-dev-openapi.yml; https://castpitch.dev/developers; https://castpitch.dev/llms.txt\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/castpitch-dev-openapi.yml\n  header: Authorization\n  format: Bearer cp_live_<your_token>\n  key_prefix: cp_live_\n  obtain: Workspace key from https://castpitch.dev (verify email for 50 free starter\n    credits)\ndocs: https://castpitch.dev/developers\nalternatives:\n- type: x402\n  note: 'accountless x402 USDC on Base (llms.txt, /.well-known/mcp.json x402_supported:\n    true)'\n"
source_yaml_url: https://artifacts.apis.io/castpitch-dev/authentication/castpitch-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Podcasts
- Public Relations
- Journalists
- Email Verification
- MCP
- Agents
- Media Research
---

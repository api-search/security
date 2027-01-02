---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: solidroad-assignments-api-openapi.yml
  format: yaml
  label: Solidroad Assignments API
  slug: solidroad-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-assignments-api-openapi.yml
- filename: solidroad-attempts-api-openapi.yml
  format: yaml
  label: Solidroad Attempts API
  slug: solidroad-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-attempts-api-openapi.yml
- filename: solidroad-deletions-api-openapi.yml
  format: yaml
  label: Solidroad Deletions API
  slug: solidroad-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-deletions-api-openapi.yml
- filename: solidroad-enrollments-api-openapi.yml
  format: yaml
  label: Solidroad Enrollments API
  slug: solidroad-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-enrollments-api-openapi.yml
- filename: solidroad-groups-api-openapi.yml
  format: yaml
  label: Solidroad Groups API
  slug: solidroad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-groups-api-openapi.yml
- filename: solidroad-people-api-openapi.yml
  format: yaml
  label: Solidroad People API
  slug: solidroad-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-people-api-openapi.yml
- filename: solidroad-scorecards-api-openapi.yml
  format: yaml
  label: Solidroad Scorecards API
  slug: solidroad-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-scorecards-api-openapi.yml
- filename: solidroad-simulations-api-openapi.yml
  format: yaml
  label: Solidroad Simulations API
  slug: solidroad-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-simulations-api-openapi.yml
- filename: solidroad-whoami-api-openapi.yml
  format: yaml
  label: Solidroad Whoami API
  slug: solidroad-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidroad/openapi/solidroad-whoami-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Solidroad Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solidroad secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Solidroad
provider_slug: solidroad
scheme_count: 2
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/solidroad-v1-openapi.yml
  - openapi/solidroad-v2-openapi.yml
  type: http
- description: API version (use 1)
  in: header
  name: versionHeader
  parameter: Solidroad-Version
  sources:
  - openapi/solidroad-v1-openapi.yml
  type: apiKey
slug: solidroad-authentication
source_filename: solidroad-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.solidroad.com/api-reference/v2/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/solidroad-v1-openapi.yml\n  - openapi/solidroad-v2-openapi.yml\n- name: versionHeader\n  type: apiKey\n  in: header\n  parameter: Solidroad-Version\n  description: API version (use 1)\n  sources:\n  - openapi/solidroad-v1-openapi.yml\ndocs: https://docs.solidroad.com/api-reference/v2/authentication\nderived_from: openapi/solidroad-v1-openapi.yml, openapi/solidroad-v2-openapi.yml\nkey_management:\n  where: Settings > API keys in the Solidroad workspace (https://app.solidroad.com/admin/dashboard/settings)\n  requires: permission to manage settings\n  tenancy: A key belongs to its workspace. It reads that workspace's data and no other.\n  v1_keys_work_on_v2: true\nscopes: scopes/solidroad-scopes.yml\nnotes:\n- 'Version\
  \ 2 needs only Authorization: Bearer <key>; the Solidroad-Version header is version 1 only and version\n  2 ignores it.'\n- The remote MCP server at https://api.solidroad.com/mcp uses OAuth 2.0 via https://signin.solidroad.com (PKCE S256,\n  authorization_code, refresh_token, device_code, token-exchange grants per its authorization-server metadata) and\n  also accepts a version 2 API key.\nerrors:\n- status: 401\n  code: unauthorized\n- status: 403\n  code: insufficient_scope\n- status: 403\n  code: forbidden\n"
source_yaml_url: https://artifacts.apis.io/solidroad/authentication/solidroad-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Customer Experience
- Customer Service
- Training
- Learning and Development
- Simulation
- Coaching
---

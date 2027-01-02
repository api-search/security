---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: penguin-stats-io-account-api-openapi.yml
  format: yaml
  label: Penguin Statistics Account API
  slug: penguin-stats-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-account-api-openapi.yml
- filename: penguin-stats-io-eventperiod-api-openapi.yml
  format: yaml
  label: Penguin Statistics Event Period API
  slug: penguin-stats-io-eventperiod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-eventperiod-api-openapi.yml
- filename: penguin-stats-io-formula-api-openapi.yml
  format: yaml
  label: Penguin Statistics Formula API
  slug: penguin-stats-io-formula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-formula-api-openapi.yml
- filename: penguin-stats-io-frontendconfig-api-openapi.yml
  format: yaml
  label: Penguin Statistics Frontend Config API
  slug: penguin-stats-io-frontendconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-frontendconfig-api-openapi.yml
- filename: penguin-stats-io-item-api-openapi.yml
  format: yaml
  label: Penguin Statistics Item API
  slug: penguin-stats-io-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-item-api-openapi.yml
- filename: penguin-stats-io-notice-api-openapi.yml
  format: yaml
  label: Penguin Statistics Notice API
  slug: penguin-stats-io-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-notice-api-openapi.yml
- filename: penguin-stats-io-report-api-openapi.yml
  format: yaml
  label: Penguin Statistics Report API
  slug: penguin-stats-io-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-report-api-openapi.yml
- filename: penguin-stats-io-result-api-openapi.yml
  format: yaml
  label: Penguin Statistics Result API
  slug: penguin-stats-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-result-api-openapi.yml
- filename: penguin-stats-io-sitestats-api-openapi.yml
  format: yaml
  label: Penguin Statistics Site Stats API
  slug: penguin-stats-io-sitestats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-sitestats-api-openapi.yml
- filename: penguin-stats-io-stage-api-openapi.yml
  format: yaml
  label: Penguin Statistics Stage API
  slug: penguin-stats-io-stage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-stage-api-openapi.yml
- filename: penguin-stats-io-zone-api-openapi.yml
  format: yaml
  label: Penguin Statistics Zone API
  slug: penguin-stats-io-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-zone-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Penguin Statistics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penguin Statistics secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Penguin Statistics
provider_slug: penguin-stats-io
scheme_count: 1
schemes:
- in: header
  name: PenguinIDAuth
  parameter: Authorization
  sources:
  - openapi/penguin-stats-io-openapi.yml
  type: apiKey
slug: penguin-stats-io-authentication
source_filename: penguin-stats-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/penguin-stats-io-openapi.yml\n- https://penguin-stats.io/llms.txt\n- https://developer.penguin-stats.io/public-api/api-v2-instruction/matrix-api.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: PenguinIDAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/penguin-stats-io-openapi.yml\ndocs: https://developer.penguin-stats.io/public-api/api-v2-instruction/matrix-api.md\nanonymous_access:\n  read: true\n  evidence: 'llms.txt: \"Public REST API and remote MCP server to read the data, no key needed.\" Every GET data endpoint works without credentials; the MCP server requires no authentication.'\nnotes:\n- PenguinIDAuth (Authorization header) identifies a reporting user for drop submissions and personal matrices; the spec documents POST /PenguinStats/api/v2/users \"Login with PenguinID\" as the way a PenguinID\n  is issued (not exercised).\n- The matrix\
  \ docs say is_personal=true needs userID set in cookies.\n"
source_yaml_url: https://artifacts.apis.io/penguin-stats-io/authentication/penguin-stats-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Gaming
- Statistics
- Open Data
- Crowdsourcing
- MCP
- Arknights
---

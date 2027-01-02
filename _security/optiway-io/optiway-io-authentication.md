---
anonymous_access: true
api_key_in: []
api_specs:
- filename: optiway-io-openapi-generated.yml
  format: yaml
  label: Optiway API
  slug: optiway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optiway-io/openapi/_ae-authored/optiway-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Optiway Authentication
name_suffix: Authentication
oauth_flows: []
overview: Optiway declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Optiway
provider_slug: optiway-io
scheme_count: 2
schemes:
- api: Optiway API
  format: 'Authorization: Bearer opw_live_...'
  header: Authorization
  in: header
  issuance: Create an API key in the dashboard under Workspace settings -> API keys. Only the account owner can create keys. The key is shown once.
  key_prefix: opw_live_
  name: bearer
  revocation: Revoke it on the same page and it stops working right away.
  scheme: bearer
  scope: A key acts on behalf of your workspace.
  test_mode: null
  type: http
- api: Optiway Route Planner MCP Server
  name: none
  note: It is free, needs no API key or account (docs); anonymous initialize/tools/list returned 200 on 2026-12-25.
  source: https://optiway.io/developers#mcp
  type: none
slug: optiway-io-authentication
source_filename: optiway-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://optiway.io/developers#authentication\ndocs: https://optiway.io/developers#authentication\nschemes:\n- api: Optiway API\n  name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer opw_live_...'\n  key_prefix: opw_live_\n  issuance: Create an API key in the dashboard under Workspace settings -> API keys. Only the account owner can\n    create keys. The key is shown once.\n  scope: A key acts on behalf of your workspace.\n  revocation: Revoke it on the same page and it stops working right away.\n  test_mode: null\n- api: Optiway Route Planner MCP Server\n  name: none\n  type: none\n  note: It is free, needs no API key or account (docs); anonymous initialize/tools/list returned 200 on 2026-12-25.\n  source: https://optiway.io/developers#mcp\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/optiway-io/authentication/optiway-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Route Optimization
- Last Mile Delivery
- Logistics
- Dispatch
- Delivery Management
- MCP
---

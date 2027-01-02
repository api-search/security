---
anonymous_access: false
api_key_in: []
api_specs:
- filename: figuard-io-openapi-generated.yml
  format: yaml
  label: FiGuard API
  slug: figuard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figuard-io/openapi/_ae-authored/figuard-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FiGuard Authentication
name_suffix: Authentication
oauth_flows: []
overview: FiGuard declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FiGuard
provider_slug: figuard-io
scheme_count: 2
schemes:
- description: Tenant API key; every request except receipt display. Create via POST /api/v1/api-keys.
  header: X-Agent-Budget-Key
  in: header
  key_prefix: fg_live_
  name: ApiKeyAuth
  type: apiKey
- description: Budget session token, returned once at budget creation; required in addition on /api/v1/authorize.
  header: X-Session-Token
  in: header
  key_prefix: st_
  name: SessionToken
  type: apiKey
slug: figuard-io-authentication
source_filename: figuard-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: FiGuard authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/figuard/figuard-core/blob/main/docs/api-reference.md#authentication\ndocs: https://github.com/figuard/figuard-core/blob/main/docs/api-reference.md#authentication\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-Agent-Budget-Key\n  key_prefix: fg_live_\n  description: Tenant API key; every request except receipt display. Create via POST /api/v1/api-keys.\n- name: SessionToken\n  type: apiKey\n  in: header\n  header: X-Session-Token\n  key_prefix: st_\n  description: Budget session token, returned once at budget creation; required in addition on /api/v1/authorize.\n"
source_yaml_url: https://artifacts.apis.io/figuard-io/authentication/figuard-io-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Authorization
- Budgets
- Spend Management
- Open Source
- MCP
- Audit
---

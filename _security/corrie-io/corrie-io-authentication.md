---
anonymous_access: true
api_key_in: []
api_specs:
- filename: corrie-io-sites-api-openapi.yml
  format: yaml
  label: Corrie Sites API
  slug: corrie-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corrie-io/openapi/corrie-io-sites-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Corrie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Corrie declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Corrie
provider_slug: corrie-io
scheme_count: 3
schemes:
- api: Corrie Monitoring API
  bearer_format: crr_...
  description: Account API token from Settings. Starter and Pro plans only. Tokens start with crr_, are shown once and stored as a hash; creating a new token revokes the old one; a password reset also revokes it.
  in: header
  name: bearerToken
  query_allowed: false
  scheme: bearer
  type: http
- api: Corrie Config Pull API
  bearer_format: cfg_...
  description: The environment's cfg_ key sent as a bearer token. Keys in the query string aren't accepted. A key reads the current settings of one environment and nothing else.
  docs: https://config.corrie.io/docs/pull-api.md
  in: header
  name: configKey
  scheme: bearer
  type: http
- api: Corrie MCP server, public status JSON, badges, heartbeat ping URLs
  description: 'No token: the MCP server needs no auth; heartbeat URLs are themselves the secret.'
  name: none
  type: none
slug: corrie-io-authentication
source_filename: corrie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://corrie.io/docs/authentication.md\n- openapi/corrie-io-openapi.yml\n- https://config.corrie.io/docs/pull-api.md\ndocs: https://corrie.io/docs/authentication.md\nschemes:\n- name: bearerToken\n  type: http\n  scheme: bearer\n  bearer_format: crr_...\n  api: Corrie Monitoring API\n  description: Account API token from Settings. Starter and Pro plans only. Tokens start with crr_, are shown once and stored as a hash; creating a new token revokes the old one; a password reset also revokes it.\n  in: header\n  query_allowed: false\n- name: configKey\n  type: http\n  scheme: bearer\n  bearer_format: cfg_...\n  api: Corrie Config Pull API\n  description: The environment's cfg_ key sent as a bearer token. Keys in the query string aren't accepted. A key reads the current settings of one environment and nothing else.\n  in: header\n  docs: https://config.corrie.io/docs/pull-api.md\n- name: none\n  type: none\n  api: Corrie MCP\
  \ server, public status JSON, badges, heartbeat ping URLs\n  description: 'No token: the MCP server needs no auth; heartbeat URLs are themselves the secret.'\n"
source_yaml_url: https://artifacts.apis.io/corrie-io/authentication/corrie-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Website Monitoring
- Uptime
- Status Pages
- MCP
- Configuration Management
- Security Headers
- DevOps
---

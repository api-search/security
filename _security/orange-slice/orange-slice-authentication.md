---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orange-slice-openapi-generated.yml
  format: yaml
  label: Orange Slice API
  slug: orange-slice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-slice/openapi/_ae-authored/orange-slice-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Orange Slice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orange Slice declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orange Slice
provider_slug: orange-slice
scheme_count: 3
schemes:
- applies_to: POST /api/v1/run, CLI, SDK
  env_var: ORANGESLICE_API_KEY
  key_prefix: osk_
  name: api_key_bearer
  note: '''We store only a hash of each key, never the key itself. Each key has scopes, and you can revoke it at any time.'''
  scheme: bearer
  type: http
- applies_to: remote MCP server https://www.orangeslice.ai/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://www.orangeslice.ai/oauth/authorize
      scopes:
        mcp: MCP access
      tokenUrl: https://www.orangeslice.ai/api/mcp-oauth/token
  name: mcp_oauth
  pkce: S256
  registration_endpoint: https://www.orangeslice.ai/api/mcp-oauth/register
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: orangeslice CLI
  name: cli_device_link
  note: '''The orangeslice command shows a link. You approve it in your browser, and the link expires after ten minutes.'''
  type: device-link
slug: orange-slice-authentication
source_filename: orange-slice-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.orangeslice.ai/capabilities/work_email/skill.md\n- https://www.orangeslice.ai/security\n- https://www.orangeslice.ai/.well-known/oauth-authorization-server\n- https://www.orangeslice.ai/mcp\ndocs: https://www.orangeslice.ai/security\nschemes:\n- name: api_key_bearer\n  type: http\n  scheme: bearer\n  applies_to: POST /api/v1/run, CLI, SDK\n  key_prefix: osk_\n  env_var: ORANGESLICE_API_KEY\n  note: '''We store only a hash of each key, never the key itself. Each key has scopes, and you can revoke it at\n    any time.'''\n- name: mcp_oauth\n  type: oauth2\n  applies_to: remote MCP server https://www.orangeslice.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.orangeslice.ai/oauth/authorize\n      tokenUrl: https://www.orangeslice.ai/api/mcp-oauth/token\n      scopes:\n        mcp: MCP access\n  pkce: S256\n  registration_endpoint: https://www.orangeslice.ai/api/mcp-oauth/register\n\
  \  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n- name: cli_device_link\n  type: device-link\n  applies_to: orangeslice CLI\n  note: '''The orangeslice command shows a link. You approve it in your browser, and the link expires after ten\n    minutes.'''\n"
source_yaml_url: https://artifacts.apis.io/orange-slice/authentication/orange-slice-authentication.yml
summary_line: 3 schemes
tags:
- Company
- B2B Data
- Lead Enrichment
- Sales Prospecting
- Sales Intelligence
- AI Agents
- MCP
- CLI
---

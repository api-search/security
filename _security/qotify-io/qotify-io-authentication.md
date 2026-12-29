---
anonymous_access: true
api_key_in: []
api_specs:
- filename: qotify-io-markets-api-openapi.yml
  format: yaml
  label: Qotify Markets API
  slug: qotify-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-markets-api-openapi.yml
- filename: qotify-io-offers-api-openapi.yml
  format: yaml
  label: Qotify Offers API
  slug: qotify-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-offers-api-openapi.yml
- filename: qotify-io-strategy-templates-api-openapi.yml
  format: yaml
  label: Qotify Strategy Templates API
  slug: qotify-io-strategy-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-strategy-templates-api-openapi.yml
- filename: qotify-io-trial-link-api-openapi.yml
  format: yaml
  label: Qotify Trial Link API
  slug: qotify-io-trial-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-trial-link-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Qotify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qotify declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Qotify
provider_slug: qotify-io
scheme_count: 3
schemes:
- applies_to: Public API https://app.qotify.io/api/public/v1 and public MCP https://app.qotify.io/api/public/mcp
  description: '"Read-only access for AI agents. No key, no account and no payment." The OpenAPI declares no securitySchemes.'
  name: none
  type: none
- applies_to: Authenticated MCP server https://app.qotify.io/api/mcp (not covered by the public OpenAPI)
  description: '"Authentication: a personal bearer key. Keys expire after 30 days and can be revoked from Plugins." Keys are created under Plugins in the account menu; each key carries separate permissions for read access, bot changes and trading ("Trading is off unless you turn it on for a key").'
  env_var_example: QOTIFY_KEY
  expiry: 30 days
  header: Authorization
  in: header
  name: personal-bearer-key
  revocable: true
  scheme: bearer
  type: http
- applies_to: Authenticated MCP server https://app.qotify.io/api/mcp
  authorization_servers:
  - https://app.qotify.io
  description: The protected-resource metadata (RFC 9728) at /.well-known/oauth-protected-resource names authorization server https://app.qotify.io, bearer_methods_supported [header], and scopes_supported. The MCP page says "The ChatGPT app's own connector screen signs in with OAuth and does not accept a key yet."
  metadata: https://app.qotify.io/.well-known/oauth-protected-resource
  name: oauth2
  type: oauth2
slug: qotify-io-authentication
source_filename: qotify-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.qotify.io/api/public/v1\n- https://www.qotify.io/en/mcp\n- https://app.qotify.io/.well-known/oauth-protected-resource\ndocs: https://www.qotify.io/en/mcp\nname: Qotify authentication\nschemes:\n- name: none\n  type: none\n  applies_to: Public API https://app.qotify.io/api/public/v1 and public MCP https://app.qotify.io/api/public/mcp\n  description: '\"Read-only access for AI agents. No key, no account and no payment.\" The OpenAPI declares no securitySchemes.'\n- name: personal-bearer-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Authenticated MCP server https://app.qotify.io/api/mcp (not covered by the public OpenAPI)\n  description: '\"Authentication: a personal bearer key. Keys expire after 30 days and can be revoked from Plugins.\" Keys are created under Plugins in the account menu; each key carries separate permissions for read access, bot changes and trading (\"\
  Trading is off unless you turn it on for a key\").'\n  expiry: 30 days\n  revocable: true\n  env_var_example: QOTIFY_KEY\n- name: oauth2\n  type: oauth2\n  applies_to: Authenticated MCP server https://app.qotify.io/api/mcp\n  description: 'The protected-resource metadata (RFC 9728) at /.well-known/oauth-protected-resource names authorization server https://app.qotify.io, bearer_methods_supported [header], and scopes_supported. The MCP page says \"The ChatGPT app''s own connector screen signs in with OAuth and does not accept a key yet.\"'\n  authorization_servers:\n  - https://app.qotify.io\n  metadata: https://app.qotify.io/.well-known/oauth-protected-resource\nnote: Authentication, token and account endpoints were not called (probe-safety rule); this profile is read from the docs and the published well-known metadata only.\n"
source_yaml_url: https://artifacts.apis.io/qotify-io/authentication/qotify-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Trading
- Trading Bots
- Algorithmic Trading
- Cryptocurrency
- AI Agents
- MCP
- Financial Services
---

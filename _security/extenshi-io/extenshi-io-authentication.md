---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Extenshi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Extenshi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Extenshi
provider_slug: extenshi-io
scheme_count: 2
schemes:
- applies_to: Remote MCP connector https://mcp.extenshi.io/mcp
  authorization_url: https://mcp.extenshi.io/authorize
  flow: authorizationCode
  metadata: https://mcp.extenshi.io/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  scopes:
  - catalog.read
  - scan.run
  - project.read
  - project.write
  - evidence.write
  - hosted.write
  - pay.read
  - pay.write
  token_url: https://mcp.extenshi.io/token
  type: oauth2
- applies_to: '@extenshi/cli, @extenshi/mcp (local), @extenshi/guard; catalog and scan backends'
  config_file: ~/.extenshi/config.json
  env_var: EXTENSHI_API_KEY
  in: environment / config file
  key_prefix: ek_
  name: api_key
  type: apiKey
slug: extenshi-io-authentication
source_filename: extenshi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.extenshi.io/developers/scan-credits\ndocs: https://docs.extenshi.io/developers/mcp\nsummary: 'Two credentials: the hosted MCP connector uses OAuth 2.1 (authorization code + PKCE S256, account sign-in,\n  no API key); the CLI, local MCP server and Guard use an Extenshi API key (prefix ek_) obtained by `extenshi login`\n  browser pairing or created at dojo.extenshi.io/api-keys, supplied as EXTENSHI_API_KEY in CI. Up to 10 active keys,\n  each revocable; full value shown once.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://mcp.extenshi.io/authorize\n  token_url: https://mcp.extenshi.io/token\n  metadata: https://mcp.extenshi.io/.well-known/oauth-authorization-server\n  scopes:\n  - catalog.read\n  - scan.run\n  - project.read\n  - project.write\n  - evidence.write\n  - hosted.write\n  - pay.read\n  - pay.write\n  applies_to: Remote MCP connector https://mcp.extenshi.io/mcp\n\
  - name: api_key\n  type: apiKey\n  in: environment / config file\n  env_var: EXTENSHI_API_KEY\n  key_prefix: ek_\n  config_file: ~/.extenshi/config.json\n  applies_to: '@extenshi/cli, @extenshi/mcp (local), @extenshi/guard; catalog and scan backends'\n"
source_yaml_url: https://artifacts.apis.io/extenshi-io/authentication/extenshi-io-authentication.yml
summary_line: 2 schemes
tags:
- Browser Extension
- Security
- Developer Tools
- MCP
- CLI
- Catalog
- Agent Skills
- Chrome Extensions
---

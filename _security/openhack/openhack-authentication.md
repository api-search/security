---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenHack Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenHack declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenHack
provider_slug: openhack
scheme_count: 1
schemes:
- applies_to: https://mcp.openhack.com/mcp
  authorization_url: https://app.openhack.com/api/mcp/oauth/authorize
  bearer_methods:
  - header
  client_auth: none (public clients)
  evidence: https://app.openhack.com/.well-known/oauth-authorization-server (200) and https://mcp.openhack.com/.well-known/oauth-protected-resource/mcp (200)
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://app.openhack.com
  name: MCP OAuth
  note: 'Docs: "Do not paste a platform API key, CLI token, or scanner key into the configuration: the endpoint accepts MCP OAuth credentials issued through this sign-in flow."'
  pkce: S256
  registration_url: https://app.openhack.com/api/mcp/oauth/register
  revocation_url: https://app.openhack.com/api/mcp/oauth/revoke
  scopes:
  - mcp:read
  - mcp:write
  token_url: https://app.openhack.com/api/mcp/oauth/token
  type: oauth2
slug: openhack-authentication
source_filename: openhack-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: OpenHack authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://openhack.com/docs/mcp/installation\ndocs: https://openhack.com/docs/mcp/installation\nschemes:\n- name: MCP OAuth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://app.openhack.com\n  authorization_url: https://app.openhack.com/api/mcp/oauth/authorize\n  token_url: https://app.openhack.com/api/mcp/oauth/token\n  registration_url: https://app.openhack.com/api/mcp/oauth/register\n  revocation_url: https://app.openhack.com/api/mcp/oauth/revoke\n  client_auth: none (public clients)\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - mcp:read\n  - mcp:write\n  bearer_methods:\n  - header\n  applies_to: https://mcp.openhack.com/mcp\n  evidence: https://app.openhack.com/.well-known/oauth-authorization-server (200) and https://mcp.openhack.com/.well-known/oauth-protected-resource/mcp\n    (200)\n  note: 'Docs: \"Do not paste a platform API key,\
  \ CLI token, or scanner key into the configuration: the endpoint\n    accepts MCP OAuth credentials issued through this sign-in flow.\"'\nnon_interactive: false\nnote: The open-source CLI authenticates to third-party model providers (OpenAI, Anthropic, Morph, OpenAI-compatible\n  hosts) with their API keys; it does not use an OpenHack credential.\n"
source_yaml_url: https://artifacts.apis.io/openhack/authentication/openhack-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Application Security
- Vulnerability Management
- Penetration Testing
- AI Agents
- MCP
- Supply Chain Security
---

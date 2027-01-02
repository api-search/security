---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Watchfire by 1Alexander Authentication
name_suffix: Authentication
oauth_flows: []
overview: Watchfire by 1Alexander declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Watchfire by 1Alexander
provider_slug: 1alexander-ai
scheme_count: 2
schemes:
- authorization_url: https://watchfire.to/authorize
  dynamic_client_registration: true
  evidence: https://watchfire.to/.well-known/oauth-authorization-server
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://watchfire.to
  name: oauth2
  pkce: S256
  registration_url: https://watchfire.to/api/oauth/register
  revocation_url: https://watchfire.to/api/oauth/revoke
  scopes:
  - mcp:read
  - mcp:write
  - mcp:live
  token_url: https://watchfire.to/api/oauth/token
  type: oauth2
- evidence: https://1alexander.ai/watchfire/mcp.md
  header: 'Authorization: Bearer 1at_<key>'
  issued_at: https://1alexander.ai/watchfire/app/integrations
  key_prefix: 1at_
  name: workspace-api-key
  note: Created under Integrations in a Watchfire workspace; for clients that support custom headers.
  scheme: bearer
  type: http
slug: 1alexander-ai-authentication
source_filename: 1alexander-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Watchfire by 1Alexander authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://1alexander.ai/watchfire/mcp.md\n- https://watchfire.to/.well-known/oauth-authorization-server\n- https://watchfire.to/.well-known/oauth-protected-resource\ndocs: https://1alexander.ai/watchfire/mcp.md\nsummary: The hosted Watchfire MCP server uses OAuth 2.1 (authorization code + PKCE S256, dynamic client registration, public\n  clients with token_endpoint_auth_method none) or a workspace API key prefixed 1at_ sent as a bearer token. Discovery happens\n  via RFC 9728 protected-resource metadata advertised on a 401.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  dynamic_client_registration: true\n  issuer: https://watchfire.to\n  authorization_url: https://watchfire.to/authorize\n  token_url: https://watchfire.to/api/oauth/token\n  registration_url: https://watchfire.to/api/oauth/register\n  revocation_url: https://watchfire.to/api/oauth/revoke\n\
  \  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - mcp:read\n  - mcp:write\n  - mcp:live\n  evidence: https://watchfire.to/.well-known/oauth-authorization-server\n- name: workspace-api-key\n  type: http\n  scheme: bearer\n  key_prefix: 1at_\n  header: 'Authorization: Bearer 1at_<key>'\n  issued_at: https://1alexander.ai/watchfire/app/integrations\n  note: Created under Integrations in a Watchfire workspace; for clients that support custom headers.\n  evidence: https://1alexander.ai/watchfire/mcp.md\nnote: An identical authorization server is served under https://1alexander.ai/watchfire (issuer https://1alexander.ai/watchfire)\n  for the alternate endpoint https://1alexander.ai/watchfire/mcp.\n"
source_yaml_url: https://artifacts.apis.io/1alexander-ai/authentication/1alexander-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Answer Engine Optimization
- SEO
- Brand Monitoring
- MCP
- Marketing Analytics
---

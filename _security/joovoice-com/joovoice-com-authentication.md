---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
- apiKey
description: JooVoice supports two ways to authenticate an agent. OAuth 2.0 sign-in is the default for MCP clients. Agent keys, created by the account owner, cover apps that can send an API key but cannot complete the OAuth sign-in.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JooVoice Authentication
name_suffix: Authentication
oauth_flows: []
overview: JooVoice secures its APIs with oauth2 and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: JooVoice
provider_slug: joovoice-com
scheme_count: 2
schemes:
- authorizationUrl: https://app.joovoice.com/oauth/authorize
  clientAuthentication:
  - none
  deviceAuthorizationUrl: https://app.joovoice.com/oauth/device_authorization
  evidence: Use the authorization code flow with PKCE (S256).
  flows:
  - authorizationCode (PKCE S256)
  - deviceCode
  name: JooVoice OAuth
  registrationUrl: https://app.joovoice.com/oauth/register
  revocationUrl: https://app.joovoice.com/oauth/revoke
  scopes:
  - account:read
  - account:settings
  - tasks:read
  - tasks:prepare
  - tasks:answer
  - calls:end
  - tasks:approve
  source: https://joovoice.com/api
  tokenUrl: https://app.joovoice.com/oauth/token
  type: oauth2
- evidence: Your app adds MCP servers with an API key but can't do the OAuth sign-in? Use an agent key.
  headers:
  - 'Authorization: Bearer <key>'
  - 'X-API-Key: <key>'
  in: header
  issued_at: https://app.joovoice.com/connect/key
  name: JooVoice agent key
  source: https://joovoice.com/instructions.md
  type: apiKey
slug: joovoice-com-authentication
source_filename: joovoice-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://joovoice.com/api\n- https://joovoice.com/instructions.md\n- https://joovoice.com/facts\n- https://app.joovoice.com/.well-known/oauth-protected-resource/mcp\n- https://app.joovoice.com/.well-known/oauth-authorization-server\ndescription: JooVoice supports two ways to authenticate an agent. OAuth 2.0 sign-in is the default for MCP clients. Agent\n  keys, created by the account owner, cover apps that can send an API key but cannot complete the OAuth sign-in.\nsummary:\n  types:\n  - oauth2\n  - apiKey\n  default: oauth2\nschemes:\n- type: oauth2\n  name: JooVoice OAuth\n  flows:\n  - authorizationCode (PKCE S256)\n  - deviceCode\n  authorizationUrl: https://app.joovoice.com/oauth/authorize\n  tokenUrl: https://app.joovoice.com/oauth/token\n  deviceAuthorizationUrl: https://app.joovoice.com/oauth/device_authorization\n  registrationUrl: https://app.joovoice.com/oauth/register\n  revocationUrl: https://app.joovoice.com/oauth/revoke\n\
  \  clientAuthentication:\n  - none\n  scopes:\n  - account:read\n  - account:settings\n  - tasks:read\n  - tasks:prepare\n  - tasks:answer\n  - calls:end\n  - tasks:approve\n  evidence: Use the authorization code flow with PKCE (S256).\n  source: https://joovoice.com/api\n- type: apiKey\n  name: JooVoice agent key\n  in: header\n  headers:\n  - 'Authorization: Bearer <key>'\n  - 'X-API-Key: <key>'\n  issued_at: https://app.joovoice.com/connect/key\n  evidence: Your app adds MCP servers with an API key but can't do the OAuth sign-in? Use an agent key.\n  source: https://joovoice.com/instructions.md\nmetadata:\n  oauth_protected_resource: https://app.joovoice.com/.well-known/oauth-protected-resource/mcp\n  oauth_authorization_server: https://app.joovoice.com/.well-known/oauth-authorization-server\ndocs: https://joovoice.com/api#connect\n"
source_yaml_url: https://artifacts.apis.io/joovoice-com/authentication/joovoice-com-authentication.yml
summary_line: oauth2/apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- Voice
- Phone Calls
- Automation
- AI Agents
- MCP
---

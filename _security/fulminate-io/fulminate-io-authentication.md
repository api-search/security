---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Fulminate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fulminate declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Fulminate
provider_slug: fulminate-io
scheme_count: 4
schemes:
- authorization_endpoint: https://signin.fulminate.io/oauth2/authorize
  description: Sign-in is hosted by WorkOS, using OAuth 2.0 and OpenID Connect. Fulminate keeps no passwords.
  device_authorization_endpoint: https://signin.fulminate.io/oauth2/device_authorization
  discovery: https://signin.fulminate.io/.well-known/openid-configuration
  issuer: https://signin.fulminate.io
  name: Fulminate sign-in (WorkOS)
  pkce: S256
  type: oauth2
- openIdConnectUrl: https://signin.fulminate.io/.well-known/openid-configuration
  type: openIdConnect
- description: 'knowledge serve --auth-token / --auth-token-file: opaque machine bearer token presented on every request, bypassing the interactive browser login and the platform keychain.'
  name: machine bearer token
  scheme: bearer
  type: http
- description: 'CollectorService BeginCollect, SendRows and FinishCollect carry the graph''s token in Authorization: Bearer <token>; a token is provided once, by Fulminate Desktop (collector.proto).'
  name: collector graph token
  scheme: bearer
  type: http
slug: fulminate-io-authentication
source_filename: fulminate-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://fulminate.io/security\n- https://fulminate.io/docs/sign-in.md\n- https://fulminate.io/.well-known/oauth-protected-resource\n- https://signin.fulminate.io/.well-known/openid-configuration\n- https://fulminate.io/docs/reference/cli.md\ndocs: https://fulminate.io/docs/sign-in.md\nschemes:\n- type: oauth2\n  name: Fulminate sign-in (WorkOS)\n  description: Sign-in is hosted by WorkOS, using OAuth 2.0 and OpenID Connect. Fulminate keeps no passwords.\n  issuer: https://signin.fulminate.io\n  authorization_endpoint: https://signin.fulminate.io/oauth2/authorize\n  device_authorization_endpoint: https://signin.fulminate.io/oauth2/device_authorization\n  pkce: S256\n  discovery: https://signin.fulminate.io/.well-known/openid-configuration\n- type: openIdConnect\n  openIdConnectUrl: https://signin.fulminate.io/.well-known/openid-configuration\n- type: http\n  scheme: bearer\n  name: machine bearer token\n  description: 'knowledge\
  \ serve --auth-token / --auth-token-file: opaque machine bearer token presented on every request, bypassing the interactive browser login and the platform keychain.'\n- type: http\n  scheme: bearer\n  name: collector graph token\n  description: 'CollectorService BeginCollect, SendRows and FinishCollect carry the graph''s token in Authorization: Bearer <token>; a token is provided once, by Fulminate Desktop (collector.proto).'\nnote: The protected-resource document names resource https://fulminate.io/mcp with authorization server https://signin.fulminate.io; that resource URL returned 404 on 2026-12-25.\n"
source_yaml_url: https://artifacts.apis.io/fulminate-io/authentication/fulminate-io-authentication.yml
summary_line: 4 schemes
tags:
- AI Agents
- Coding Agents
- Developer Tools
- MCP
- Knowledge Graph
- Agent Orchestration
- gRPC
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AdTAO Authentication
name_suffix: Authentication
oauth_flows: []
overview: AdTAO declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AdTAO
provider_slug: adtao-io
scheme_count: 2
schemes:
- authorization_server_metadata: https://mcp.adtao.io/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.adtao.io
  name: AdTAO sign-in (MCP authorization)
  note: Used when connecting from Claude web/Desktop as a custom connector; the sign-in page asks whether the AI may propose changes (unticked = read-only).
  pkce: S256
  protected_resource_metadata: https://mcp.adtao.io/.well-known/oauth-protected-resource
  scopes:
  - read
  - write
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- format: adtao_ followed by 48 characters (54 total)
  header: Authorization
  in: header
  name: API key
  note: Created in Settings -> Security & Privacy -> API Access; shown once, only a hash is stored; available on every plan; proposes changes only if created with write access.
  scheme: bearer
  type: http
slug: adtao-io-authentication
source_filename: adtao-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AdTAO authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://adtao.io/mcp/access\ndocs: https://adtao.io/mcp/quickstart\nschemes:\n- type: oauth2\n  name: AdTAO sign-in (MCP authorization)\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  issuer: https://mcp.adtao.io\n  authorization_server_metadata: https://mcp.adtao.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.adtao.io/.well-known/oauth-protected-resource\n  scopes:\n  - read\n  - write\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  note: Used when connecting from Claude web/Desktop as a custom connector; the sign-in page asks whether the AI may propose changes (unticked\n    = read-only).\n- type: http\n  scheme: bearer\n  name: API key\n  in: header\n  header: Authorization\n  format: adtao_ followed by 48 characters (54 total)\n  note: Created in Settings -> Security & Privacy\
  \ -> API Access; shown once, only a hash is stored; available on every plan; proposes changes\n    only if created with write access.\napproval_step: Executing a staged change additionally requires a one-time approval code from a signed-in person (works once, for 15 minutes).\n"
source_yaml_url: https://artifacts.apis.io/adtao-io/authentication/adtao-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Advertising
- Google Ads
- PPC
- MCP
- AI Agents
- Marketing
---

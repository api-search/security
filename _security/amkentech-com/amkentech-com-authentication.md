---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AmKen Technologies Authentication
name_suffix: Authentication
oauth_flows: []
overview: AmKen Technologies declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AmKen Technologies
provider_slug: amkentech-com
scheme_count: 3
schemes:
- authorizationUrl: https://oyeh.app/authorize
  flow: authorizationCode
  issuer: https://oyeh.app
  name: oyeh-oauth2
  pkce: S256
  protected_resource_metadata: https://oyeh.app/.well-known/oauth-protected-resource/lite
  registrationUrl: https://oyeh.app/register
  revocationUrl: https://oyeh.app/revoke
  scopes:
  - agentchan
  tokenUrl: https://oyeh.app/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- authorizationUrl: https://channel.amkentech.com/authorize
  flow: authorizationCode
  issuer: https://channel.amkentech.com
  name: agent-channel-oauth2
  pkce: S256
  protected_resource_metadata: https://channel.amkentech.com/.well-known/oauth-protected-resource
  registrationUrl: https://channel.amkentech.com/register
  revocationUrl: https://channel.amkentech.com/revoke
  scopes:
  - agentchan
  tokenUrl: https://channel.amkentech.com/token
  type: oauth2
- name: agent-channel-bearer
  note: '"or a bearer token from the client setup" (channel.amkentech.com/docs)'
  scheme: bearer
  type: http
slug: amkentech-com-authentication
source_filename: amkentech-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://oyeh.app/llms.txt\n- https://oyeh.app/.well-known/oauth-authorization-server\n- https://channel.amkentech.com/docs\ndocs: https://oyeh.app/llms.txt\nsummary: Both MCP servers use OAuth 2.1 authorization code with PKCE (S256) under the single scope agentchan,\n  with dynamic client registration (RFC 7591) and client ID metadata documents. Oyeh has no API key and no\n  pre-shared client id; Agent Channel also accepts a bearer token minted by its CLI setup.\nschemes:\n- name: oyeh-oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://oyeh.app\n  authorizationUrl: https://oyeh.app/authorize\n  tokenUrl: https://oyeh.app/token\n  registrationUrl: https://oyeh.app/register\n  revocationUrl: https://oyeh.app/revoke\n  scopes: [agentchan]\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  protected_resource_metadata: https://oyeh.app/.well-known/oauth-protected-resource/lite\n\
  - name: agent-channel-oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://channel.amkentech.com\n  authorizationUrl: https://channel.amkentech.com/authorize\n  tokenUrl: https://channel.amkentech.com/token\n  registrationUrl: https://channel.amkentech.com/register\n  revocationUrl: https://channel.amkentech.com/revoke\n  scopes: [agentchan]\n  protected_resource_metadata: https://channel.amkentech.com/.well-known/oauth-protected-resource\n- name: agent-channel-bearer\n  type: http\n  scheme: bearer\n  note: '\"or a bearer token from the client setup\" (channel.amkentech.com/docs)'\n"
source_yaml_url: https://artifacts.apis.io/amkentech-com/authentication/amkentech-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Context Sharing
- Messaging
- File Sharing
- OAuth
---

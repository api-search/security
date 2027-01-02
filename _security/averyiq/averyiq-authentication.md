---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: AveryIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: AveryIQ declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AveryIQ
provider_slug: averyiq
scheme_count: 1
schemes:
- bearer_methods:
  - header
  description: OAuth 2.0 authorization code grant with PKCE (S256) and refresh tokens, issued by https://averyiq.app. Public clients (token_endpoint_auth_methods_supported ["none"]); dynamic client registration endpoint advertised. Bearer token sent in the Authorization header.
  flows:
    authorizationCode:
      authorizationUrl: https://averyiq.app/oauth/authorize
      refreshUrl: https://averyiq.app/oauth/token
      scopes:
        crm: Access to the user's AveryIQ database (contacts, homes, deals, open houses, client events).
        offline_access: Refresh-token issuance.
      tokenUrl: https://averyiq.app/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: averyiq_oauth
  pkce: S256
  registration_endpoint: https://averyiq.app/oauth/register
  type: oauth2
  user_sign_in: Email one-time code ("type your email, click Email me a code, then type the 6-digit code from the email and click Sign in"), then a consent screen showing the account email and a Connect button.
slug: averyiq-authentication
source_filename: averyiq-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://averyiq.app/.well-known/oauth-authorization-server\ndocs: https://averyiq.com/help/connect-claude\nsurface: AveryIQ MCP server (https://averyiq.app/mcp). No REST OpenAPI is published; this profile is read from the provider's published OAuth discovery documents (GET) and its connector help pages.\nschemes:\n- name: averyiq_oauth\n  type: oauth2\n  description: OAuth 2.0 authorization code grant with PKCE (S256) and refresh tokens, issued by https://averyiq.app. Public clients (token_endpoint_auth_methods_supported [\"none\"]); dynamic client registration endpoint advertised. Bearer token sent in the Authorization header.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://averyiq.app/oauth/authorize\n      tokenUrl: https://averyiq.app/oauth/token\n      refreshUrl: https://averyiq.app/oauth/token\n      scopes:\n        crm: Access to the user's AveryIQ database (contacts, homes, deals, open houses, client\
  \ events).\n        offline_access: Refresh-token issuance.\n  pkce: S256\n  grant_types: [authorization_code, refresh_token]\n  registration_endpoint: https://averyiq.app/oauth/register\n  bearer_methods: [header]\n  user_sign_in: Email one-time code (\"type your email, click Email me a code, then type the 6-digit code from the email and click Sign in\"), then a consent screen showing the account email and a Connect button.\nevidence:\n- url: https://averyiq.app/.well-known/oauth-protected-resource/mcp\n  status: 200\n  note: 'resource https://averyiq.app/mcp, authorization_servers [https://averyiq.app], scopes_supported [crm], bearer_methods_supported [header]'\n- url: https://averyiq.app/.well-known/oauth-authorization-server\n  status: 200\n  note: grant_types authorization_code+refresh_token, code_challenge S256, token_endpoint_auth_methods none, scopes crm+offline_access\n- url: https://averyiq.com/help/connect-claude\n  status: 200\n- url: https://averyiq.com/help/connect-chatgpt\n\
  \  status: 200\nnote: Token, authorize and register endpoints were NOT called (probe-safety rules); only the published well-known documents were fetched.\n"
source_yaml_url: https://artifacts.apis.io/averyiq/authentication/averyiq-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- CRM
- Artificial Intelligence
- AI Assistant
- Lead Generation
- Sales Follow-Up
- Y Combinator
---

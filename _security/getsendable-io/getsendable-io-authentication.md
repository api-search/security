---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sendable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sendable declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sendable
provider_slug: getsendable-io
scheme_count: 1
schemes:
- applies_to: https://app.getsendable.io/api/mcp
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.getsendable.io/api/auth/oauth2/authorize
      refreshUrl: https://app.getsendable.io/api/auth/oauth2/token
      scopes:
        email: Email address
        offline_access: Refresh tokens
        openid: OpenID Connect sign-in
        profile: Basic profile
      tokenUrl: https://app.getsendable.io/api/auth/oauth2/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  introspection_endpoint: https://app.getsendable.io/api/auth/oauth2/introspect
  issuer: https://app.getsendable.io/api/auth
  jwks_uri: https://app.getsendable.io/api/auth/jwks
  name: SendableOAuth
  note: Endpoints read from the published authorization-server metadata; none of them were called. Users choose a team and click Allow; the consent screen names the site that receives access ("Access goes to") and flags unrecognized apps as "Unverified app".
  registration_endpoint: https://app.getsendable.io/api/auth/oauth2/register
  revocation_endpoint: https://app.getsendable.io/api/auth/oauth2/revoke
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: getsendable-io-authentication
source_filename: getsendable-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.getsendable.io/.well-known/oauth-authorization-server\n- https://app.getsendable.io/.well-known/oauth-protected-resource/api/mcp\n- https://docs.getsendable.io/integrations/mcp\ndocs: https://docs.getsendable.io/integrations/mcp\nsummary: Sendable has no public REST API; its only programmatic surface is the remote MCP server at https://app.getsendable.io/api/mcp, protected by OAuth 2.1 (authorization code + PKCE) against the Sendable login, with dynamic client registration and client ID metadata documents supported.\nschemes:\n- name: SendableOAuth\n  type: oauth2\n  applies_to: https://app.getsendable.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.getsendable.io/api/auth/oauth2/authorize\n      tokenUrl: https://app.getsendable.io/api/auth/oauth2/token\n      refreshUrl: https://app.getsendable.io/api/auth/oauth2/token\n      scopes:\n        openid: OpenID Connect sign-in\n\
  \        profile: Basic profile\n        email: Email address\n        offline_access: Refresh tokens\n  issuer: https://app.getsendable.io/api/auth\n  jwks_uri: https://app.getsendable.io/api/auth/jwks\n  registration_endpoint: https://app.getsendable.io/api/auth/oauth2/register\n  introspection_endpoint: https://app.getsendable.io/api/auth/oauth2/introspect\n  revocation_endpoint: https://app.getsendable.io/api/auth/oauth2/revoke\n  grant_types_supported: [authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [none, client_secret_basic, client_secret_post, private_key_jwt]\n  client_id_metadata_document_supported: true\n  bearer_methods_supported: [header]\n  note: Endpoints read from the published authorization-server metadata; none of them were called. Users choose a team and click Allow; the consent screen names the site that receives access (\"Access goes to\") and flags unrecognized apps as \"Unverified app\".\n"
source_yaml_url: https://artifacts.apis.io/getsendable-io/authentication/getsendable-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- LinkedIn
- Sales Prospecting
- Lead Generation
- Sales Automation
- Buying Signals
- MCP
- Outreach
---

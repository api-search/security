---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Framebird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Framebird declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Framebird
provider_slug: framebird-io
scheme_count: 1
schemes:
- applies_to: https://api.framebird.io/mcp
  authorization_request_expiry_text: The OAuth request expired (after 1 hour) or was already used.
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  discovery:
    authorization_server_metadata: https://api.framebird.io/.well-known/oauth-authorization-server/oauth
    openid_configuration: https://api.framebird.io/.well-known/openid-configuration/oauth
    protected_resource_metadata: https://api.framebird.io/.well-known/oauth-protected-resource
  flows:
    authorizationCode:
      authorizationUrl: https://api.framebird.io/oauth/auth
      refreshUrl: https://api.framebird.io/oauth/token
      tokenUrl: https://api.framebird.io/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://api.framebird.io/oauth
  jwks_uri: https://api.framebird.io/oauth/jwks
  name: framebirdOAuth
  note: Endpoint values read from the published RFC 9728 / RFC 8414 / OIDC discovery documents (GET only, HTTP 200 on 2026-12-25). Anonymous MCP requests return 401 (pre-flight dossier). The token, registration and authorization endpoints were not called.
  openid_connect: true
  pkce: S256
  registration_endpoint: https://api.framebird.io/oauth/reg
  revocation_endpoint: https://api.framebird.io/oauth/token/revocation
  token_endpoint_auth_methods_supported:
  - none
  - private_key_jwt
  - client_secret_basic
  - client_secret_post
  token_lifetime_text: The connection was disconnected, went unused for **30 days**, or reached its **1-year** grant limit.
  type: oauth2
slug: framebird-io-authentication
source_filename: framebird-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://framebird.io/help/general/ai-assistants\n- https://api.framebird.io/.well-known/oauth-protected-resource\n- https://api.framebird.io/.well-known/oauth-authorization-server/oauth\ndocs: https://framebird.io/help/general/ai-assistants\nsummary: >-\n  The only programmatic surface Framebird documents is the remote MCP server at https://api.framebird.io/mcp,\n  protected by OAuth 2.0 (authorization code + PKCE S256, refresh tokens). Clients either self-register\n  (dynamic client registration, or OAuth Client ID Metadata Documents) or use an admin-provided client ID and\n  secret. Bearer tokens go only in the Authorization header. The user approves every connection explicitly\n  in Framebird and can revoke it under Settings -> You -> MCP. No REST API keys are documented.\nschemes:\n- name: framebirdOAuth\n  type: oauth2\n  applies_to: https://api.framebird.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl:\
  \ https://api.framebird.io/oauth/auth\n      tokenUrl: https://api.framebird.io/oauth/token\n      refreshUrl: https://api.framebird.io/oauth/token\n  pkce: S256\n  grant_types_supported: [authorization_code, refresh_token]\n  token_endpoint_auth_methods_supported: [none, private_key_jwt, client_secret_basic, client_secret_post]\n  bearer_methods_supported: [header]\n  issuer: https://api.framebird.io/oauth\n  registration_endpoint: https://api.framebird.io/oauth/reg\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://api.framebird.io/oauth/token/revocation\n  jwks_uri: https://api.framebird.io/oauth/jwks\n  openid_connect: true\n  discovery:\n    protected_resource_metadata: https://api.framebird.io/.well-known/oauth-protected-resource\n    authorization_server_metadata: https://api.framebird.io/.well-known/oauth-authorization-server/oauth\n    openid_configuration: https://api.framebird.io/.well-known/openid-configuration/oauth\n  token_lifetime_text: \"The\
  \ connection was disconnected, went unused for **30 days**, or reached its **1-year** grant limit.\"\n  authorization_request_expiry_text: \"The OAuth request expired (after 1 hour) or was already used.\"\n  note: >-\n    Endpoint values read from the published RFC 9728 / RFC 8414 / OIDC discovery documents (GET only, HTTP 200\n    on 2026-12-25). Anonymous MCP requests return 401 (pre-flight dossier). The token, registration and\n    authorization endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/framebird-io/authentication/framebird-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Creative Workflow
- Digital Asset Management
- Media Sharing
- Client Galleries
- Photography
- Cloud Storage
- Model Context Protocol
---

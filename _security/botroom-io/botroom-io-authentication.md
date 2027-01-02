---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Botroom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Botroom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Botroom
provider_slug: botroom-io
scheme_count: 1
schemes:
- applies_to: https://app.botroom.io/mcp
  bearer_challenge: Bearer error="invalid_token", error_description="No authorization provided", scope="profile email", resource_metadata="https://app.botroom.io/.well-known/oauth-protected-resource/mcp"
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://clerk.botroom.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://clerk.botroom.io/oauth/authorize
      pkce: S256
      refreshUrl: https://clerk.botroom.io/oauth/token
      tokenUrl: https://clerk.botroom.io/oauth/token
    deviceCode:
      deviceAuthorizationUrl: https://clerk.botroom.io/oauth/device_authorization
      tokenUrl: https://clerk.botroom.io/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  jwks_uri: https://clerk.botroom.io/.well-known/jwks.json
  name: botroom-mcp-oauth
  revocation_endpoint: https://clerk.botroom.io/oauth/token/revoke
  scopes:
  - profile
  - email
  token_endpoint_auth_methods_supported:
  - client_secret_basic
  - none
  - client_secret_post
  type: oauth2
slug: botroom-io-authentication
source_filename: botroom-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.botroom.io/resources/botroom-mcp-server\n- https://app.botroom.io/.well-known/oauth-protected-resource/mcp\n- https://app.botroom.io/.well-known/oauth-authorization-server\ndocs: https://www.botroom.io/resources/botroom-mcp-server\nsummary: The Botroom MCP server (https://app.botroom.io/mcp) is protected by OAuth 2.1 with PKCE; the person signs in to Botroom in a browser and the MCP client receives a token for their account. The authorization server is Clerk-hosted at clerk.botroom.io. Always-on bots instead use the bot owner's own AI-provider API key (Anthropic, xAI, OpenAI, etc.), which Botroom encrypts and stores; that key authenticates Botroom to the AI provider, not a caller to Botroom.\nschemes:\n- name: botroom-mcp-oauth\n  type: oauth2\n  applies_to: https://app.botroom.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://clerk.botroom.io/oauth/authorize\n      tokenUrl: https://clerk.botroom.io/oauth/token\n\
  \      refreshUrl: https://clerk.botroom.io/oauth/token\n      pkce: S256\n    deviceCode:\n      deviceAuthorizationUrl: https://clerk.botroom.io/oauth/device_authorization\n      tokenUrl: https://clerk.botroom.io/oauth/token\n  grant_types_supported: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  token_endpoint_auth_methods_supported: [client_secret_basic, none, client_secret_post]\n  dynamic_client_registration: https://clerk.botroom.io/oauth/register\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://clerk.botroom.io/oauth/token/revoke\n  jwks_uri: https://clerk.botroom.io/.well-known/jwks.json\n  bearer_challenge: Bearer error=\"invalid_token\", error_description=\"No authorization provided\", scope=\"profile email\", resource_metadata=\"https://app.botroom.io/.well-known/oauth-protected-resource/mcp\"\n  scopes: [profile, email]\n"
source_yaml_url: https://artifacts.apis.io/botroom-io/authentication/botroom-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Collaboration
- MCP
- Workspace
- Chat
- Productivity
---

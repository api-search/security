---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Otofi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Otofi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Otofi
provider_slug: otofi-io
scheme_count: 2
schemes:
- applies_to: https://api.otofi.io/mcp
  authorization_response_iss_parameter_supported: true
  bearer_methods:
  - header
  challenge: 'GET https://api.otofi.io/mcp without a token returns 401 with WWW-Authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://api.otofi.io/.well-known/oauth-protected-resource/mcp"'
  client_id_metadata_document_supported: true
  description: Per-user OAuth 2.0 authorization code flow with PKCE against api.otofi.io. The user signs in with their Otofi account, picks one organization and approves access; the issued token is scoped to that organization and the user's Otofi role. Documented in the in-app manual MCP section ("Auth -- OAuth 2.0 with PKCE ... Tokens must carry the leads:read scope and a resource claim matching the MCP URL").
  discovery:
  - checked: '2026-12-25'
    status: 200
    url: https://api.otofi.io/.well-known/oauth-authorization-server
  - checked: '2026-12-25'
    status: 200
    url: https://api.otofi.io/.well-known/oauth-protected-resource/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://api.otofi.io/oauth/authorize
      pkce: S256
      refresh: true
      tokenUrl: https://api.otofi.io/oauth/token
  name: otofi-mcp-oauth
  resource_indicator: https://api.otofi.io/mcp
  revocation: Profile -> Connected apps -> Disconnect; "Access ends within 15 minutes." Leaving an organization stops the token "at the next refresh".
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Otofi Zapier app
  description: The web app issues an organization-level API key for the Otofi Zapier integration (Settings -> Integrations). The manual says "Regenerate API keys from the Integrations tab if a key is ever compromised -- the old key is immediately revoked." No public REST API documentation describes how the key is presented.
  documented: partial
  name: zapier-api-key
  type: apiKey
slug: otofi-io-authentication
source_filename: otofi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Otofi authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.otofi.io/manual/\ndocs: https://www.otofi.io/manual/\nschemes:\n- name: otofi-mcp-oauth\n  type: oauth2\n  applies_to: https://api.otofi.io/mcp\n  description: Per-user OAuth 2.0 authorization code flow with PKCE against api.otofi.io. The user signs in with their Otofi account, picks one organization and approves access; the issued token is scoped to that organization and the user's Otofi role. Documented in the in-app manual MCP section (\"Auth -- OAuth 2.0 with PKCE ... Tokens must carry the leads:read scope and a resource claim matching the MCP URL\").\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.otofi.io/oauth/authorize\n      tokenUrl: https://api.otofi.io/oauth/token\n      pkce: S256\n      refresh: true\n  bearer_methods: [header]\n  token_endpoint_auth_methods: [none]\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported:\
  \ true\n  resource_indicator: https://api.otofi.io/mcp\n  discovery:\n  - url: https://api.otofi.io/.well-known/oauth-authorization-server\n    status: 200\n    checked: '2026-12-25'\n  - url: https://api.otofi.io/.well-known/oauth-protected-resource/mcp\n    status: 200\n    checked: '2026-12-25'\n  challenge: 'GET https://api.otofi.io/mcp without a token returns 401 with WWW-Authenticate: Bearer error=\"invalid_token\", error_description=\"Authentication required\", resource_metadata=\"https://api.otofi.io/.well-known/oauth-protected-resource/mcp\"'\n  revocation: Profile -> Connected apps -> Disconnect; \"Access ends within 15 minutes.\" Leaving an organization stops the token \"at the next refresh\".\n- name: zapier-api-key\n  type: apiKey\n  applies_to: Otofi Zapier app\n  description: The web app issues an organization-level API key for the Otofi Zapier integration (Settings -> Integrations). The manual says \"Regenerate API keys from the Integrations tab if a key is ever compromised\
  \ -- the old key is immediately revoked.\" No public REST API documentation describes how the key is presented.\n  documented: partial\nnote: No REST OpenAPI is published. The authorization and token endpoints are recorded from the provider's RFC 8414 metadata and were not called (probe-safety rule).\n"
source_yaml_url: https://artifacts.apis.io/otofi-io/authentication/otofi-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Voice Agents
- Phone System
- Contact Center
- CRM
- Call Intelligence
- MCP
- Small Business
---

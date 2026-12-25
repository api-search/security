---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: producera.im Authentication
name_suffix: Authentication
oauth_flows: []
overview: producera.im declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: producera.im
provider_slug: producera-im
scheme_count: 2
schemes:
- applies_to:
  - https://producera.im/api/v1/songs
  - https://producera.im/mcp
  description: 'API key created in Settings → API keys, passed as "Authorization: Bearer sk_…". One key serves both the MCP server and the REST API and spends the account''s credits.'
  evidence: 'Make an API key in Settings and pass it in the header "Authorization: Bearer sk_…". One key serves both the MCP server and the REST API, and it spends this account''s credits.'
  key_prefix: sk_
  name: apiKeyBearer
  revocation: Delete the key in Settings → API keys (https://producera.im/settings/apikeys).
  scheme: bearer
  type: http
- applies_to:
  - https://producera.im/mcp
  authorization_endpoint: https://producera.im/api/auth/mcp/authorize
  description: The client's first request gets a 401 linking to the OAuth metadata; the client registers, opens a PKCE sign-in, the user approves on a consent screen, and the token is scoped to https://producera.im/mcp alone. Revocable in Settings → Connected apps.
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://producera.im
  name: mcpOAuth
  observed: Metadata read via GET on 2026-12-24 (both well-known documents 200 application/json). The authorize/token/register endpoints were NOT called.
  pkce: S256
  registration: dynamic client registration (registration_endpoint published) and Client ID Metadata Documents (client_id_metadata_document_supported true)
  resource: https://producera.im/mcp
  revocation_endpoint: https://producera.im/api/auth/mcp/revoke
  scopes_supported:
  - openid
  - profile
  - email
  - offline_access
  token_endpoint: https://producera.im/api/auth/mcp/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: producera-im-authentication
source_filename: producera-im-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://producera.im/mcp-server\n- https://producera.im/support\n- https://producera.im/.well-known/oauth-authorization-server\n- https://producera.im/.well-known/oauth-protected-resource\ndocs: https://producera.im/mcp-server\nnote: No OpenAPI is published (GET /api/v1, /openapi.json and /api/v1/openapi.json all 404 on 2026-12-24), so this profile is read from the docs and the live OAuth metadata documents, not derived from a contract.\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: 'API key created in Settings → API keys, passed as \"Authorization: Bearer sk_…\". One key serves both the MCP server and the REST API and spends the account''s credits.'\n  key_prefix: sk_\n  applies_to: [https://producera.im/api/v1/songs, https://producera.im/mcp]\n  evidence: 'Make an API key in Settings and pass it in the header \"Authorization: Bearer sk_…\". One key serves both the MCP server and the REST\
  \ API, and it spends this account''s credits.'\n  revocation: Delete the key in Settings → API keys (https://producera.im/settings/apikeys).\n- name: mcpOAuth\n  type: oauth2\n  flows: [authorization_code]\n  pkce: S256\n  applies_to: [https://producera.im/mcp]\n  issuer: https://producera.im\n  authorization_endpoint: https://producera.im/api/auth/mcp/authorize\n  token_endpoint: https://producera.im/api/auth/mcp/token\n  revocation_endpoint: https://producera.im/api/auth/mcp/revoke\n  registration: dynamic client registration (registration_endpoint published) and Client ID Metadata Documents (client_id_metadata_document_supported true)\n  grant_types: [authorization_code, refresh_token]\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  scopes_supported: [openid, profile, email, offline_access]\n  resource: https://producera.im/mcp\n  description: The client's first request gets a 401 linking to the OAuth metadata; the client registers, opens a PKCE sign-in,\
  \ the user approves on a consent screen, and the token is scoped to https://producera.im/mcp alone. Revocable in Settings → Connected apps.\n  observed: 'Metadata read via GET on 2026-12-24 (both well-known documents 200 application/json). The authorize/token/register endpoints were NOT called.'\n"
source_yaml_url: https://artifacts.apis.io/producera-im/authentication/producera-im-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Music
- AI Music Generation
- Audio
- Instrumentals
- Beat Making
- MCP
- REST API
---

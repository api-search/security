---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cigro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cigro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cigro
provider_slug: cigro-io
scheme_count: 1
schemes:
- applies_to: https://v2.cigro.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://v2.cigro.io/oauth/authorize
      refreshUrl: https://v2.cigro.io/oauth/token
      tokenUrl: https://v2.cigro.io/oauth/token
  name: cigroOAuth
  note: No API keys; access is scoped to one workspace chosen at consent and can be revoked by workspace owners under Settings > AI App Connections. Refresh tokens rotate.
  pkce: S256 (required)
  registration_endpoint: https://v2.cigro.io/oauth/register
  revocation_endpoint: https://v2.cigro.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: cigro-io-authentication
source_filename: cigro-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://v2.cigro.io/.well-known/oauth-protected-resource/mcp\n- https://v2.cigro.io/.well-known/oauth-authorization-server\n- https://raw.githubusercontent.com/cigro-io/cigro-mcp/main/docs/llms-full.txt\ndocs: https://www.cigro.io/en/mcp\nschemes:\n- name: cigroOAuth\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://v2.cigro.io/oauth/authorize\n      tokenUrl: https://v2.cigro.io/oauth/token\n      refreshUrl: https://v2.cigro.io/oauth/token\n  pkce: S256 (required)\n  registration_endpoint: https://v2.cigro.io/oauth/register\n  revocation_endpoint: https://v2.cigro.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  client_id_metadata_document_supported: true\n  applies_to: https://v2.cigro.io/mcp\n  note: No API keys; access is scoped to one workspace chosen at consent and can be revoked by workspace\
  \ owners under Settings > AI App Connections. Refresh tokens rotate.\nsummary: OAuth 2.1 authorization code + PKCE S256 with DCR and CIMD for the remote MCP server; unauthenticated requests get 401 with WWW-Authenticate resource_metadata.\n"
source_yaml_url: https://artifacts.apis.io/cigro-io/authentication/cigro-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Commerce
- Analytics
- MCP
- South Korea
- Advertising
- Profitability
- Business Intelligence
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nitro Clips Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nitro Clips declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nitro Clips
provider_slug: nitroclips-io
scheme_count: 1
schemes:
- applies_to: https://mcp.nitroclips.io/mcp
  bearer_methods:
  - header
  dpop_signing_alg_values_supported:
  - EdDSA
  - ES256
  - ES512
  - PS256
  - RS256
  flows:
    authorizationCode:
      authorizationUrl: https://app.nitroclips.io/api/auth/oauth2/authorize
      refreshUrl: https://app.nitroclips.io/api/auth/oauth2/token
      scopes:
        nitroclips:create: Import/upload videos, render clips, edit projects, and run AI generation/dubbing/cleanup tools.
        nitroclips:read: Read your account balance, videos, clips, transcripts, creations, and download links.
        offline_access: Refresh tokens
      tokenUrl: https://app.nitroclips.io/api/auth/oauth2/token
  issuer: https://app.nitroclips.io/api/auth
  jwks_uri: https://app.nitroclips.io/api/auth/jwks
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://app.nitroclips.io/api/auth/oauth2/register
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: nitroclips-io-authentication
source_filename: nitroclips-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.nitroclips.io/.well-known/oauth-protected-resource/mcp\n- https://app.nitroclips.io/api/auth/.well-known/oauth-authorization-server\n- https://nitroclips.io/mcp.md\n- https://github.com/nitroclips/nitroclips-mcp\ndocs: https://nitroclips.io/mcp/\nsummary: The hosted MCP server is protected with OAuth 2.0 (authorization code + PKCE S256, refresh tokens), advertised\n  via RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata. No API keys are issued (\"No\n  local binary or manual API key is required\").\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.nitroclips.io/api/auth/oauth2/authorize\n      tokenUrl: https://app.nitroclips.io/api/auth/oauth2/token\n      refreshUrl: https://app.nitroclips.io/api/auth/oauth2/token\n      scopes:\n        offline_access: Refresh tokens\n        nitroclips:read: Read your account balance,\
  \ videos, clips, transcripts, creations, and download links.\n        nitroclips:create: Import/upload videos, render clips, edit projects, and run AI generation/dubbing/cleanup\n          tools.\n  issuer: https://app.nitroclips.io/api/auth\n  jwks_uri: https://app.nitroclips.io/api/auth/jwks\n  registration_endpoint: https://app.nitroclips.io/api/auth/oauth2/register\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  dpop_signing_alg_values_supported:\n  - EdDSA\n  - ES256\n  - ES512\n  - PS256\n  - RS256\n  bearer_methods:\n  - header\n  applies_to: https://mcp.nitroclips.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/nitroclips-io/authentication/nitroclips-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Video
- AI Video Generation
- Video Editing
- Captions
- Dubbing
- MCP
- Creators
- Generative AI
---

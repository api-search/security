---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acemusic-ai-dl-api-openapi.yml
  format: yaml
  label: ACE Music Dl API
  slug: acemusic-ai-dl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-dl-api-openapi.yml
- filename: acemusic-ai-guide-api-openapi.yml
  format: yaml
  label: ACE Music Guide API
  slug: acemusic-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-guide-api-openapi.yml
- filename: acemusic-ai-tasks-api-openapi.yml
  format: yaml
  label: ACE Music Tasks API
  slug: acemusic-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-tasks-api-openapi.yml
- filename: acemusic-ai-uploads-api-openapi.yml
  format: yaml
  label: ACE Music Uploads API
  slug: acemusic-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-uploads-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ACE Music Authentication
name_suffix: Authentication
oauth_flows: []
overview: ACE Music secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ACE Music
provider_slug: acemusic-ai
scheme_count: 2
schemes:
- brute_force_protection: More than 20 failed key checks from the same source within a minute return 429 for the rest of that minute.
  description: 'Authorization: Bearer <YOUR_API_KEY> (API keys are created in the AceMusic console).'
  guidance: Never put an API key in web front-end code or in an app bundle; keep it on your own server.
  key_management: API keys are created and managed in the ACE Music console; one account can have several keys, which share its API balance, concurrency caps and tasks. Console changes (disable, revoke, re-enable, enable a feature) take effect within about a minute.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/acemusic-ai-openapi.yml
  - https://acemusic.ai/api-docs/authentication/
  - https://acemusic.ai/api-docs/rate-limits/
  surface: ACE Music API (https://api.acemusic.ai)
  type: http
  unauthenticated: GET /v1/guide needs no auth; result download links (/v1/dl/{token}) need no key -- the link itself is the credential, valid 7 days.
- description: OAuth 2.0 authorization code flow with PKCE (S256) used by MCP clients to sign in to the user's ACE Music account.
  flows:
    authorizationCode:
      authorizationUrl: https://acemusic.ai/oauth/authorize
      refreshUrl: https://acemusic.ai/oauth/token
      scopes:
        songs:create: Create songs (name published in scopes_supported; no description published)
        songs:read: Read songs (name published in scopes_supported; no description published)
      tokenUrl: https://acemusic.ai/oauth/token
  name: mcpOAuth
  registration_endpoint: https://acemusic.ai/oauth/register
  revocation_endpoint: https://acemusic.ai/oauth/revoke
  sources:
  - https://acemusic.ai/.well-known/oauth-authorization-server
  - https://acemusic.ai/.well-known/oauth-protected-resource
  - https://acemusic.ai/help/articles/connect-ace-music-to-your-ai-assistant/
  surface: ACE Music MCP (https://acemusic.ai/mcp)
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  - private_key_jwt
  type: oauth2
slug: acemusic-ai-authentication
source_filename: acemusic-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://acemusic.ai/api-docs/authentication/\ndocs: https://acemusic.ai/api-docs/authentication/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: ACE Music API (https://api.acemusic.ai)\n  description: 'Authorization: Bearer <YOUR_API_KEY> (API keys are created in the AceMusic console).'\n  key_management: API keys are created and managed in the ACE Music console; one account can have several keys, which share its API balance, concurrency caps and tasks. Console changes (disable, revoke, re-enable, enable a feature) take effect within about a minute.\n  guidance: Never put an API key in web front-end code or in an app bundle; keep it on your own server.\n  unauthenticated: GET /v1/guide needs no auth; result download links (/v1/dl/{token}) need no key -- the link itself is the credential, valid 7 days.\n  brute_force_protection: More than 20 failed key checks\
  \ from the same source within a minute return 429 for the rest of that minute.\n  sources:\n  - openapi/acemusic-ai-openapi.yml\n  - https://acemusic.ai/api-docs/authentication/\n  - https://acemusic.ai/api-docs/rate-limits/\n- name: mcpOAuth\n  type: oauth2\n  surface: ACE Music MCP (https://acemusic.ai/mcp)\n  description: OAuth 2.0 authorization code flow with PKCE (S256) used by MCP clients to sign in to the user's ACE Music account.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://acemusic.ai/oauth/authorize\n      tokenUrl: https://acemusic.ai/oauth/token\n      refreshUrl: https://acemusic.ai/oauth/token\n      scopes:\n        songs:read: Read songs (name published in scopes_supported; no description published)\n        songs:create: Create songs (name published in scopes_supported; no description published)\n  registration_endpoint: https://acemusic.ai/oauth/register\n  revocation_endpoint: https://acemusic.ai/oauth/revoke\n  token_endpoint_auth_methods:\n  -\
  \ none\n  - client_secret_post\n  - client_secret_basic\n  - private_key_jwt\n  sources:\n  - https://acemusic.ai/.well-known/oauth-authorization-server\n  - https://acemusic.ai/.well-known/oauth-protected-resource\n  - https://acemusic.ai/help/articles/connect-ace-music-to-your-ai-assistant/\n"
source_yaml_url: https://artifacts.apis.io/acemusic-ai/authentication/acemusic-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Music
- Generative AI
- Audio
- Music Generation
- Transcription
- MCP
- AI
---

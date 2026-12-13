---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Streamloop API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Streamloop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Streamloop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Streamloop
provider_slug: streamloop-app
scheme_count: 2
schemes:
- evidence: 'Send your key in the x-api-key header:'
  header: x-api-key
  how_to_obtain: Create, list, and revoke them from your account settings in the dashboard — see API tokens and connected apps for a step-by-step walkthrough.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://auth.streamloop.app/api/auth/oauth2/authorize
  evidence: For apps and agents acting on behalf of a Streamloop user, use the OAuth 2.1 authorization-code flow with PKCE (S256).
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register a public client via the dynamic client registration endpoint (https://auth.streamloop.app/api/auth/oauth2/register) and then perform the Authorization Code + PKCE flow to obtain an access token.
  name: OAuth 2.1
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - streamloop:read
  - streamloop:write
  - streamloop:destructive
  - streamloop:billing
  type: oauth2
slug: streamloop-app-authentication
source_filename: streamloop-app-authentication.yml
source_heading: Authentication Profile
source_url: https://streamloop.app/docs/api-reference/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://streamloop.app/docs/api-reference/authentication\nsources:\n- https://streamloop.app/docs/api-reference/authentication\n- https://streamloop.app/.well-known/oauth-authorization-server\n- https://streamloop.app/.well-known/oauth-protected-resource\n- https://streamloop.app/auth.md\ndescription: Authentication methods for Streamloop API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send your key in the x-api-key header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create, list, and revoke them from your account settings in the dashboard — see API tokens and connected apps for a step-by-step\n    walkthrough.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: For apps and agents acting on behalf of a Streamloop user, use the OAuth 2.1 authorization-code flow with PKCE (S256).\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://auth.streamloop.app/api/auth/oauth2/authorize\n\
  \  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - streamloop:read\n  - streamloop:write\n  - streamloop:destructive\n  - streamloop:billing\n  how_to_obtain: Register a public client via the dynamic client registration endpoint (https://auth.streamloop.app/api/auth/oauth2/register)\n    and then perform the Authorization Code + PKCE flow to obtain an access token.\ndocs: https://streamloop.app/docs/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/streamloop-app/authentication/streamloop-app-authentication.yml
summary_line: 2 schemes
tags:
- Streaming
- Video
- Multistreaming
- Live
- Software-as-a-Service
---

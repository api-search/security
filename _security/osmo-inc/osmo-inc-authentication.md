---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Osmo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Osmo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Osmo
provider_slug: osmo-inc
scheme_count: 1
schemes:
- authorization_endpoint: https://studio.osmo.inc/api/auth/oauth2/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  dpop: true
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://studio.osmo.inc/api/auth
  jwks_uri: https://studio.osmo.inc/api/auth/jwks
  name: Osmo OAuth 2.0 / OIDC
  registration_endpoint: https://studio.osmo.inc/api/auth/oauth2/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - projects:write
  - energy:spend
  - account:read
  token_endpoint: https://studio.osmo.inc/api/auth/oauth2/token
  token_endpoint_auth_methods:
  - none
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: osmo-inc-authentication
source_filename: osmo-inc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://studio.osmo.inc/.well-known/oauth-authorization-server (HTTP 200); https://studio.osmo.inc/.well-known/oauth-protected-resource\n  (HTTP 200)\nsummary: Osmo Studio (including its MCP endpoint) uses OAuth 2.0 / OpenID Connect from its own authorization server\n  at studio.osmo.inc/api/auth, with PKCE (S256), dynamic client registration, the device-code grant and DPoP. The\n  CLI signs in with `osmo login`, which prints an approval link; local creation and rendering need no login.\nschemes:\n- name: Osmo OAuth 2.0 / OIDC\n  type: oauth2\n  issuer: https://studio.osmo.inc/api/auth\n  authorization_endpoint: https://studio.osmo.inc/api/auth/oauth2/authorize\n  token_endpoint: https://studio.osmo.inc/api/auth/oauth2/token\n  registration_endpoint: https://studio.osmo.inc/api/auth/oauth2/register\n  jwks_uri: https://studio.osmo.inc/api/auth/jwks\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n\
  \  - urn:ietf:params:oauth:grant-type:device_code\n  code_challenge_methods:\n  - S256\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_basic\n  - client_secret_post\n  - private_key_jwt\n  bearer_methods:\n  - header\n  dpop: true\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - projects:write\n  - energy:spend\n  - account:read\ndocs: https://github.com/osmo-media/osmo-skills/blob/main/skills/osmo/SKILL.md\n"
source_yaml_url: https://artifacts.apis.io/osmo-inc/authentication/osmo-inc-authentication.yml
summary_line: 1 scheme
tags:
- Video
- Motion Graphics
- Artificial Intelligence
- Command Line Interface
- MCP
- Agent Skills
- Video Production
- Creative Tools
---

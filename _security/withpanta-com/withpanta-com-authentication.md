---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Panta APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Panta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Panta declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Panta
provider_slug: withpanta-com
scheme_count: 2
schemes:
- evidence: 'Use it as `Authorization: Bearer <api-key>`.'
  header: Authorization
  how_to_obtain: Create an API key in Settings → API keys (Settings → API keys).
  location: header
  name: API key
  type: http-bearer
- authorize_url: https://withpanta.com/api/auth/oauth2/authorize
  evidence: The supported method is OAuth dynamic client registration followed by Authorization Code with PKCE S256 and explicit user authorization.
  header: Authorization
  how_to_obtain: POST JSON to https://withpanta.com/api/auth/oauth2/register to obtain a client_id, then follow the authorization endpoint with PKCE to receive an authorization code and exchange it for an access token.
  location: header
  name: OAuth 2.0 Authorization Code with PKCE
  scopes:
  - workspace:read
  - workspace:write
  - offline_access
  token_url: https://withpanta.com/api/auth/oauth2/token
  type: oauth2
slug: withpanta-com-authentication
source_filename: withpanta-com-authentication.yml
source_heading: Authentication Profile
source_url: https://withpanta.com/auth.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://withpanta.com/auth.md\nsources:\n- https://withpanta.com/auth.md\n- https://withpanta.com/docs/authentication/\n- https://withpanta.com/docs/quickstart/\ndescription: Authentication methods for Panta APIs\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Use it as `Authorization: Bearer <api-key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API keys (Settings → API keys).\n- type: oauth2\n  name: OAuth 2.0 Authorization Code with PKCE\n  evidence: The supported method is OAuth dynamic client registration followed by Authorization Code with PKCE S256 and explicit user authorization.\n  location: header\n  header: Authorization\n  token_url: https://withpanta.com/api/auth/oauth2/token\n  authorize_url: https://withpanta.com/api/auth/oauth2/authorize\n  scopes:\n  - workspace:read\n  - workspace:write\n  - offline_access\n\
  \  how_to_obtain: POST JSON to https://withpanta.com/api/auth/oauth2/register to obtain a client_id, then follow the authorization endpoint with\n    PKCE to receive an authorization code and exchange it for an access token.\ndocs: https://withpanta.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/withpanta-com/authentication/withpanta-com-authentication.yml
summary_line: 2 schemes
tags:
- Job
- Career Assistance
- Job Search API
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: setluca-com-openapi-generated.yml
  format: yaml
  label: SetLuca API
  slug: setluca-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setluca-com/openapi/_ae-authored/setluca-com-openapi-generated.yml
- filename: setluca-com-openapi-openapi.json
  format: json
  label: SetLuca Openapi API
  slug: setluca-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/setluca-com/openapi/_original/setluca-com-openapi-openapi.json
auth_types: []
description: SetLuca API authentication methods
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SetLuca Authentication
name_suffix: Authentication
oauth_flows: []
overview: SetLuca declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SetLuca
provider_slug: setluca-com
scheme_count: 2
schemes:
- evidence: 'Send the key as `x-api-key` or `authorization: Bearer <key>` in requests'
  header: x-api-key
  how_to_obtain: Create a key in Settings → Developer API keys on app.setluca.com
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://api.setluca.com/api/auth/oauth2/authorize
  evidence: 'Supported grants: Authorization Code + PKCE'
  how_to_obtain: Register your client via RFC 7591 dynamic client registration at https://api.setluca.com/api/auth/oauth2/register and then use the Authorization Code + PKCE flow to obtain tokens
  name: OAuth 2.1 Authorization Code with PKCE
  scopes:
  - offline_access
  - luca:read
  - luca:draft
  - luca:queue_ops
  - luca:full
  - luca:full_content
  token_url: https://api.setluca.com/api/auth/oauth2/token
  type: oauth2
slug: setluca-com-authentication
source_filename: setluca-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.setluca.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.setluca.com/.well-known/oauth-authorization-server\nsources:\n- https://api.setluca.com/.well-known/oauth-authorization-server\n- https://setluca.com/auth.md\n- https://setluca.com/blog/click-to-messenger-ads-for-coaches/index.md\n- https://setluca.com/blog/instagram-auto-reply/index.md\ndescription: SetLuca API authentication methods\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send the key as `x-api-key` or `authorization: Bearer <key>` in requests'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in Settings → Developer API keys on app.setluca.com\n- type: oauth2\n  name: OAuth 2.1 Authorization Code with PKCE\n  evidence: 'Supported grants: Authorization Code + PKCE'\n  token_url: https://api.setluca.com/api/auth/oauth2/token\n  authorize_url: https://api.setluca.com/api/auth/oauth2/authorize\n  scopes:\n  - offline_access\n  -\
  \ luca:read\n  - luca:draft\n  - luca:queue_ops\n  - luca:full\n  - luca:full_content\n  how_to_obtain: Register your client via RFC 7591 dynamic client registration at https://api.setluca.com/api/auth/oauth2/register and then use\n    the Authorization Code + PKCE flow to obtain tokens\ndocs: https://api.setluca.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/setluca-com/authentication/setluca-com-authentication.yml
summary_line: 2 schemes
tags:
- DM sales
- Messaging automation
- Instagram
- Messenger
- Telegram
---

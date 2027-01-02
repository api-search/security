---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UseNadia Authentication
name_suffix: Authentication
oauth_flows: []
overview: UseNadia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UseNadia
provider_slug: usenadia
scheme_count: 2
schemes:
- evidence: The CLI authenticates with your API key , from UseNadia → Settings → API , the same key as the Public API.
  header: Authorization
  how_to_obtain: Create an API key in Settings → API in the UseNadia UI.
  location: header
  name: UseNadia API key
  type: apiKey
- authorize_url: https://app.usenadia.com/oauth/authorize
  evidence: 'If your app serves other UseNadia users, it should not ask them for their API key: it sends them to UseNadia, they click Authorize , and your server gets a pos_… token that schedules posts, reads statistics or answers comments on their account through the Public API .'
  how_to_obtain: Register an OAuth app in Settings → API, then redirect users to the authorize URL to obtain an authorization code and exchange it for an access token.
  name: UseNadia OAuth2
  scopes:
  - mcp:read
  - mcp:write
  token_url: https://app.usenadia.com/api/oauth/token
  type: oauth2
slug: usenadia-authentication
source_filename: usenadia-authentication.yml
source_heading: Authentication Profile
source_url: https://usenadia.com/docs/general/troubleshooting/oauth-connect
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://usenadia.com/docs/general/troubleshooting/oauth-connect\nsources:\n- https://usenadia.com/docs/general/troubleshooting/oauth-connect\n- https://usenadia.com/docs/public-api/api-keys\n- https://usenadia.com/docs/public-api/oauth\n- https://usenadia.com/docs/cli/authentication\nschemes:\n- type: apiKey\n  name: UseNadia API key\n  evidence: The CLI authenticates with your API key , from UseNadia → Settings → API , the same key as the Public API.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → API in the UseNadia UI.\n- type: oauth2\n  name: UseNadia OAuth2\n  evidence: 'If your app serves other UseNadia users, it should not ask them for their API key: it sends them to UseNadia, they click Authorize\n    , and your server gets a pos_… token that schedules posts, reads statistics or answers comments on their account through the\
  \ Public API .'\n  token_url: https://app.usenadia.com/api/oauth/token\n  authorize_url: https://app.usenadia.com/oauth/authorize\n  scopes:\n  - mcp:read\n  - mcp:write\n  how_to_obtain: Register an OAuth app in Settings → API, then redirect users to the authorize URL to obtain an authorization code and exchange\n    it for an access token.\ndocs: https://usenadia.com/docs/general/troubleshooting/oauth-connect\n"
source_yaml_url: https://artifacts.apis.io/usenadia/authentication/usenadia-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- Scheduling
- Video
- Marketing
- Automation
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: workchats-com-openapi-generated.yml
  format: yaml
  label: Workchats API
  slug: workchats-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workchats-com/openapi/_ae-authored/workchats-com-openapi-generated.yml
auth_types: []
description: Workchats authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Workchats Authentication
name_suffix: Authentication
oauth_flows: []
overview: Workchats declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Workchats
provider_slug: workchats-com
scheme_count: 1
schemes:
- authorize_url: https://app.workchats.com/oauth/authorize
  evidence: Only the `Authorization` header is accepted. A token in a query parameter (`?token=` or `?access_token=`) gets `400 token_in_query` — see Security.
  header: Authorization
  how_to_obtain: Send the admin to the consent screen URL (`https://app.workchats.com/oauth/authorize?...`) and exchange the returned `code` for a token via POST to the token URL with `client_id` and `client_secret` in the body or as HTTP Basic credentials.
  location: header
  name: OAuth2
  scopes:
  - users:read
  - users:read.email
  - conversations:read
  - messages:write
  token_url: https://public-api.workchats.com/oauth/token
  type: http-bearer
slug: workchats-com-authentication
source_filename: workchats-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.workchats.com/guides/oauth-install.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.workchats.com/guides/oauth-install.md\nsources:\n- https://developers.workchats.com/guides/oauth-install.md\n- https://developers.workchats.com/mcp/oauth.md\n- https://developers.workchats.com/api-reference/production/oauth/exchange-an-authorization-code-for-a-bot-token.md\n- https://developers.workchats.com/api-reference/production/oauth/revoke-a-bot-token.md\ndescription: Workchats authentication\nschemes:\n- type: http-bearer\n  name: OAuth2\n  evidence: Only the `Authorization` header is accepted. A token in a query parameter (`?token=` or `?access_token=`) gets `400 token_in_query`\n    — see Security.\n  location: header\n  header: Authorization\n  token_url: https://public-api.workchats.com/oauth/token\n  authorize_url: https://app.workchats.com/oauth/authorize\n  scopes:\n  - users:read\n  - users:read.email\n  - conversations:read\n  - messages:write\n\
  \  how_to_obtain: Send the admin to the consent screen URL (`https://app.workchats.com/oauth/authorize?...`) and exchange the returned `code` for\n    a token via POST to the token URL with `client_id` and `client_secret` in the body or as HTTP Basic credentials.\ndocs: https://developers.workchats.com/guides/oauth-install.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/workchats-com/authentication/workchats-com-authentication.yml
summary_line: 1 scheme
tags:
- Business Communication
- Team Messaging
- File Sharing
- Distributed Teams
- Field Teams
- Studios & Agencies
- Healthcare
---

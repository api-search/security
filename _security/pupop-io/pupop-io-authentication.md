---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pupop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pupop declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pupop
provider_slug: pupop-io
scheme_count: 2
schemes:
- api: pupop-io:pupop-io-short-links-api
  description: One workspace API key per request, sent as a bearer token to https://app.pupop.io/api/v1. Keys are created by a workspace admin in the dashboard under Settings → API keys, shown once (Pupop keeps only a hash), and can be revoked; a revoked key is refused on its next request. A key only sees its own workspace's links. The API comes with Pro and Business.
  errors:
  - missing_api_key
  - invalid_api_key
  - revoked_api_key
  - api_not_in_plan
  format: 'Authorization: Bearer pupop_…'
  header: Authorization
  key_prefix: pupop_
  name: workspaceApiKey
  scheme: bearer
  type: http
- api: pupop-io:pupop-io-mcp
  description: The remote MCP server at https://app.pupop.io/api/mcp uses OAuth sign-in. The assistant opens Pupop in the browser, the user signs in, picks one workspace and allows access. "It registers itself with Pupop, so there's no key to copy" (dynamic client registration). No scopes are documented; access follows the user's workspace role. Connections are listed and revocable under Settings → AI assistants.
  docs: https://www.pupop.io/docs/mcp
  name: mcpOAuth
  type: oauth2
slug: pupop-io-authentication
source_filename: pupop-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.pupop.io/docs/api\ndocs: https://www.pupop.io/docs/api\nname: Pupop authentication\nschemes:\n- name: workspaceApiKey\n  type: http\n  scheme: bearer\n  api: pupop-io:pupop-io-short-links-api\n  header: Authorization\n  format: 'Authorization: Bearer pupop_…'\n  key_prefix: pupop_\n  description: One workspace API key per request, sent as a bearer token to https://app.pupop.io/api/v1. Keys are created by a workspace admin in the dashboard under Settings → API keys, shown once (Pupop keeps only a hash), and can be revoked; a revoked key is refused on its next request. A key only sees its own workspace's links. The API comes with Pro and Business.\n  errors: [missing_api_key, invalid_api_key, revoked_api_key, api_not_in_plan]\n- name: mcpOAuth\n  type: oauth2\n  api: pupop-io:pupop-io-mcp\n  docs: https://www.pupop.io/docs/mcp\n  description: The remote MCP server at https://app.pupop.io/api/mcp uses OAuth sign-in.\
  \ The assistant opens Pupop in the browser, the user signs in, picks one workspace and allows access. \"It registers itself with Pupop, so there's no key to copy\" (dynamic client registration). No scopes are documented; access follows the user's workspace role. Connections are listed and revocable under Settings → AI assistants.\n"
source_yaml_url: https://artifacts.apis.io/pupop-io/authentication/pupop-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Popups
- Lead Generation
- Marketing
- Website Conversion
- Link Shortener
- MCP
- Webhooks
---

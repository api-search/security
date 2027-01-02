---
anonymous_access: false
api_key_in: []
api_specs:
- filename: drawdy-io-openapi-generated.yml
  format: yaml
  label: Drawdy Extensions Submission API
  slug: drawdy-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drawdy-io/openapi/_ae-authored/drawdy-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Drawdy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Drawdy declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Drawdy
provider_slug: drawdy-io
scheme_count: 3
schemes:
- applies_to: https://mcp.drawdy.io/mcp
  bearer_methods:
  - header
  description: OAuth sign-in in the browser with a Drawdy account; no API key. Protected-resource metadata names authorization server https://backend.drawdy.io/api/auth and bearer tokens in the Authorization header.
  name: MCP OAuth
  type: oauth2
- applies_to: https://api.drawdy.io
  client_id: drawdy-cli
  description: 'Request a device code, approve it at verification_uri_complete in the browser, poll the token endpoint with grant_type urn:ietf:params:oauth:grant-type:device_code; the returned Bearer token lasts 30 days and is sent as Authorization: Bearer <access_token>.'
  device_authorization_url: https://api.drawdy.io/api/auth/device/code
  flow: device_code
  name: Drawdy API token (device flow)
  token_lifetime: 2592000 seconds (30 days)
  token_url: https://api.drawdy.io/api/auth/device/token
  type: oauth2
- description: POST /api/extensions/submissions also takes a githubToken in the body, used only to check push access to the repository and not stored.
  name: GitHub token (submission body)
  type: other
slug: drawdy-io-authentication
source_filename: drawdy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ddp.drawdy.io/quickstart\n- https://drawdy.io/mcp\n- https://mcp.drawdy.io/.well-known/oauth-protected-resource\ndocs: https://ddp.drawdy.io/quickstart\nschemes:\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.drawdy.io/mcp\n  description: OAuth sign-in in the browser with a Drawdy account; no API key. Protected-resource metadata names authorization server https://backend.drawdy.io/api/auth and bearer tokens in the Authorization header.\n  bearer_methods:\n  - header\n- name: Drawdy API token (device flow)\n  type: oauth2\n  flow: device_code\n  applies_to: https://api.drawdy.io\n  device_authorization_url: https://api.drawdy.io/api/auth/device/code\n  token_url: https://api.drawdy.io/api/auth/device/token\n  client_id: drawdy-cli\n  description: 'Request a device code, approve it at verification_uri_complete in the browser, poll the token endpoint with grant_type urn:ietf:params:oauth:grant-type:device_code;\
  \ the returned Bearer token lasts 30 days and is sent as Authorization: Bearer <access_token>.'\n  token_lifetime: 2592000 seconds (30 days)\n- name: GitHub token (submission body)\n  type: other\n  description: POST /api/extensions/submissions also takes a githubToken in the body, used only to check push access to the repository and not stored.\nsummary: 'OAuth 2.0 everywhere: browser OAuth for the MCP server and the OAuth device authorization grant for the extension submission API.'\n"
source_yaml_url: https://artifacts.apis.io/drawdy-io/authentication/drawdy-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Whiteboard
- Collaboration
- Diagramming
- MCP
- Extensions
- Developer Tools
- Visual Collaboration
---

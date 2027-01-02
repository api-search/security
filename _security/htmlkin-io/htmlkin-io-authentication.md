---
anonymous_access: false
api_key_in: []
api_specs:
- filename: htmlkin-io-pages-api-openapi.yml
  format: yaml
  label: htmlkin.io Pages API
  slug: htmlkin-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/htmlkin-io/openapi/htmlkin-io-pages-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: htmlkin.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: htmlkin.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: htmlkin.io
provider_slug: htmlkin-io
scheme_count: 2
schemes:
- applies_to: REST API (https://htmlkin.io/api/v1) and MCP server for clients without OAuth
  description: Every request needs an API key in the Authorization header. Create the key in your dashboard on the “API keys” page — it is shown only once. A request without a valid key is rejected with 401 invalid_api_key.
  header: 'Authorization: Bearer <api_key>'
  key_prefix: htk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/htmlkin-io-openapi.yml
  - https://htmlkin.io/en/docs/api
  type: http
- applies_to: MCP server https://htmlkin.io/mcp
  authorization_endpoint: https://htmlkin.io/oauth/authorize
  description: 'On the first connection your client opens the browser: sign in to htmlkin.io and click “Allow”. No key to copy. A client without browser sign-in connects with an API key from your dashboard: in the Authorization: Bearer header or in the address https://htmlkin.io/mcp?key=htk_your_key.'
  dynamic_client_registration: true
  flows:
  - authorization_code
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://htmlkin.io/api/oauth/register
  sources:
  - https://htmlkin.io/en/docs/mcp
  - https://htmlkin.io/.well-known/oauth-authorization-server
  - https://htmlkin.io/.well-known/oauth-protected-resource
  token_endpoint: https://htmlkin.io/api/oauth/token
  type: oauth2
slug: htmlkin-io-authentication
source_filename: htmlkin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://htmlkin.io/en/docs/api\ndocs: https://htmlkin.io/en/docs/api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to: REST API (https://htmlkin.io/api/v1) and MCP server for clients without OAuth\n  header: 'Authorization: Bearer <api_key>'\n  key_prefix: htk_\n  description: Every request needs an API key in the Authorization header. Create the key in\n    your dashboard on the “API keys” page — it is shown only once. A request without a valid\n    key is rejected with 401 invalid_api_key.\n  sources:\n  - openapi/htmlkin-io-openapi.yml\n  - https://htmlkin.io/en/docs/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://htmlkin.io/mcp\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://htmlkin.io/oauth/authorize\n  token_endpoint: https://htmlkin.io/api/oauth/token\n \
  \ registration_endpoint: https://htmlkin.io/api/oauth/register\n  description: 'On the first connection your client opens the browser: sign in to htmlkin.io\n    and click “Allow”. No key to copy. A client without browser sign-in connects with an API\n    key from your dashboard: in the Authorization: Bearer header or in the address https://htmlkin.io/mcp?key=htk_your_key.'\n  sources:\n  - https://htmlkin.io/en/docs/mcp\n  - https://htmlkin.io/.well-known/oauth-authorization-server\n  - https://htmlkin.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/htmlkin-io/authentication/htmlkin-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- HTML Hosting
- Static Site Hosting
- Web Publishing
- MCP
- AI Agents
- Developer Tools
---

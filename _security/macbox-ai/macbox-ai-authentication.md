---
anonymous_access: false
api_key_in: []
api_specs:
- filename: macbox-ai-billing-link-api-openapi.yml
  format: yaml
  label: macbox Billing Link API
  slug: macbox-ai-billing-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macbox-ai/openapi/macbox-ai-billing-link-api-openapi.yml
- filename: macbox-ai-status-api-openapi.yml
  format: yaml
  label: macbox Status API
  slug: macbox-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macbox-ai/openapi/macbox-ai-status-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: macbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: macbox secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: macbox
provider_slug: macbox-ai
scheme_count: 3
schemes:
- applies_to: HTTP API at https://api.macbox.build (GET /v1/status, POST /v1/billing-link) and the CLI in CI
  description: Store the key as MACBOX_API_KEY on your server and send it over HTTPS; keep it out of browser code and logs. The environment variable takes precedence over the saved CLI login.
  env_var: MACBOX_API_KEY
  header: 'Authorization: Bearer <key>'
  name: apiKey
  obtain: https://api.macbox.build/signup?key=1
  scheme: bearer
  sources:
  - openapi/macbox-ai-openapi.yml
  - https://macbox.ai/docs/api/
  type: http
- applies_to: hosted MCP server https://api.macbox.ai/mcp (sign-in continues on api.macbox.build)
  description: Streamable HTTP with OAuth and dynamic client registration; each user signs in to Macbox and approves access to their own projects and sessions.
  discovery:
    authorization_server_metadata: https://api.macbox.ai/.well-known/oauth-authorization-server
    protected_resource_metadata: https://api.macbox.ai/.well-known/oauth-protected-resource/mcp
  dynamic_client_registration: true
  name: hostedMcpOAuth
  scopes:
  - macbox.chat
  sources:
  - https://macbox.ai/docs/mcp/#hosted-server
  type: oauth2
- applies_to: CLI and local stdio MCP server
  description: '`macbox login` prints a link to open on any device; check the code against the terminal and sign in. Credentials are saved in ~/.macbox/config (or MACBOX_HOME).'
  name: cliBrowserLogin
  sources:
  - https://macbox.ai/docs/authentication/
  type: device-code-style browser sign-in
slug: macbox-ai-authentication
source_filename: macbox-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://macbox.ai/docs/api/\ndocs: https://macbox.ai/docs/authentication/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  applies_to: HTTP API at https://api.macbox.build (GET /v1/status, POST /v1/billing-link) and the CLI in CI\n  header: 'Authorization: Bearer <key>'\n  env_var: MACBOX_API_KEY\n  obtain: https://api.macbox.build/signup?key=1\n  description: Store the key as MACBOX_API_KEY on your server and send it over HTTPS; keep it out of browser code and logs.\n    The environment variable takes precedence over the saved CLI login.\n  sources:\n  - openapi/macbox-ai-openapi.yml\n  - https://macbox.ai/docs/api/\n- name: hostedMcpOAuth\n  type: oauth2\n  applies_to: hosted MCP server https://api.macbox.ai/mcp (sign-in continues on api.macbox.build)\n  dynamic_client_registration: true\n  scopes:\n  - macbox.chat\n  discovery:\n    protected_resource_metadata: https://api.macbox.ai/.well-known/oauth-protected-resource/mcp\n\
  \    authorization_server_metadata: https://api.macbox.ai/.well-known/oauth-authorization-server\n  description: Streamable HTTP with OAuth and dynamic client registration; each user signs in to Macbox and approves access\n    to their own projects and sessions.\n  sources:\n  - https://macbox.ai/docs/mcp/#hosted-server\n- name: cliBrowserLogin\n  type: device-code-style browser sign-in\n  applies_to: CLI and local stdio MCP server\n  description: '`macbox login` prints a link to open on any device; check the code against the terminal and sign in. Credentials\n    are saved in ~/.macbox/config (or MACBOX_HOME).'\n  sources:\n  - https://macbox.ai/docs/authentication/\ndocs_pages:\n- https://macbox.ai/docs/api/\n- https://macbox.ai/docs/mcp/#hosted-server\n"
source_yaml_url: https://artifacts.apis.io/macbox-ai/authentication/macbox-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- iOS
- Mobile Development
- Cloud Mac
- Coding Agents
- MCP
- Xcode
- Simulator
- Test Flight
- Developer Tools
---

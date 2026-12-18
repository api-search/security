---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Flowglad Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flowglad declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Flowglad
provider_slug: flowglad
scheme_count: 2
schemes:
- description: Remote MCP over Streamable HTTP with OAuth. "OAuth Dynamic Client Registration is the intended connection method. Do not add a password, access token, API key, or client secret to the server URL." During OAuth, Flowglad verifies sign-in (including MFA when required); the consent screen lists the user's organizations and the user chooses organizations and capabilities. One active universal grant per user and client; grants are managed in Flowglad settings and revocation applies to both the universal and organization URLs.
  dynamic_client_registration: true
  name: Flowglad MCP OAuth
  surface: https://dashboard.flowglad.com/api/mcp
  type: oauth2
  urls:
  - https://dashboard.flowglad.com/api/mcp
  - https://dashboard.flowglad.com/api/mcp/orgs/{organizationId}
- algorithm: HMAC-SHA256
  description: Inbound events from a customer's webapp are signed with HMAC-SHA256 using a 64-lowercase-hex (32-byte) signing secret configured on a Webhook connection; the request carries `x-flowglad-timestamp` and `x-flowglad-signature` headers. A rejected source or signature returns 401.
  docs: https://flowglad.com/docs/connectors.md
  headers:
  - x-flowglad-timestamp
  - x-flowglad-signature
  name: Webapp event signature
  surface: /api/webhooks/webapps/{endpointId}
  type: hmac
slug: flowglad-authentication
source_filename: flowglad-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://flowglad.com/docs/mcp-server.md\ndocs: https://flowglad.com/docs/mcp-server.md\nnote: No REST API or OpenAPI is published; authentication is documented for the remote MCP server and for the inbound signed webapp-event receiver.\nschemes:\n- name: Flowglad MCP OAuth\n  type: oauth2\n  surface: https://dashboard.flowglad.com/api/mcp\n  description: >-\n    Remote MCP over Streamable HTTP with OAuth. \"OAuth Dynamic Client Registration is the intended connection\n    method. Do not add a password, access token, API key, or client secret to the server URL.\" During OAuth,\n    Flowglad verifies sign-in (including MFA when required); the consent screen lists the user's organizations\n    and the user chooses organizations and capabilities. One active universal grant per user and client;\n    grants are managed in Flowglad settings and revocation applies to both the universal and organization URLs.\n  dynamic_client_registration:\
  \ true\n  urls:\n  - https://dashboard.flowglad.com/api/mcp\n  - https://dashboard.flowglad.com/api/mcp/orgs/{organizationId}\n- name: Webapp event signature\n  type: hmac\n  surface: /api/webhooks/webapps/{endpointId}\n  docs: https://flowglad.com/docs/connectors.md\n  description: >-\n    Inbound events from a customer's webapp are signed with HMAC-SHA256 using a 64-lowercase-hex (32-byte)\n    signing secret configured on a Webhook connection; the request carries `x-flowglad-timestamp` and\n    `x-flowglad-signature` headers. A rejected source or signature returns 401.\n  headers: [x-flowglad-timestamp, x-flowglad-signature]\n  algorithm: HMAC-SHA256\n"
source_yaml_url: https://artifacts.apis.io/flowglad/authentication/flowglad-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Automation
- Workflows
- MCP
- Integrations
- Y Combinator
---

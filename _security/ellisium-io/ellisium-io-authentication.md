---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ellisium-io-openapi-generated.yml
  format: yaml
  label: Ellisium Watch Webhooks API
  slug: ellisium-watch-webhooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ellisium-io/openapi/_ae-authored/ellisium-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ellisium Watch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ellisium Watch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Ellisium Watch
provider_slug: ellisium-io
scheme_count: 2
schemes:
- applies_to:
  - MCP server
  - Webhooks API
  description: 'Each agency gets an API key from Ellisium during early access that starts with ew_, sent as ''Authorization: Bearer ew_...'' by Claude Code, Cursor, VS Code and other clients, and to the webhooks endpoints. Only a hash of the key is stored; a leaked key is turned off and replaced on request by email.'
  key_prefix: ew_
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  description: claude.ai and ChatGPT sign in on Watch's own sign-in page by pasting the ew_ key; the assistant receives a read-only pass that lasts an hour and renews itself, and must sign in again after 30 days unused.
  discovery: https://api.ellisium.io/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://api.ellisium.io/oauth/authorize
      refreshUrl: https://api.ellisium.io/oauth/token
      scopes:
        watch:read: Read the agency's own Watch results
      tokenUrl: https://api.ellisium.io/oauth/token
  name: oauth2
  pkce: S256
  registration_endpoint: https://api.ellisium.io/oauth/register
  revocation_endpoint: https://api.ellisium.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: ellisium-io-authentication
source_filename: ellisium-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ellisium.io/guides/watch-for-ai-agents-and-team-chat\ndocs: https://ellisium.io/guides/watch-for-ai-agents-and-team-chat\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  description: \"Each agency gets an API key from Ellisium during early access that starts with ew_, sent as 'Authorization: Bearer ew_...' by Claude Code, Cursor, VS Code and other clients, and to the webhooks endpoints. Only a hash of the key is stored; a leaked key is turned off and replaced on request by email.\"\n  key_prefix: ew_\n  applies_to: [MCP server, Webhooks API]\n- name: oauth2\n  type: oauth2\n  description: \"claude.ai and ChatGPT sign in on Watch's own sign-in page by pasting the ew_ key; the assistant receives a read-only pass that lasts an hour and renews itself, and must sign in again after 30 days unused.\"\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.ellisium.io/oauth/authorize\n     \
  \ tokenUrl: https://api.ellisium.io/oauth/token\n      refreshUrl: https://api.ellisium.io/oauth/token\n      scopes:\n        watch:read: Read the agency's own Watch results\n  pkce: S256\n  registration_endpoint: https://api.ellisium.io/oauth/register\n  revocation_endpoint: https://api.ellisium.io/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  discovery: https://api.ellisium.io/.well-known/oauth-authorization-server\n  applies_to: [MCP server]\nwebhook_signing:\n  header: X-Ellisium-Signature\n  format: t=<unix seconds>,v1=<signature>\n  algorithm: \"HMAC-SHA256 of '<t>.<raw request body>' keyed with the whsec_ signing secret issued once when the webhook is added\"\n  freshness_example: 300 seconds (from the provider's Node verification example)\n"
source_yaml_url: https://artifacts.apis.io/ellisium-io/authentication/ellisium-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Website Monitoring
- Web Agencies
- Analytics
- Consent Management
- MCP
- Webhook
---

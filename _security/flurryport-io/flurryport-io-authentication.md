---
anonymous_access: true
api_key_in: []
api_specs:
- filename: flurryport-io-openapi-generated.yml
  format: yaml
  label: FlurryPORT REST API
  slug: flurryport-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flurryport-io/openapi/_ae-authored/flurryport-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: FlurryPORT Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlurryPORT declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: FlurryPORT
provider_slug: flurryport-io
scheme_count: 4
schemes:
- description: Minted in the app under Settings for scripts, CI and agents. Carries two scopes at mint time, both on by default - read-only and redact PII - and both fail closed. Accepted by the Core API only; the Users and Billing APIs refuse it.
  format: 'Authorization: Bearer fp_...'
  header: Authorization
  name: personalAccessToken
  scheme: bearer
  source: https://flurryport.io/docs/rest-api
  type: http
- description: The dashboard authenticates with a JWT cookie and sends a matching csrf header on every request. Some routes are browser session only.
  in: cookie
  name: browserSession
  source: https://flurryport.io/docs/rest-api
  type: apiKey
- authorization_url: https://api.flurryport.io/api/v1/auth/oauth/authorize
  description: The hosted MCP connector signs in with OAuth (authorization code); consent asks for mcp:read (default) or mcp:write.
  metadata: https://api.flurryport.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  source: https://flurryport.io/docs/cli
  token_url: https://api.flurryport.io/api/v1/auth/oauth/token
  type: oauth2
- description: The capture URL is unauthenticated because webhook providers cannot authenticate; inbound signature validation can be configured per endpoint.
  name: captureUrlUnauthenticated
  source: https://flurryport.io/docs/api
  type: none
slug: flurryport-io-authentication
source_filename: flurryport-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: FlurryPORT authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://flurryport.io/docs/rest-api\ndocs: https://flurryport.io/docs/rest-api\nschemes:\n- name: personalAccessToken\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: \"Authorization: Bearer fp_...\"\n  description: Minted in the app under Settings for scripts, CI and agents. Carries two scopes at mint time, both on by default - read-only and redact PII - and both fail closed. Accepted by the Core API only; the Users and Billing APIs refuse it.\n  source: https://flurryport.io/docs/rest-api\n- name: browserSession\n  type: apiKey\n  in: cookie\n  description: The dashboard authenticates with a JWT cookie and sends a matching csrf header on every request. Some routes are browser session only.\n  source: https://flurryport.io/docs/rest-api\n- name: mcpOAuth\n  type: oauth2\n  description: The hosted MCP connector signs in with OAuth (authorization code); consent asks for mcp:read\
  \ (default) or mcp:write.\n  authorization_url: https://api.flurryport.io/api/v1/auth/oauth/authorize\n  token_url: https://api.flurryport.io/api/v1/auth/oauth/token\n  metadata: https://api.flurryport.io/.well-known/oauth-authorization-server\n  source: https://flurryport.io/docs/cli\n- name: captureUrlUnauthenticated\n  type: none\n  description: The capture URL is unauthenticated because webhook providers cannot authenticate; inbound signature validation can be configured per endpoint.\n  source: https://flurryport.io/docs/api\n"
source_yaml_url: https://artifacts.apis.io/flurryport-io/authentication/flurryport-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Webhook
- Webhook Replay
- Developer Tools
- MCP
- AI Agents
- Audit Trail
- Automation
---

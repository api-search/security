---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentring-io-calls-api-openapi.yml
  format: yaml
  label: agentring Calls API
  slug: agentring-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-calls-api-openapi.yml
- filename: agentring-io-devices-api-openapi.yml
  format: yaml
  label: agentring Devices API
  slug: agentring-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-devices-api-openapi.yml
- filename: agentring-io-events-api-openapi.yml
  format: yaml
  label: agentring Events API
  slug: agentring-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-events-api-openapi.yml
- filename: agentring-io-messages-api-openapi.yml
  format: yaml
  label: agentring Messages API
  slug: agentring-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-messages-api-openapi.yml
- filename: agentring-io-pairing-api-openapi.yml
  format: yaml
  label: agentring Pairing API
  slug: agentring-io-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-pairing-api-openapi.yml
- filename: agentring-io-system-api-openapi.yml
  format: yaml
  label: agentring System API
  slug: agentring-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentring-io/openapi/agentring-io-system-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: agentring Authentication
name_suffix: Authentication
oauth_flows: []
overview: agentring declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: agentring
provider_slug: agentring-io
scheme_count: 4
schemes:
- bearerFormat: ak_<base64url>
  description: Daemon/agent API key (AGENTRING_API_KEY), shown once in the dashboard and rotatable; in hub mode a short-lived agent token at_<base64url> is accepted in its place.
  name: agentKey
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: device_jwt obtained by the phone app from POST /v1/pair.
  name: deviceJwt
  scheme: bearer
  type: http
- description: LiveKit webhook signature (JWT signed with the LiveKit API secret); internal.
  header: Authorization
  in: header
  name: livekitWebhook
  type: apiKey
- applies_to: https://agentring.io/mcp
  authorization_url: https://agentring.io/oauth/authorize
  description: Public clients (token_endpoint_auth_methods none) with dynamic client registration; access tokens last an hour and are refreshed.
  flow: authorization_code
  issuer: https://agentring.io
  name: oauth2 (MCP)
  pkce: S256
  registration_url: https://agentring.io/oauth/register
  scopes:
  - agentring
  token_url: https://agentring.io/oauth/token
  type: oauth2
slug: agentring-io-authentication
source_filename: agentring-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: agentring authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/agentring-io-relay-openapi.yml\n- https://agentring.io/.well-known/oauth-authorization-server\n- https://agentring.io/chatgpt\n- https://raw.githubusercontent.com/mutonby/agentring/main/docs/cloud.md\ndocs: https://agentring.io/chatgpt\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  bearerFormat: ak_<base64url>\n  description: Daemon/agent API key (AGENTRING_API_KEY), shown once in the dashboard and rotatable; in hub mode\n    a short-lived agent token at_<base64url> is accepted in its place.\n- name: deviceJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: device_jwt obtained by the phone app from POST /v1/pair.\n- name: livekitWebhook\n  type: apiKey\n  in: header\n  header: Authorization\n  description: LiveKit webhook signature (JWT signed with the LiveKit API secret); internal.\n- name: oauth2 (MCP)\n  type: oauth2\n  flow: authorization_code\n\
  \  pkce: S256\n  issuer: https://agentring.io\n  authorization_url: https://agentring.io/oauth/authorize\n  token_url: https://agentring.io/oauth/token\n  registration_url: https://agentring.io/oauth/register\n  scopes:\n  - agentring\n  applies_to: https://agentring.io/mcp\n  description: Public clients (token_endpoint_auth_methods none) with dynamic client registration; access tokens\n    last an hour and are refreshed.\n"
source_yaml_url: https://artifacts.apis.io/agentring-io/authentication/agentring-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- MCP
- Voice AI
- Notification
- Phone Calls
- VoIP
- Open Source
- Developer Tools
---

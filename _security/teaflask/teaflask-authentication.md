---
anonymous_access: false
api_key_in: []
api_specs:
- filename: teaflask-authed-api-openapi.yml
  format: yaml
  label: Teaflask Authed API
  slug: teaflask-authed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-authed-api-openapi.yml
- filename: teaflask-public-api-openapi.yml
  format: yaml
  label: Teaflask Public API
  slug: teaflask-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-public-api-openapi.yml
- filename: teaflask-webhooks-api-openapi.yml
  format: yaml
  label: Teaflask Webhooks API
  slug: teaflask-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teaflask/openapi/teaflask-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Teaflask Authentication
name_suffix: Authentication
oauth_flows: []
overview: Teaflask declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Teaflask
provider_slug: teaflask
scheme_count: 4
schemes:
- applies_to: https://api.teaflask.com/mcp
  authorization_servers:
  - https://vnhwkbwzovymfbuymymk.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  description: AI tools connect to the Teaflask MCP server as a remote HTTP server that signs in with OAuth; the member picks the organization and read-only, read & write, or per-group tool access.
  docs: https://docs.teaflask.com/teaflask-mcp
  name: MCP OAuth
  protected_resource_metadata: https://api.teaflask.com/.well-known/oauth-protected-resource
  type: oauth2
- description: Not a secret; sent by the assistant with the first request to select the agent, checked against the key's allowed origins, and exchanged for a short-lived visitor token that authenticates the rest of the conversation. Keys are Live or Test.
  docs: https://docs.teaflask.com/publishable-keys
  name: Publishable key
  type: apiKey
- bearerFormat: JWT (HS256)
  description: The customer's backend signs a short-lived HS256 JWT (claims user_id and exp required, email optional, iat recommended) with the organization's end-user JWT secret; the assistant passes it via getEndUserToken. Invalid or expired tokens are rejected with HTTP 401.
  docs: https://docs.teaflask.com/identity
  name: End-user identity token
  scheme: bearer
  type: http
- description: Single sign-on for a team's Teaflask dashboard through its identity provider using SAML (Enterprise plan).
  docs: https://docs.teaflask.com/sso
  name: SAML SSO (dashboard)
  type: saml
slug: teaflask-authentication
source_filename: teaflask-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Teaflask authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.teaflask.com/identity\ndocs: https://docs.teaflask.com/identity\nnote: The published OpenAPI (api.teaflask.com/openapi.json) declares no securitySchemes; its operations are tagged public (health/demo), authed (dashboard session) and webhooks. The schemes below are what the docs state.\nschemes:\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://api.teaflask.com/mcp\n  description: AI tools connect to the Teaflask MCP server as a remote HTTP server that signs in with OAuth; the member picks the organization and read-only, read & write, or per-group tool access.\n  protected_resource_metadata: https://api.teaflask.com/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://vnhwkbwzovymfbuymymk.supabase.co/auth/v1\n  bearer_methods_supported:\n  - header\n  docs: https://docs.teaflask.com/teaflask-mcp\n- name: Publishable key\n  type: apiKey\n  description:\
  \ Not a secret; sent by the assistant with the first request to select the agent, checked against the key's allowed origins, and exchanged for a short-lived visitor token that authenticates the rest of the conversation. Keys are Live or Test.\n  docs: https://docs.teaflask.com/publishable-keys\n- name: End-user identity token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT (HS256)\n  description: The customer's backend signs a short-lived HS256 JWT (claims user_id and exp required, email optional, iat recommended) with the organization's end-user JWT secret; the assistant passes it via getEndUserToken. Invalid or expired tokens are rejected with HTTP 401.\n  docs: https://docs.teaflask.com/identity\n- name: SAML SSO (dashboard)\n  type: saml\n  description: Single sign-on for a team's Teaflask dashboard through its identity provider using SAML (Enterprise plan).\n  docs: https://docs.teaflask.com/sso\n"
source_yaml_url: https://artifacts.apis.io/teaflask/authentication/teaflask-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Artificial Intelligence
- Documentation
- Developer Tools
- MCP
- Embedded Assistants
- Software-as-a-Service
---

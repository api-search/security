---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vespin-openapi-generated.yml
  format: yaml
  label: Vespin API
  slug: vespin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vespin/openapi/_ae-authored/vespin-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Vespin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vespin declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Vespin
provider_slug: vespin
scheme_count: 3
schemes:
- applies_to: Vespin MCP (https://vespin.dev/api/mcp)
  authorization_url: https://vespin.dev/api/auth/oauth2/authorize
  client_id_metadata_document: true
  dpop: true
  dynamic_client_registration: true
  flows:
  - authorization_code
  grant_types_supported:
  - authorization_code
  - client_credentials
  - refresh_token
  issuer: https://vespin.dev/api/auth
  metadata: https://vespin.dev/api/auth/.well-known/oauth-authorization-server
  name: vespin-mcp-oauth
  pkce: S256
  registration_url: https://vespin.dev/api/auth/oauth2/register
  scopes:
  - vespin:mcp
  - offline_access
  token_lifetime: Access token 15 minutes; refresh token expires after 30 days unused
  token_url: https://vespin.dev/api/auth/oauth2/token
  type: oauth2
- applies_to: Vespin API hosted procedures via the vespin CLI
  description: vespin login stores a sign-in (macOS Keychain or ~/.config/vespin/credentials.json); VESPIN_TOKEN supplies "A bearer token used before the stored sign-in, never renewed or stored".
  name: cli-bearer
  scheme: bearer
  source: https://vespin.dev/docs/cli
  type: http
- applies_to: POST /api/automations/{id}/webhook
  description: 'Each automation shows a secret once; send it as Authorization: Bearer <secret>. New secret replaces it and the old one stops working.'
  name: automation-webhook-secret
  scheme: bearer
  source: https://vespin.dev/docs/automations
  type: http
slug: vespin-authentication
source_filename: vespin-authentication.yml
source_heading: Authentication Profile
source_url: https://vespin.dev/docs/vespin-mcp
source_yaml: "name: Vespin authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://vespin.dev/docs/vespin-mcp\ndocs: https://vespin.dev/docs/vespin-mcp\nsources:\n- https://vespin.dev/docs/vespin-mcp\n- https://vespin.dev/docs/cli\n- https://vespin.dev/docs/automations\n- https://vespin.dev/api/auth/.well-known/oauth-authorization-server\n- https://vespin.dev/.well-known/oauth-protected-resource\nschemes:\n- name: vespin-mcp-oauth\n  type: oauth2\n  applies_to: Vespin MCP (https://vespin.dev/api/mcp)\n  flows:\n  - authorization_code\n  grant_types_supported:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  pkce: S256\n  issuer: https://vespin.dev/api/auth\n  authorization_url: https://vespin.dev/api/auth/oauth2/authorize\n  token_url: https://vespin.dev/api/auth/oauth2/token\n  registration_url: https://vespin.dev/api/auth/oauth2/register\n  scopes:\n  - vespin:mcp\n  - offline_access\n  dynamic_client_registration: true\n  client_id_metadata_document:\
  \ true\n  dpop: true\n  token_lifetime: Access token 15 minutes; refresh token expires after 30 days unused\n  metadata: https://vespin.dev/api/auth/.well-known/oauth-authorization-server\n- name: cli-bearer\n  type: http\n  scheme: bearer\n  applies_to: Vespin API hosted procedures via the vespin CLI\n  description: vespin login stores a sign-in (macOS Keychain or ~/.config/vespin/credentials.json); VESPIN_TOKEN supplies \"A bearer token used before the stored sign-in, never renewed or stored\".\n  source: https://vespin.dev/docs/cli\n- name: automation-webhook-secret\n  type: http\n  scheme: bearer\n  applies_to: POST /api/automations/{id}/webhook\n  description: 'Each automation shows a secret once; send it as Authorization: Bearer <secret>. New secret replaces it and the old one stops working.'\n  source: https://vespin.dev/docs/automations\n"
source_yaml_url: https://artifacts.apis.io/vespin/authentication/vespin-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Coding Agents
- AI Agents
- Developer Tools
- MCP
- CLI
- Automation
- Open Source
- Pull Requests
- Workflows
---

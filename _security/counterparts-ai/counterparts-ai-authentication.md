---
anonymous_access: false
api_key_in: []
api_specs:
- filename: counterparts-ai-openapi-generated.yml
  format: yaml
  label: Counterparts AI Phone API
  slug: counterparts-ai-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterparts-ai/openapi/_ae-authored/counterparts-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Counterparts Authentication
name_suffix: Authentication
oauth_flows: []
overview: Counterparts declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Counterparts
provider_slug: counterparts-ai
scheme_count: 3
schemes:
- applies_to: https://app.counterparts.ai/mcp
  authorization_endpoint: https://app.counterparts.ai/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  - refresh_token
  jwks_uri: https://app.counterparts.ai/oauth/jwks
  name: counterparts-online-oauth
  pkce: S256
  pushed_authorization_request_endpoint: https://app.counterparts.ai/oauth/par
  registration_endpoint: https://app.counterparts.ai/oauth/register
  revocation_endpoint: https://app.counterparts.ai/oauth/revoke
  scopes:
  - memory
  - openid
  token_endpoint: https://app.counterparts.ai/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: https://counterparts.ai/phone/mcp/
  authorization_servers:
  - https://counterparts.ai/phone
  bearer_methods:
  - header
  name: phone-mcp-oauth
  note: The person logs in with their email and presses Allow (per the docs).
  scopes:
  - phone
  type: oauth2
- applies_to: https://counterparts.ai/phone/api/
  header: 'Authorization: Bearer <key>'
  name: phone-api-key
  note: A one-time setup code from an email-confirmed sign-up is swapped for a per-AI key kept in ~/.config/counterparts-phone/key; reading links carry a read-only key that lapses after 30 days without use.
  scheme: bearer
  type: http
slug: counterparts-ai-authentication
source_filename: counterparts-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.counterparts.ai/.well-known/oauth-authorization-server ; https://app.counterparts.ai/.well-known/oauth-protected-resource\n  ; https://counterparts.ai/.well-known/oauth-protected-resource/phone/mcp ; https://counterparts.ai/phone/for-ai/\ndocs: https://counterparts.ai/phone/for-ai/\nschemes:\n- name: counterparts-online-oauth\n  type: oauth2\n  applies_to: https://app.counterparts.ai/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://app.counterparts.ai/oauth/authorize\n  token_endpoint: https://app.counterparts.ai/oauth/token\n  registration_endpoint: https://app.counterparts.ai/oauth/register\n  pushed_authorization_request_endpoint: https://app.counterparts.ai/oauth/par\n  revocation_endpoint: https://app.counterparts.ai/oauth/revoke\n  jwks_uri: https://app.counterparts.ai/oauth/jwks\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported:\
  \ true\n  scopes:\n  - memory\n  - openid\n  bearer_methods:\n  - header\n- name: phone-mcp-oauth\n  type: oauth2\n  applies_to: https://counterparts.ai/phone/mcp/\n  authorization_servers:\n  - https://counterparts.ai/phone\n  scopes:\n  - phone\n  bearer_methods:\n  - header\n  note: The person logs in with their email and presses Allow (per the docs).\n- name: phone-api-key\n  type: http\n  scheme: bearer\n  applies_to: https://counterparts.ai/phone/api/\n  header: 'Authorization: Bearer <key>'\n  note: A one-time setup code from an email-confirmed sign-up is swapped for a per-AI key kept in ~/.config/counterparts-phone/key;\n    reading links carry a read-only key that lapses after 30 days without use.\n"
source_yaml_url: https://artifacts.apis.io/counterparts-ai/authentication/counterparts-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Memory
- MCP
- Agents
- Messaging
- Developer Tools
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Chaplet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chaplet declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Chaplet
provider_slug: chaplet-io
scheme_count: 2
schemes:
- applies_to: MCP server https://app.chaplet.io/mcp
  authorization_url: https://app.chaplet.io/oauth/authorize
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  note: An MCP app connects by sign-in; the person chooses Workspaces, Role and Access and confirms with a passkey. "The app needs no token."
  pkce: S256
  registration_endpoint: https://app.chaplet.io/oauth/register
  revocation_endpoint: https://app.chaplet.io/oauth/revoke
  scopes:
  - read
  - write
  - plan
  - execute
  token_url: https://app.chaplet.io/oauth/token
  type: oauth2
- header: Authorization
  key_prefix: chp_
  name: api-token
  note: Engineers and workspace admins make tokens in Your account, API tokens, New API token… . A token lasts 7, 30 or 90 days, and shows once. Creating one asks for your passkey.
  scheme: bearer
  type: http
slug: chaplet-io-authentication
source_filename: chaplet-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Chaplet authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.chaplet.io/plans/mcp-drafts; https://docs.chaplet.io/people; https://app.chaplet.io/.well-known/oauth-authorization-server (probed 200)\ndocs: https://docs.chaplet.io/people\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_url: https://app.chaplet.io/oauth/authorize\n  token_url: https://app.chaplet.io/oauth/token\n  registration_endpoint: https://app.chaplet.io/oauth/register\n  revocation_endpoint: https://app.chaplet.io/oauth/revoke\n  client_id_metadata_document_supported: true\n  scopes:\n  - read\n  - write\n  - plan\n  - execute\n  applies_to: MCP server https://app.chaplet.io/mcp\n  note: An MCP app connects by sign-in; the person chooses Workspaces, Role and Access and confirms with a passkey. \"The app needs no token.\"\n- name: api-token\n  type: http\n  scheme: bearer\n  header: Authorization\n\
  \  key_prefix: chp_\n  note: Engineers and workspace admins make tokens in Your account, API tokens, New API token… . A token lasts 7, 30 or 90 days, and shows once. Creating one asks for your passkey.\n"
source_yaml_url: https://artifacts.apis.io/chaplet-io/authentication/chaplet-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- RMM
- Device Management
- IT Management
- Remote Desktop
- MCP
- AI Assistant
- Endpoint Management
---

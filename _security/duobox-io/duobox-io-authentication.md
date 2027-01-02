---
anonymous_access: true
api_key_in: []
api_specs:
- filename: duobox-io-openapi-generated.yml
  format: yaml
  label: Duobox Tools API
  slug: duobox-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duobox-io/openapi/_ae-authored/duobox-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Duobox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Duobox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Duobox
provider_slug: duobox-io
scheme_count: 2
schemes:
- applies_to: Duobox MCP Server (https://mcp.duobox.io/v1/mcp)
  authorization_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/authorize
  bearer_methods:
  - header
  client_registration:
  - dynamic client registration
  - Client ID Metadata Documents
  dpop_supported: true
  flows:
  - authorization_code
  - refresh_token
  issuer: https://api.duobox.io/api/auth/webmail
  name: DuoboxOAuth
  note: Read from the published discovery documents; no auth endpoint was called.
  pkce: S256
  registration_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/register
  token_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/token
  type: oauth2
- applies_to: Duobox Tools API (https://api.duobox.io/tools/*)
  name: none
  note: '"Auth: None. No account and no API key." (docs)'
  type: none
slug: duobox-io-authentication
source_filename: duobox-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://duobox.io/en/mcp\n- https://duobox.io/en/email-checker\n- https://api.duobox.io/api/auth/webmail/.well-known/oauth-authorization-server\ndocs: https://duobox.io/en/mcp\nschemes:\n- name: DuoboxOAuth\n  type: oauth2\n  applies_to: Duobox MCP Server (https://mcp.duobox.io/v1/mcp)\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  issuer: https://api.duobox.io/api/auth/webmail\n  authorization_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/authorize\n  token_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/token\n  registration_endpoint: https://api.duobox.io/api/auth/webmail/oauth2/register\n  client_registration:\n  - dynamic client registration\n  - Client ID Metadata Documents\n  dpop_supported: true\n  bearer_methods:\n  - header\n  note: Read from the published discovery documents; no auth endpoint was called.\n- name: none\n  type: none\n  applies_to: Duobox Tools API (https://api.duobox.io/tools/*)\n\
  \  note: '\"Auth: None. No account and no API key.\" (docs)'\nsummary: MCP access is OAuth 2.1 with PKCE against the user's Duobox mail account (no API keys); the public Tools API is anonymous and rate limited per IP.\n"
source_yaml_url: https://artifacts.apis.io/duobox-io/authentication/duobox-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Email
- Business Email
- Shared Inbox
- Calendar
- MCP
- AI Agents
- DNS
- Email Deliverability
- Domains
---

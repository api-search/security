---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Linc AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linc AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Linc AI
provider_slug: linc
scheme_count: 3
schemes:
- authorization_server: https://dashboard.withlinc.com
  description: Add Linc AI as a connector in claude.ai, Claude Desktop, ChatGPT or any MCP client that supports sign-in; the user approves the connection and ticks the access the app may have on a Linc AI page. "Leave the OAuth client fields empty."
  lifetime_text: A connection lasts up to 90 days; after that the app asks you to sign in again.
  name: oauth-sign-in
  revocation: Settings → Developer → MCP Tokens → Connected apps, Disconnect.
  type: oauth2
- description: Personal access token created under Settings → Developer → MCP Tokens, with a name, expiry and selected mcp:* scopes. Shown once. Write scopes need an extra confirmation (typing ENABLE_WRITE_SCOPES).
  example_header: 'Authorization: Bearer pmat_YOUR_TOKEN_HERE'
  expiry_text: set the expiry in days (1–365, default 30)
  header: Authorization
  in: header
  name: personal-access-token
  revocation: Revoke per token, or Revoke all tokens; revoked tokens are invalidated immediately.
  scheme: bearer
  token_prefix: pmat_
  type: http
- description: Named tokens created under Settings → Provisioning (SCIM) (org admins only) for an identity provider (Entra ID, Okta) to provision users against the Tenant URL shown there. Token transport is not stated in the docs.
  docs: https://docs.withlinc.com/settings
  name: scim-provisioning-token
  scheme: bearer
  type: http
slug: linc-authentication
source_filename: linc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.withlinc.com/mcp\ndocs: https://docs.withlinc.com/mcp\nnote: No OpenAPI is published; the only programmatic surface is the MCP server at https://dashboard.withlinc.com/api/mcp. Its OAuth protected-resource metadata (RFC 9728) is served at https://dashboard.withlinc.com/.well-known/oauth-protected-resource (read by the probe module; authorization_servers https://dashboard.withlinc.com, bearer_methods_supported header).\nschemes:\n- name: oauth-sign-in\n  type: oauth2\n  description: Add Linc AI as a connector in claude.ai, Claude Desktop, ChatGPT or any MCP client that supports sign-in; the user approves the connection and ticks the access the app may have on a Linc AI page. \"Leave the OAuth client fields empty.\"\n  authorization_server: https://dashboard.withlinc.com\n  lifetime_text: A connection lasts up to 90 days; after that the app asks you to sign in again.\n  revocation: Settings → Developer → MCP Tokens\
  \ → Connected apps, Disconnect.\n- name: personal-access-token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  token_prefix: pmat_\n  example_header: 'Authorization: Bearer pmat_YOUR_TOKEN_HERE'\n  description: Personal access token created under Settings → Developer → MCP Tokens, with a name, expiry and selected mcp:* scopes. Shown once. Write scopes need an extra confirmation (typing ENABLE_WRITE_SCOPES).\n  expiry_text: set the expiry in days (1–365, default 30)\n  revocation: Revoke per token, or Revoke all tokens; revoked tokens are invalidated immediately.\n- name: scim-provisioning-token\n  type: http\n  scheme: bearer\n  description: Named tokens created under Settings → Provisioning (SCIM) (org admins only) for an identity provider (Entra ID, Okta) to provision users against the Tenant URL shown there. Token transport is not stated in the docs.\n  docs: https://docs.withlinc.com/settings\n"
source_yaml_url: https://artifacts.apis.io/linc/authentication/linc-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Process Intelligence
- Artificial Intelligence
- AI Agents
- Process Mining
- Enterprise AI
- Workflow Automation
---

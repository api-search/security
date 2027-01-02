---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sytex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sytex declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sytex
provider_slug: sytex-io
scheme_count: 3
schemes:
- description: API tokens are created in Settings > Roles and approvals > API tokens. Each token has a Client ID and a Client secret ("works like a password"). The token acts as an API service user (or an assigned staff member) and carries that user's roles. The secret is shown once; a named recipient must retrieve it within 7 days. Secrets can be rotated keeping Client ID, user and roles.
  evidence: https://help.sytex.io/en/articles/17760348-run-via-api-with-files
  format: 'Authorization: Token <YOUR_TOKEN>'
  header: Authorization
  in: header
  name: api-token
  provisioning: 'Sytex enables API access: if your organization needs integrations, request it from your Account Manager or the sales team.'
  scheme: token
  type: http
- description: The hosted MCP server (mcp.sytex.io / mcp.eu.sytex.io) publishes OAuth protected-resource metadata and acts under the signed-in user's permissions (see mcp/sytex-io-mcp.yml).
  evidence: mcp/sytex-io-mcp.yml
  name: mcp-oauth
  type: oauth2
- description: '`sytex login` opens the browser sign-in (password or SSO) and an Authorize your assistant page; `sytex login --no-browser` prints a link and waits for a pasted code.'
  evidence: https://help.sytex.io/en/articles/17761355-installing-the-sytex-cli
  name: cli-browser-login
  type: interactive
slug: sytex-io-authentication
source_filename: sytex-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Sytex authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://help.sytex.io/en/articles/17760449-api-token-activation-and-use\ndocs: https://help.sytex.io/en/articles/17760449-api-token-activation-and-use\nnote: No OpenAPI is published; profile read from the help center. The full endpoint reference (https://app.sytex.io/help/1619) redirects to the auth.sytex.io sign-in page (HTTP 200 login shell), so it is gated.\nschemes:\n- name: api-token\n  type: http\n  scheme: token\n  in: header\n  header: Authorization\n  format: 'Authorization: Token <YOUR_TOKEN>'\n  evidence: https://help.sytex.io/en/articles/17760348-run-via-api-with-files\n  description: >-\n    API tokens are created in Settings > Roles and approvals > API tokens. Each token has a Client ID and a Client secret\n    (\"works like a password\"). The token acts as an API service user (or an assigned staff member) and carries that user's roles.\n    The secret is shown once; a named recipient\
  \ must retrieve it within 7 days. Secrets can be rotated keeping Client ID, user and roles.\n  provisioning: \"Sytex enables API access: if your organization needs integrations, request it from your Account Manager or the sales team.\"\n- name: mcp-oauth\n  type: oauth2\n  description: The hosted MCP server (mcp.sytex.io / mcp.eu.sytex.io) publishes OAuth protected-resource metadata and acts under the signed-in user's permissions (see mcp/sytex-io-mcp.yml).\n  evidence: mcp/sytex-io-mcp.yml\n- name: cli-browser-login\n  type: interactive\n  description: \"`sytex login` opens the browser sign-in (password or SSO) and an Authorize your assistant page; `sytex login --no-browser` prints a link and waits for a pasted code.\"\n  evidence: https://help.sytex.io/en/articles/17761355-installing-the-sytex-cli\nsso:\n  supported: true\n  docs: https://help.sytex.io/en/articles/17760327-access-to-sytex-via-sso\n"
source_yaml_url: https://artifacts.apis.io/sytex-io/authentication/sytex-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Field Operations
- Infrastructure
- Telecommunications
- Network Rollout
- Project Management
- Workflow Automation
- Artificial Intelligence
- MCP
---

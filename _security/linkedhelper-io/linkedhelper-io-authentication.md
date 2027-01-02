---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Linked Helper Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linked Helper declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Linked Helper
provider_slug: linkedhelper-io
scheme_count: 2
schemes:
- applies_to: https://mcp.us1.cdb.linkedhelper.io/
  format: 'Authorization: Bearer <your MCP token>'
  header: Authorization
  in: header
  issuance: Account manager > Settings > MCP tokens > Create token. The token is shown only once; create a separate token per app or computer.
  lifetime: A token works until you delete it; apps using a deleted token lose access immediately.
  name: MCP token
  observed: 'Anonymous request returned 401 with "WWW-Authenticate: Bearer" and {"message":"Missing or invalid integration token"} (probed 2026-12-25).'
  rotation: After a password reset, Linked Helper asks you to check your MCP tokens and delete any you do not recognize.
  scheme: bearer
  scope: A token gives access to your workspaces, LinkedIn accounts and their data (no finer-grained scopes are documented).
  type: http
- applies_to: per-campaign incoming webhook URL
  name: Incoming webhook URL
  note: The incoming webhooks article shows the Make.com HTTP step configured with "Authentication type - no authentication"; the URL itself is the only credential documented.
  type: none
slug: linkedhelper-io-authentication
source_filename: linkedhelper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://support.linkedhelper.com/hc/en-us/articles/41415594614930-Linked-Helper-MCP-server-connect-Claude-ChatGPT-Cursor-and-other-AI-assistants\ndocs: https://support.linkedhelper.com/hc/en-us/articles/41415594614930-Linked-Helper-MCP-server-connect-Claude-ChatGPT-Cursor-and-other-AI-assistants\nschemes:\n- name: MCP token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <your MCP token>'\n  applies_to: https://mcp.us1.cdb.linkedhelper.io/\n  issuance: Account manager > Settings > MCP tokens > Create token. The token is shown only once; create a separate token per app or computer.\n  lifetime: A token works until you delete it; apps using a deleted token lose access immediately.\n  rotation: After a password reset, Linked Helper asks you to check your MCP tokens and delete any you do not recognize.\n  scope: A token gives access to your workspaces, LinkedIn accounts and\
  \ their data (no finer-grained scopes are documented).\n  observed: 'Anonymous request returned 401 with \"WWW-Authenticate: Bearer\" and {\"message\":\"Missing or invalid integration token\"} (probed 2026-12-25).'\n- name: Incoming webhook URL\n  type: none\n  applies_to: per-campaign incoming webhook URL\n  note: The incoming webhooks article shows the Make.com HTTP step configured with \"Authentication type - no authentication\"; the URL itself is the only credential documented.\noauth: none documented; /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server on the MCP host returned 404.\n"
source_yaml_url: https://artifacts.apis.io/linkedhelper-io/authentication/linkedhelper-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- LinkedIn Automation
- Lead Generation
- Sales Automation
- Outreach
- Recruiting
- CRM Integration
- MCP
- Webhook
---

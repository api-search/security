---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Odapp.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Odapp.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Odapp.io
provider_slug: odapp-io
scheme_count: 1
schemes:
- applies_to: https://odapp.io/mcp (MCP tool calls; initialize and tools/list are public)
  format: Bearer <Odapp agent session ID>
  header: Authorization
  in: header
  name: odappAgentSession
  provisioning: Created by an account-authenticated client via POST /api/agents ({"name","type":"mcp_client"}) then POST /api/agent-sessions ({agentId, authType mcp_session, scopes, campaignIds, maxSpendUsd, expiresAt}); the returned session.agent_session_id is the credential.
  revocation: A 401 means the session credential is missing, invalid, expired, or revoked.
  scheme: bearer
  scoping: Each session is limited by scopes (example campaign:read), campaign IDs (an empty list permits all campaigns owned by the account), a spending allowance (maxSpendUsd) and an expiry.
  type: http
slug: odapp-io-authentication
source_filename: odapp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://odapp.io/mcp-guide.html\ndocs: https://odapp.io/mcp-guide.html\nschemes:\n- name: odappAgentSession\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <Odapp agent session ID>\n  applies_to: https://odapp.io/mcp (MCP tool calls; initialize and tools/list are public)\n  provisioning: Created by an account-authenticated client via POST /api/agents ({\"name\",\"type\":\"mcp_client\"}) then POST /api/agent-sessions ({agentId, authType mcp_session, scopes, campaignIds, maxSpendUsd, expiresAt}); the returned session.agent_session_id is the credential.\n  scoping: Each session is limited by scopes (example campaign:read), campaign IDs (an empty list permits all campaigns owned by the account), a spending allowance (maxSpendUsd) and an expiry.\n  revocation: A 401 means the session credential is missing, invalid, expired, or revoked.\noauth: false\nnotes: 'The guide states: \"This connection\
  \ uses a manually supplied Odapp session credential. It does not offer an OAuth sign-in flow.\" The account authentication used to call /api/agents is not documented publicly. /.well-known/oauth-protected-resource and /.well-known/oauth-authorization-server on odapp.io both returned 404 (2026-12-25).'\n"
source_yaml_url: https://artifacts.apis.io/odapp-io/authentication/odapp-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Audiobooks
- Publishing
- Text-to-Speech
- MCP
- Book Marketing
- Authors
---

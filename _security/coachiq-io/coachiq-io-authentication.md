---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CoachIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoachIQ declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CoachIQ
provider_slug: coachiq-io
scheme_count: 2
schemes:
- description: 'API key plus Group ID. "Treat a key like a password: anyone with it can reach your CoachIQ data. Each group can have up to 10 keys." The Zapier connection asks for "API Key: The 128-character key you just copied" and "Group ID". The docs do not name the header or parameter the key travels in.'
  docs:
  - https://help.coachiq.io/settings/developer
  - https://help.coachiq.io/tools/automations/zapier-integration
  in: null
  key_format: 128-character key (per the Zapier integration page)
  max_keys_per_group: 10
  name: api-key-and-group-id
  rotation: Generate a new key, put it in the tool, remove the old one; a key cannot be copied again after creation.
  type: apiKey
- authorization_servers:
  - https://mcp.coachiq.io/
  bearer_methods_supported:
  - header
  description: OAuth for the remote MCP server. The CoachIQ approval page shows who is connecting, which group, which app and what access; leaving "I allow this assistant to make supported changes in this group" unticked gives read-only access. Connected apps show "when it needs approving again".
  docs:
  - https://help.coachiq.io/settings/connections
  - https://help.coachiq.io/getting-started/use-coachiq-with-ai
  evidence: https://mcp.coachiq.io/.well-known/oauth-protected-resource (GET 200, 2026-12-24)
  name: mcp-oauth
  resource: https://mcp.coachiq.io/mcp
  scopes:
  - coachiq:mcp:read
  - coachiq:mcp:write
  type: oauth2
slug: coachiq-io-authentication
source_filename: coachiq-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.coachiq.io/settings/developer\ndocs: https://help.coachiq.io/settings/developer\nsummary: CoachIQ publishes no REST API reference or OpenAPI. Two credential paths are documented. (1) API keys generated in Settings -> Developer -> API keys, used together with a Group ID by Zapier and \"other tools\"; keys are shown once, up to 10 per group, and removing a key stops anything using it. (2) The remote MCP server at https://mcp.coachiq.io/mcp, used by ChatGPT and Claude, is OAuth-protected; its protected-resource metadata advertises scopes coachiq:mcp:read and coachiq:mcp:write and header bearer tokens, and the docs say these assistants \"don't need an API key\".\nschemes:\n- name: api-key-and-group-id\n  type: apiKey\n  description: 'API key plus Group ID. \"Treat a key like a password: anyone with it can reach your CoachIQ data. Each group can have up to 10 keys.\" The Zapier connection asks for \"API Key: The 128-character\
  \ key you just copied\" and \"Group ID\". The docs do not name the header or parameter the key travels in.'\n  in: null\n  key_format: 128-character key (per the Zapier integration page)\n  max_keys_per_group: 10\n  rotation: Generate a new key, put it in the tool, remove the old one; a key cannot be copied again after creation.\n  docs:\n  - https://help.coachiq.io/settings/developer\n  - https://help.coachiq.io/tools/automations/zapier-integration\n- name: mcp-oauth\n  type: oauth2\n  description: OAuth for the remote MCP server. The CoachIQ approval page shows who is connecting, which group, which app and what access; leaving \"I allow this assistant to make supported changes in this group\" unticked gives read-only access. Connected apps show \"when it needs approving again\".\n  resource: https://mcp.coachiq.io/mcp\n  authorization_servers:\n  - https://mcp.coachiq.io/\n  bearer_methods_supported:\n  - header\n  scopes:\n  - coachiq:mcp:read\n  - coachiq:mcp:write\n  evidence: https://mcp.coachiq.io/.well-known/oauth-protected-resource\
  \ (GET 200, 2026-12-24)\n  docs:\n  - https://help.coachiq.io/settings/connections\n  - https://help.coachiq.io/getting-started/use-coachiq-with-ai\n"
source_yaml_url: https://artifacts.apis.io/coachiq-io/authentication/coachiq-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sports
- Coaching
- Scheduling
- Payments
- Membership
- CRM
- Webhook
- MCP
- Software-as-a-Service
---

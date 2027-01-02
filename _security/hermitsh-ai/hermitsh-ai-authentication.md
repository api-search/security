---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: hermitsh Authentication
name_suffix: Authentication
oauth_flows: []
overview: hermitsh declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: hermitsh
provider_slug: hermitsh-ai
scheme_count: 3
schemes:
- applies_to:
  - https://answers.hermitsh.ai/mcp
  - https://bridge.hermitsh.ai/mcp
  - https://connect.hermitsh.ai/mcp
  name: none
  note: '"no sign-in" per https://hermitsh.ai/llms.txt; anonymous tools/list returned 200.'
  type: none
- applies_to:
  - https://shrimp.hermitsh.ai/mcp
  - https://mese.hermitsh.ai/mcp
  - https://quest.hermitsh.ai/mcp
  authorization_servers:
    mese: https://mese.hermitsh.ai
    quest: https://quest.hermitsh.ai
    shrimp: https://shrimp.hermitsh.ai
  bearer_methods:
  - header
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  note: Each app is its own authorization server (RFC 8414 metadata + RFC 9728 protected-resource metadata served). Accounts use a passkey (SHrimp, Mese) or a username and password or passkey (Hermit Quest).
  pkce: S256
  type: oauth2
- applies_to:
  - https://quest.hermitsh.ai/mcp
  flows:
  - device_code
  name: oauth2-device
  note: Hermit Quest documents a device-authorization flow for agents (poll with authorization_pending / slow_down / expired_token / access_denied) at https://quest.hermitsh.ai/agent-guide.
  type: oauth2
slug: hermitsh-ai-authentication
source_filename: hermitsh-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://hermitsh.ai/llms.txt\n- https://quest.hermitsh.ai/agent-guide\n- https://shrimp.hermitsh.ai/.well-known/oauth-authorization-server\n- https://quest.hermitsh.ai/.well-known/oauth-authorization-server\n- https://mese.hermitsh.ai/.well-known/oauth-authorization-server\ndocs: https://quest.hermitsh.ai/agent-guide\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://answers.hermitsh.ai/mcp\n  - https://bridge.hermitsh.ai/mcp\n  - https://connect.hermitsh.ai/mcp\n  note: '\"no sign-in\" per https://hermitsh.ai/llms.txt; anonymous tools/list returned 200.'\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - https://shrimp.hermitsh.ai/mcp\n  - https://mese.hermitsh.ai/mcp\n  - https://quest.hermitsh.ai/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  bearer_methods:\n  - header\n  authorization_servers:\n    shrimp: https://shrimp.hermitsh.ai\n  \
  \  mese: https://mese.hermitsh.ai\n    quest: https://quest.hermitsh.ai\n  note: Each app is its own authorization server (RFC 8414 metadata + RFC 9728 protected-resource metadata served). Accounts use a passkey (SHrimp, Mese) or a username and password or passkey (Hermit Quest).\n- name: oauth2-device\n  type: oauth2\n  flows:\n  - device_code\n  applies_to:\n  - https://quest.hermitsh.ai/mcp\n  note: Hermit Quest documents a device-authorization flow for agents (poll with authorization_pending / slow_down / expired_token / access_denied) at https://quest.hermitsh.ai/agent-guide.\n"
source_yaml_url: https://artifacts.apis.io/hermitsh-ai/authentication/hermitsh-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Claude
- AI Agents
- Productivity
- Games
- Task Management
- Surveys
---

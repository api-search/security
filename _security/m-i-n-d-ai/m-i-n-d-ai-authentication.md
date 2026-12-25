---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MIND Authentication
name_suffix: Authentication
oauth_flows: []
overview: MIND declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: MIND
provider_slug: m-i-n-d-ai
scheme_count: 3
schemes:
- applies_to: https://m-i-n-d.ai/developer/v1
  evidence: Runtimes that aren't MCP hosts can call the same surface as a REST API at https://m-i-n-d.ai/developer/v1 with an X-API-Key header
  header: X-API-Key
  in: header
  key_prefix: mind_
  name: Developer API key
  type: apiKey
- applies_to: https://www.m-i-n-d.ai/mcp
  evidence: 'Server URL https://www.m-i-n-d.ai/mcp, header Authorization: Bearer mind_<your key>'
  name: MCP bearer key
  scheme: bearer
  type: http
- applies_to: https://www.m-i-n-d.ai/mcp
  evidence: the one-paste flow uses standard OAuth. When you click Connect, MIND creates a dedicated access key for that tool
  name: MCP OAuth connect
  type: oauth2
slug: m-i-n-d-ai-authentication
source_filename: m-i-n-d-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.m-i-n-d.ai/mcp.html\ndocs: https://www.m-i-n-d.ai/mcp.html\nschemes:\n- name: Developer API key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: https://m-i-n-d.ai/developer/v1\n  key_prefix: mind_\n  evidence: Runtimes that aren't MCP hosts can call the same surface as a REST API at https://m-i-n-d.ai/developer/v1 with an X-API-Key header\n- name: MCP bearer key\n  type: http\n  scheme: bearer\n  applies_to: https://www.m-i-n-d.ai/mcp\n  evidence: 'Server URL https://www.m-i-n-d.ai/mcp, header Authorization: Bearer mind_<your key>'\n- name: MCP OAuth connect\n  type: oauth2\n  applies_to: https://www.m-i-n-d.ai/mcp\n  evidence: 'the one-paste flow uses standard OAuth. When you click Connect, MIND creates a dedicated access key for that tool'\nkey_management: Keys are created and revoked at m-i-n-d.ai > Settings > Developer > API Keys; revoking a key disconnects that tool.\nenv_vars: [MIND_API_KEY,\
  \ MIND_BASE_URL, MIND_ACCOUNT]\ndelegation: The X-MIND-Account header (MIND_ACCOUNT in the npm server) runs calls in a MIND shared with you, using your own key (CHANGELOG 0.34.0).\n"
source_yaml_url: https://artifacts.apis.io/m-i-n-d-ai/authentication/m-i-n-d-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Knowledge Graph
- Second Brain
- Personal Knowledge Management
- Agent Memory
- Model Context Protocol
---

---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LexSocket Authentication
name_suffix: Authentication
oauth_flows: []
overview: LexSocket declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LexSocket
provider_slug: lexsocket-ai
scheme_count: 3
schemes:
- evidence: No API keys required. Free tier available with 25 requests/hour.
  name: anonymous-free-tier
  source: https://raw.githubusercontent.com/lexsocket/mcp-tenders/main/README.md
  type: none
- env_var: LEXSOCKET_API_KEY
  evidence: MCP Registry remotes for io.github.lexsocket/mcp-ted and mcp-eurlex declare a required secret header x-api-key.
  header: x-api-key
  in: header
  name: x-api-key
  source: https://registry.modelcontextprotocol.io/v0/servers?search=lexsocket
  type: apiKey
- evidence: Authenticate by running /mcp in Claude Code and completing the OAuth2 login flow in their browser
  name: oauth2-login
  note: No authorization server metadata could be fetched (mcp.lexsocket.ai reset TLS on 2026-12-24).
  source: https://raw.githubusercontent.com/lexsocket/tenders/main/skills/hello/SKILL.md
  type: oauth2
slug: lexsocket-ai-authentication
source_filename: lexsocket-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://raw.githubusercontent.com/lexsocket/mcp-tenders/main/README.md\n- https://registry.modelcontextprotocol.io/v0/servers?search=lexsocket\n- https://raw.githubusercontent.com/lexsocket/tenders/main/skills/hello/SKILL.md\nsummary: 'The provider documents three inconsistent auth stories for its MCP server: anonymous free tier, an x-api-key\n  header, and an OAuth2 browser login.'\nschemes:\n- name: anonymous-free-tier\n  type: none\n  evidence: No API keys required. Free tier available with 25 requests/hour.\n  source: https://raw.githubusercontent.com/lexsocket/mcp-tenders/main/README.md\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  env_var: LEXSOCKET_API_KEY\n  evidence: MCP Registry remotes for io.github.lexsocket/mcp-ted and mcp-eurlex declare a required secret header\n    x-api-key.\n  source: https://registry.modelcontextprotocol.io/v0/servers?search=lexsocket\n- name: oauth2-login\n \
  \ type: oauth2\n  evidence: Authenticate by running /mcp in Claude Code and completing the OAuth2 login flow in their browser\n  source: https://raw.githubusercontent.com/lexsocket/tenders/main/skills/hello/SKILL.md\n  note: No authorization server metadata could be fetched (mcp.lexsocket.ai reset TLS on 2026-12-24).\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/lexsocket-ai/authentication/lexsocket-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Public Procurement
- Tenders
- EU Law
- Legal
- Government Data
- Search
---

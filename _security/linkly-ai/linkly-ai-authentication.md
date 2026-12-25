---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Linkly AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linkly AI declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Linkly AI
provider_slug: linkly-ai
scheme_count: 4
schemes:
- applies_to: http://127.0.0.1:60606/mcp and the linkly mcp stdio bridge
  name: local
  type: none
- applies_to: LAN access to the desktop app (token generated in the app, regenerable)
  header: 'Authorization: Bearer <your access token>'
  name: lan-token
  scheme: bearer
  type: http
- applies_to: https://mcp.linkly.ai/mcp
  description: OAuth 2.1 authorization flow triggered automatically when an online AI app (ChatGPT, Claude.ai) first connects to https://mcp.linkly.ai/mcp.
  name: oauth
  type: oauth2
- applies_to: https://mcp.linkly.ai/mcp
  description: Keys created on the dashboard Security page; used by the CLI (linkly auth set-key, or saved by linkly auth login) for --remote.
  name: api-key
  prefix: lkai_
  type: apiKey
slug: linkly-ai-authentication
source_filename: linkly-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://linkly.ai/docs/en/use-in-remote.md\ndocs: https://linkly.ai/docs/en/use-mcp.md\nname: Linkly AI authentication\nschemes:\n- name: local\n  type: none\n  applies_to: http://127.0.0.1:60606/mcp and the linkly mcp stdio bridge\n- name: lan-token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <your access token>'\n  applies_to: LAN access to the desktop app (token generated in the app, regenerable)\n- name: oauth\n  type: oauth2\n  description: OAuth 2.1 authorization flow triggered automatically when an online\n    AI app (ChatGPT, Claude.ai) first connects to https://mcp.linkly.ai/mcp.\n  applies_to: https://mcp.linkly.ai/mcp\n- name: api-key\n  type: apiKey\n  prefix: lkai_\n  description: Keys created on the dashboard Security page; used by the CLI (linkly\n    auth set-key, or saved by linkly auth login) for --remote.\n  applies_to: https://mcp.linkly.ai/mcp\nnote: 'The Linkly Pages MCP server (https://mcp.pages.linkly.ai/mcp)\
  \ is not covered\n  here: neither pages.linkly.ai/docs/agents.md nor pages.linkly.ai/llms.txt, as fetched\n  2026-12-24, describes its auth scheme or scopes.'\n"
source_yaml_url: https://artifacts.apis.io/linkly-ai/authentication/linkly-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- Search
- Document Search
- MCP
- AI Agents
- Knowledge Base
- CLI
---

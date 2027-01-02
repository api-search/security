---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: SkimNews Authentication
name_suffix: Authentication
oauth_flows: []
overview: SkimNews declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SkimNews
provider_slug: skimnews-com
scheme_count: 1
schemes:
- evidence: 'MCP server: https://skimnews.com/mcp ... Streamable HTTP, no authentication, read-only.'
  surface: MCP server https://skimnews.com/mcp
  type: none
slug: skimnews-com-authentication
source_filename: skimnews-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skimnews.com/llms.txt\ndocs: https://skimnews.com/llms.txt\nname: SkimNews authentication\nschemes:\n- type: none\n  surface: MCP server https://skimnews.com/mcp\n  evidence: \"MCP server: https://skimnews.com/mcp ... Streamable HTTP, no authentication, read-only.\"\nnote: No OpenAPI securitySchemes exist (no REST contract is published). The only programmatic surface, the remote MCP server, is documented as unauthenticated; RSS (https://skimnews.com/rss.xml) is also public.\n"
source_yaml_url: https://artifacts.apis.io/skimnews-com/authentication/skimnews-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- News
- News Aggregation
- AI Summarization
- Media
- MCP
- RSS
- Newsletters
---

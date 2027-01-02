---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Link Prospector Authentication
name_suffix: Authentication
oauth_flows: []
overview: Link Prospector declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Link Prospector
provider_slug: linkprospector-io
scheme_count: 2
schemes:
- applies_to: https://linkprospector.io/mcp
  description: claude.ai, Claude Desktop and ChatGPT connect by signing in (OAuth). Sign in to Link Prospector, choose the team to connect and click Allow.
  name: mcp-oauth
  requirements: You need to be an owner, assistant or outreach member of the team you choose.
  revocation: Disconnect the app under Settings > AI connections; it stops working straight away.
  type: oauth2
- applies_to: https://linkprospector.io/mcp
  description: Claude Code and Cursor use a token from Settings > AI connections in your account.
  name: mcp-token
  note: Header form not stated on the page; bearer is the MCP streamable-http convention, recorded as the scheme type only.
  scheme: bearer
  type: http
slug: linkprospector-io-authentication
source_filename: linkprospector-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://linkprospector.io/ai-connections\ndocs: https://linkprospector.io/ai-connections#setup\nsummary: The only programmatic surface is the remote MCP server at https://linkprospector.io/mcp. Hosted AI apps connect via OAuth sign-in to a chosen team; developer tools use a bearer token issued in the account. No public REST API or API-key program is documented.\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://linkprospector.io/mcp\n  description: \"claude.ai, Claude Desktop and ChatGPT connect by signing in (OAuth). Sign in to Link Prospector, choose the team to connect and click Allow.\"\n  requirements: \"You need to be an owner, assistant or outreach member of the team you choose.\"\n  revocation: Disconnect the app under Settings > AI connections; it stops working straight away.\n- name: mcp-token\n  type: http\n  scheme: bearer\n  applies_to: https://linkprospector.io/mcp\n  description: \"Claude Code\
  \ and Cursor use a token from Settings > AI connections in your account.\"\n  note: Header form not stated on the page; bearer is the MCP streamable-http convention, recorded as the scheme type only.\n"
source_yaml_url: https://artifacts.apis.io/linkprospector-io/authentication/linkprospector-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SEO
- Link Building
- Outreach
- Marketing
- MCP
- AI Agents
---

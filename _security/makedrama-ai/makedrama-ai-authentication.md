---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MakeDrama Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeDrama declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MakeDrama
provider_slug: makedrama-ai
scheme_count: 2
schemes:
- applies_to:
  - https://makedrama.ai/api/mcp
  - https://makedrama.ai/api/claude/mcp
  evidence: '"How do I sign in? Your client opens a MakeDrama sign-in page once." (https://makedrama.ai/drama-mcp)'
  name: mcp-client-sign-in
  note: Typed oauth2 from the MCP-client sign-in flow the docs describe; the docs do not name OAuth explicitly.
  type: oauth2
- applies_to:
  - https://makedrama.ai/api/open/mcp
  evidence: '"Add https://makedrama.ai/api/open/mcp as a remote MCP server. It needs no sign-in and has free tools" (https://makedrama.ai/drama-mcp)'
  name: none
  type: none
slug: makedrama-ai-authentication
source_filename: makedrama-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://makedrama.ai/drama-mcp\ndocs: https://makedrama.ai/integrations\nnote: MakeDrama publishes no OpenAPI and no API keys. Its surface is three remote MCP servers. The docs describe sign-in\n  only from the user's side (the client opens a MakeDrama sign-in page once; MakeDrama sign-in is an emailed 6-digit code,\n  no password). The grant type, scopes and token endpoints are not documented and were not probed.\nschemes:\n- name: mcp-client-sign-in\n  type: oauth2\n  applies_to:\n  - https://makedrama.ai/api/mcp\n  - https://makedrama.ai/api/claude/mcp\n  evidence: '\"How do I sign in? Your client opens a MakeDrama sign-in page once.\" (https://makedrama.ai/drama-mcp)'\n  note: Typed oauth2 from the MCP-client sign-in flow the docs describe; the docs do not name OAuth explicitly.\n- name: none\n  type: none\n  applies_to:\n  - https://makedrama.ai/api/open/mcp\n  evidence: '\"Add https://makedrama.ai/api/open/mcp as a remote\
  \ MCP server. It needs no sign-in and has free tools\" (https://makedrama.ai/drama-mcp)'\naccount_sign_in:\n  evidence: '\"Enter your email and we send a 6-digit code to type on the page. There is no password to make.\" (https://makedrama.ai/support)'\n"
source_yaml_url: https://artifacts.apis.io/makedrama-ai/authentication/makedrama-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Short Drama
- Storytelling
- MCP
- Generative Media
---

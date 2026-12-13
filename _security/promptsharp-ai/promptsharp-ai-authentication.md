---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PromptSharp Authentication
name_suffix: Authentication
oauth_flows: []
overview: PromptSharp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PromptSharp
provider_slug: promptsharp-ai
scheme_count: 2
schemes:
- evidence: Pass it as a Bearer token (or, for clients that only support URL config, as a ?token= query parameter).
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
- evidence: 'Any MCP client that only allows a URL Append your token as a query parameter: https://promptsharp.ai/mcp?token=YOUR_TOKEN'
  location: query
  name: token query
  type: apiKey
slug: promptsharp-ai-authentication
source_filename: promptsharp-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://promptsharp.ai/mcp-setup
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://promptsharp.ai/mcp-setup\nsources:\n- https://promptsharp.ai/mcp-setup\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Pass it as a Bearer token (or, for clients that only support URL config, as a ?token= query parameter).\n  location: header\n  header: Authorization\n- type: apiKey\n  name: token query\n  evidence: 'Any MCP client that only allows a URL Append your token as a query parameter: https://promptsharp.ai/mcp?token=YOUR_TOKEN'\n  location: query\ndocs: https://promptsharp.ai/mcp-setup\n"
source_yaml_url: https://artifacts.apis.io/promptsharp-ai/authentication/promptsharp-ai-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Productivity
- Content
- Professional
- Daily
---

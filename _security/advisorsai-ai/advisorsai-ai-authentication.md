---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: Advisors AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Advisors AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Advisors AI
provider_slug: advisorsai-ai
scheme_count: 1
schemes:
- applies_to:
  - https://advisorsai.ai/mcp
  - https://advisorsai.ai/store-readiness-mcp
  evidence: 'server card declares "authentication": {"required": false}; tools/list returned 200 anonymously'
  type: none
slug: advisorsai-ai-authentication
source_filename: advisorsai-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://advisorsai.ai/.well-known/mcp/server-card.json; MCP initialize/tools/list on https://advisorsai.ai/mcp and https://advisorsai.ai/store-readiness-mcp\nschemes:\n- type: none\n  applies_to:\n  - https://advisorsai.ai/mcp\n  - https://advisorsai.ai/store-readiness-mcp\n  evidence: 'server card declares \"authentication\": {\"required\": false}; tools/list returned 200 anonymously'\nnote: Customer portal accounts (https://advisorsai.ai/login.html, register.html) are for ordering services on the website and are not an API credential.\n  /.well-known/oauth-protected-resource and oauth-authorization-server both 404.\n"
source_yaml_url: https://artifacts.apis.io/advisorsai-ai/authentication/advisorsai-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- MCP
- AI Readiness
- Generative Engine Optimization
- AI Agents
- Consulting
- Saudi Arabia
---

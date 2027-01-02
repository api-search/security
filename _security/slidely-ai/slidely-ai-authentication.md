---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slidely-ai-openapi-generated.yml
  format: yaml
  label: Slidely AI API
  slug: slidely-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidely-ai/openapi/_ae-authored/slidely-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Slidely AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slidely AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Slidely AI
provider_slug: slidely-ai
scheme_count: 2
schemes:
- applies_to: Slidely AI API (https://api.slidely.ai)
  evidence: https://slidely-ai.notion.site/api-docs
  header: x-api-key
  in: header
  name: ApiKeyAuth
  obtain: To get an API Key and purchase credits, please write to @Apoorve Singhal at apoorve@slidely.ai
  type: apiKey
- applies_to: Slidely MCP Server (https://prod.slidely.ai/mcp)
  authorization_servers:
  - https://asfozqtzkogunrbjzzju.supabase.co/auth/v1
  bearer_methods:
  - header
  challenge: 'Anonymous POST to https://prod.slidely.ai/mcp returned 401 with WWW-Authenticate: Bearer error="invalid_token", resource_metadata=... (probed 2026-12-23)'
  evidence: https://slidely.ai/mcp
  name: McpOAuth
  resource_metadata: https://prod.slidely.ai/.well-known/oauth-protected-resource/mcp
  scopes:
  - openid
  - email
  - profile
  type: oauth2
slug: slidely-ai-authentication
source_filename: slidely-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://slidely-ai.notion.site/api-docs\n- https://slidely.ai/mcp\n- https://prod.slidely.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://slidely.ai/api-docs\nsummary: The beta REST API authenticates every request with an API key in the x-api-key header; keys (and credits) are issued on request by the Slidely team. The remote MCP server uses OAuth bearer tokens tied to the user's Slidely account, with Supabase Auth as the authorization server named in its RFC 9728 protected-resource metadata.\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to: Slidely AI API (https://api.slidely.ai)\n  obtain: To get an API Key and purchase credits, please write to @Apoorve Singhal at apoorve@slidely.ai\n  evidence: https://slidely-ai.notion.site/api-docs\n- name: McpOAuth\n  type: oauth2\n  applies_to: Slidely MCP Server (https://prod.slidely.ai/mcp)\n  bearer_methods:\n  - header\n\
  \  authorization_servers:\n  - https://asfozqtzkogunrbjzzju.supabase.co/auth/v1\n  scopes:\n  - openid\n  - email\n  - profile\n  resource_metadata: https://prod.slidely.ai/.well-known/oauth-protected-resource/mcp\n  challenge: 'Anonymous POST to https://prod.slidely.ai/mcp returned 401 with WWW-Authenticate: Bearer error=\"invalid_token\", resource_metadata=... (probed 2026-12-23)'\n  evidence: https://slidely.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/slidely-ai/authentication/slidely-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Presentations
- PowerPoint
- Productivity
- Generative AI
- MCP
- Enterprise
---

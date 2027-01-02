---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: flutch-ai-api-datasets-api-openapi.yml
  format: yaml
  label: Flutch API / Datasets API
  slug: flutch-ai-api-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-datasets-api-openapi.yml
- filename: flutch-ai-api-external-api-openapi.yml
  format: yaml
  label: Flutch API / External API
  slug: flutch-ai-api-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-external-api-openapi.yml
- filename: flutch-ai-graph-registry-api-openapi.yml
  format: yaml
  label: Flutch Graph Registry API
  slug: flutch-ai-graph-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-graph-registry-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flutch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flutch secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Flutch
provider_slug: flutch-ai
scheme_count: 1
schemes:
- description: Flutch API key (prefix flutch_), created on the console API keys page.
  in: header
  name: X-API-Key
  parameter: X-API-Key
  sources:
  - openapi/flutch-ai-openapi.yml
  type: apiKey
slug: flutch-ai-authentication
source_filename: flutch-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://flutch.ai/docs/agent-api.md; openapi/flutch-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: X-API-Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Flutch API key (prefix flutch_), created on the console API keys page.\n  sources:\n  - openapi/flutch-ai-openapi.yml\ndocs: https://flutch.ai/docs/agent-api\ndetail: All Agent API requests send the API key in X-API-Key. The console shows a key once and Flutch keeps only\n  its SHA-256 hash; a revoked key stops working at once (https://flutch.ai/security). The model router takes the\n  same key as a Bearer token (https://flutch.ai/router). The MCP server uses OAuth 2.1 with an email code (https://mcp.flutch.ai/).\nother_surfaces:\n- surface: https://router.flutch.ai/v1\n  type: http\n  scheme: bearer\n  source: https://flutch.ai/router\n- surface: https://mcp.flutch.ai/mcp\n  type: oauth2\n  scopes:\n \
  \ - mcp\n  metadata: https://mcp.flutch.ai/.well-known/oauth-protected-resource\n  source: https://mcp.flutch.ai/\n"
source_yaml_url: https://artifacts.apis.io/flutch-ai/authentication/flutch-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Conversational AI
- Customer Service
- Chatbots
- MCP
- LLM Router
---

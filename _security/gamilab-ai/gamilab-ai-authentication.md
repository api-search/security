---
anonymous_access: true
api_key_in: []
api_specs:
- filename: gamilab-ai-health-api-openapi.yml
  format: yaml
  label: Gami Lab Health API
  slug: gamilab-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-health-api-openapi.yml
- filename: gamilab-ai-industries-api-openapi.yml
  format: yaml
  label: Gami Lab Industries API
  slug: gamilab-ai-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-industries-api-openapi.yml
- filename: gamilab-ai-match-api-openapi.yml
  format: yaml
  label: Gami Lab Match API
  slug: gamilab-ai-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-match-api-openapi.yml
- filename: gamilab-ai-search-api-openapi.yml
  format: yaml
  label: Gami Lab Search API
  slug: gamilab-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Gami Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gami Lab declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gami Lab
provider_slug: gamilab-ai
scheme_count: 1
schemes:
- description: 'Public read-only API and MCP server; no login or API key. Agent card declares authentication {type: none}; llms.txt states "Read-only, no login required". The OpenAPI declares no securitySchemes.'
  evidence: https://gamilab.ai/tenders/agent-card.json
  name: anonymous
  type: none
slug: gamilab-ai-authentication
source_filename: gamilab-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gamilab.ai/tenders/agent-card.json\n- https://gamilab.ai/tenders/llms.txt\n- https://mcp.gamilab.ai/tenders/openapi.json\ndocs: https://gamilab.ai/tenders/\nschemes:\n- type: none\n  name: anonymous\n  description: 'Public read-only API and MCP server; no login or API key. Agent card declares authentication {type: none}; llms.txt states \"Read-only, no login required\". The OpenAPI declares no securitySchemes.'\n  evidence: https://gamilab.ai/tenders/agent-card.json\nsummary:\n  auth_required: false\n"
source_yaml_url: https://artifacts.apis.io/gamilab-ai/authentication/gamilab-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Public Procurement
- Tenders
- Government
- European Union
- Open Data
- MCP
- Business Processes
- AI Agents
---

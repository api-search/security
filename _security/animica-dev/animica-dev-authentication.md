---
anonymous_access: true
api_key_in: []
api_specs:
- filename: animica-dev-generations-api-openapi.yml
  format: yaml
  label: Animica Generations API
  slug: animica-dev-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-generations-api-openapi.yml
- filename: animica-dev-mkt-api-openapi.yml
  format: yaml
  label: Animica Mkt API
  slug: animica-dev-mkt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-mkt-api-openapi.yml
- filename: animica-dev-models-api-openapi.yml
  format: yaml
  label: Animica Models API
  slug: animica-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-models-api-openapi.yml
- filename: animica-dev-tiers-api-openapi.yml
  format: yaml
  label: Animica Tiers API
  slug: animica-dev-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-tiers-api-openapi.yml
- filename: animica-dev-chat-completions-api-openapi.yml
  format: yaml
  label: Animica Chat Completions API
  slug: animica-dev-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/animica-dev/openapi/animica-dev-chat-completions-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Animica Authentication
name_suffix: Authentication
oauth_flows: []
overview: Animica declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Animica
provider_slug: animica-dev
scheme_count: 3
schemes:
- applies_to: Free AI API (/v1/*) and media generation
  description: No API key required (any placeholder Authorization header is also accepted).
  evidence: OpenAPI info.description; .well-known/ai-plugin.json auth.type none
  type: none
- applies_to: Python Cloud (/api/cloud/v1) and marketplace APIs
  description: Developer Center (https://animica.dev/dev) creates anm_mkt_ API keys (Bearer auth).
  evidence: llms.txt, Python Cloud section
  key_prefix: anm_mkt_
  scheme: bearer
  type: http
- applies_to: optional higher AI rate limits via the MCP server
  description: Optional Animica API key (anm_live_...) for higher AI rate limits; the server works without it.
  evidence: MCP registry entry dev.animica/animica environmentVariables ANIMICA_API_KEY
  key_prefix: anm_live_
  scheme: bearer
  type: http
slug: animica-dev-authentication
source_filename: animica-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Animica authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/animicaorg/all/HEAD/sites/animica.dev/openapi.json\ndocs: https://raw.githubusercontent.com/animicaorg/all/HEAD/sites/animica.dev/llms.txt\nschemes:\n- type: none\n  applies_to: Free AI API (/v1/*) and media generation\n  description: No API key required (any placeholder Authorization header is also accepted).\n  evidence: OpenAPI info.description; .well-known/ai-plugin.json auth.type none\n- type: http\n  scheme: bearer\n  applies_to: Python Cloud (/api/cloud/v1) and marketplace APIs\n  key_prefix: anm_mkt_\n  description: 'Developer Center (https://animica.dev/dev) creates anm_mkt_ API keys (Bearer auth).'\n  evidence: llms.txt, Python Cloud section\n- type: http\n  scheme: bearer\n  applies_to: optional higher AI rate limits via the MCP server\n  key_prefix: anm_live_\n  description: Optional Animica API key (anm_live_...) for higher AI rate limits; the server\
  \ works without it.\n  evidence: MCP registry entry dev.animica/animica environmentVariables ANIMICA_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/animica-dev/authentication/animica-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Blockchain
- Artificial Intelligence
- Inference
- MCP
- Cryptocurrency
- OpenAI-Compatible
---

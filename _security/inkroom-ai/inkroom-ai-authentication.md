---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inkroom-ai-openapi-generated.yml
  format: yaml
  label: InkRoom OpenAI-Compatible Image API
  slug: openai-compatible-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkroom-ai/openapi/_ae-authored/inkroom-ai-openapi-generated.yml
- filename: inkroom-ai-openapi-generated.yml
  format: yaml
  label: InkRoom Asynchronous Image Batch API
  slug: async-image-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkroom-ai/openapi/_ae-authored/inkroom-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: InkRoom AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: InkRoom AI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: InkRoom AI
provider_slug: inkroom-ai
scheme_count: 3
schemes:
- applies_to:
  - OpenAI-compatible /v1
  - Asynchronous image batch API
  - /api/usage
  format: Bearer $INKROOM_API_KEY
  header: Authorization
  key_prefix: sk-
  name: Public API Key (Bearer)
  scheme: bearer
  type: http
- applies_to:
  - Gemini-compatible /v1beta
  header: x-goog-api-key
  in: header
  name: Gemini-compatible API key header
  type: apiKey
- applies_to:
  - Remote MCP https://mcp.inkroom.ai
  header: Authorization
  key_prefix: ink_mcp_
  name: MCP Token (Bearer)
  note: Created per user with Scopes on the MCP Server account page; not interchangeable with API keys
  scheme: bearer
  type: http
slug: inkroom-ai-authentication
source_filename: inkroom-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: InkRoom authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://inkroom.ai/en/docs\n- https://inkroom.ai/en/docs?section=mcp\n- https://inkroom.ai/integrations/n8n\ndocs: https://inkroom.ai/en/docs\nschemes:\n- name: Public API Key (Bearer)\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer $INKROOM_API_KEY\n  key_prefix: sk-\n  applies_to:\n  - OpenAI-compatible /v1\n  - Asynchronous image batch API\n  - /api/usage\n- name: Gemini-compatible API key header\n  type: apiKey\n  in: header\n  header: x-goog-api-key\n  applies_to:\n  - Gemini-compatible /v1beta\n- name: MCP Token (Bearer)\n  type: http\n  scheme: bearer\n  header: Authorization\n  key_prefix: ink_mcp_\n  applies_to:\n  - Remote MCP https://mcp.inkroom.ai\n  note: Created per user with Scopes on the MCP Server account page; not interchangeable with API keys\nnote: Docs state MCP tokens and /v1 or /v1beta API keys are separate credentials and cannot be mixed. No\
  \ OAuth flow is documented for the API.\n"
source_yaml_url: https://artifacts.apis.io/inkroom-ai/authentication/inkroom-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Image Generation
- Artificial Intelligence
- E-Commerce
- MCP
- Generative AI
- Batch Processing
---

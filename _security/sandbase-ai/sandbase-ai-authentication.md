---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sandbase-ai-account-api-openapi.yml
  format: yaml
  label: SandBase Account API
  slug: sandbase-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-account-api-openapi.yml
- filename: sandbase-ai-agents-api-openapi.yml
  format: yaml
  label: SandBase Agents API
  slug: sandbase-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-agents-api-openapi.yml
- filename: sandbase-ai-chat-completions-api-openapi.yml
  format: yaml
  label: SandBase Chat Completions API
  slug: sandbase-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-chat-completions-api-openapi.yml
- filename: sandbase-ai-embeddings-api-openapi.yml
  format: yaml
  label: SandBase Embeddings API
  slug: sandbase-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-embeddings-api-openapi.yml
- filename: sandbase-ai-gemini-api-openapi.yml
  format: yaml
  label: SandBase Gemini API
  slug: sandbase-ai-gemini-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-gemini-api-openapi.yml
- filename: sandbase-ai-images-api-openapi.yml
  format: yaml
  label: SandBase Images API
  slug: sandbase-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-images-api-openapi.yml
- filename: sandbase-ai-mcp-connections-api-openapi.yml
  format: yaml
  label: SandBase MCP Connections API
  slug: sandbase-ai-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-mcp-connections-api-openapi.yml
- filename: sandbase-ai-messages-api-openapi.yml
  format: yaml
  label: SandBase Messages API
  slug: sandbase-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-messages-api-openapi.yml
- filename: sandbase-ai-models-api-openapi.yml
  format: yaml
  label: SandBase Models API
  slug: sandbase-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-models-api-openapi.yml
- filename: sandbase-ai-official-native-api-api-openapi.yml
  format: yaml
  label: SandBase Official Native API
  slug: sandbase-ai-official-native-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-official-native-api-api-openapi.yml
- filename: sandbase-ai-responses-api-openapi.yml
  format: yaml
  label: SandBase Responses API
  slug: sandbase-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-responses-api-openapi.yml
- filename: sandbase-ai-secrets-api-openapi.yml
  format: yaml
  label: SandBase Secrets API
  slug: sandbase-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-secrets-api-openapi.yml
- filename: sandbase-ai-sessions-api-openapi.yml
  format: yaml
  label: SandBase Sessions API
  slug: sandbase-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-sessions-api-openapi.yml
- filename: sandbase-ai-skills-api-openapi.yml
  format: yaml
  label: SandBase Skills API
  slug: sandbase-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-skills-api-openapi.yml
- filename: sandbase-ai-tasks-api-openapi.yml
  format: yaml
  label: SandBase Tasks API
  slug: sandbase-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-tasks-api-openapi.yml
- filename: sandbase-ai-webhooks-api-openapi.yml
  format: yaml
  label: SandBase Webhooks API
  slug: sandbase-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandbase-ai/openapi/sandbase-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for SandBase public API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: SandBase Authentication
name_suffix: Authentication
oauth_flows: []
overview: SandBase declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: SandBase
provider_slug: sandbase-ai
scheme_count: 4
schemes:
- evidence: 'Include the key in the Authorization header: http Authorization : Bearer sk-your-api-key'
  header: Authorization
  how_to_obtain: Create API keys via the SandBase Console
  location: header
  name: Authorization Bearer
  type: http-bearer
- evidence: 'Anthropic Messages: x-api-key header Include the key in the x-api-key header: http x-api-key : sk-your-api-key'
  header: x-api-key
  how_to_obtain: Create API keys via the SandBase Console
  location: header
  name: Anthropic x-api-key
  type: apiKey
- evidence: 'Gemini GenerateContent and Interactions operations accept x-goog-api-key , Authorization: Bearer … , or the key query parameter, in that priority order.'
  header: x-goog-api-key
  how_to_obtain: Create API keys via the SandBase Console
  location: header
  name: Google Gemini x-goog-api-key
  type: apiKey
- evidence: 'Gemini GenerateContent and Interactions operations accept x-goog-api-key , Authorization: Bearer … , or the key query parameter, in that priority order.'
  how_to_obtain: Create API keys via the SandBase Console
  location: query
  name: Google Gemini query key
  type: apiKey
slug: sandbase-ai-authentication
source_filename: sandbase-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.sandbase.ai/docs/api-reference/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.sandbase.ai/docs/api-reference/authentication\nsources:\n- https://www.sandbase.ai/docs/api-reference/authentication\n- https://www.sandbase.ai/docs/getting-started/api-keys\n- https://www.sandbase.ai/docs/agents/api-credentials\n- https://www.sandbase.ai/docs/getting-started/quickstart\ndescription: Authentication methods for SandBase public API\nschemes:\n- type: http-bearer\n  name: Authorization Bearer\n  evidence: 'Include the key in the Authorization header: http Authorization : Bearer sk-your-api-key'\n  location: header\n  header: Authorization\n  how_to_obtain: Create API keys via the SandBase Console\n- type: apiKey\n  name: Anthropic x-api-key\n  evidence: 'Anthropic Messages: x-api-key header Include the key in the x-api-key header: http x-api-key : sk-your-api-key'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create API keys via the SandBase\
  \ Console\n- type: apiKey\n  name: Google Gemini x-goog-api-key\n  evidence: 'Gemini GenerateContent and Interactions operations accept x-goog-api-key , Authorization: Bearer … , or the key query parameter,\n    in that priority order.'\n  location: header\n  header: x-goog-api-key\n  how_to_obtain: Create API keys via the SandBase Console\n- type: apiKey\n  name: Google Gemini query key\n  evidence: 'Gemini GenerateContent and Interactions operations accept x-goog-api-key , Authorization: Bearer … , or the key query parameter,\n    in that priority order.'\n  location: query\n  how_to_obtain: Create API keys via the SandBase Console\nnote: No OAuth2 flows are documented. 1 extracted row(s) were dropped because their quote was not on the page.\ndocs: https://www.sandbase.ai/docs/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/sandbase-ai/authentication/sandbase-ai-authentication.yml
summary_line: 4 schemes
tags:
- AI Agents
- LLM APIs
- Data API
- Image/video APIs
- Sandbox
---

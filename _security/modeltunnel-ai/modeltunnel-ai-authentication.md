---
anonymous_access: false
api_key_in: []
api_specs:
- filename: modeltunnel-ai-openapi-generated.yml
  format: yaml
  label: ModelTunnel Chat Completions API
  slug: modeltunnel-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modeltunnel-ai/openapi/_ae-authored/modeltunnel-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ModelTunnel Authentication
name_suffix: Authentication
oauth_flows: []
overview: ModelTunnel declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ModelTunnel
provider_slug: modeltunnel-ai
scheme_count: 3
schemes:
- applies_to: https://modeltunnel.ai/v1 (Chat Completions API) and https://modeltunnel.ai/mcp (MCP server)
  description: 'API key sent as "Authorization: Bearer sk-mt-...". Keys are created on the API page of the console, start with sk-mt- and are shown once.'
  key_prefix: sk-mt-
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to: https://modeltunnel.ai/v1
  description: 'The same sk-mt- key may alternatively be sent as "x-api-key: sk-mt-...".'
  header: x-api-key
  in: header
  name: apiKeyHeader
  type: apiKey
- applies_to: https://modeltunnel.ai/x402
  description: 'x402 Facilitator: /verify and /settle require "Authorization: Bearer fk_..."; /supported is public. fk_ keys are created in the Facilitator console after logging in by signing a message with an EVM wallet (EIP-6963), and are shown once.'
  docs: https://modeltunnel.ai/docs/facilitator
  key_prefix: fk_
  name: facilitatorKey
  scheme: bearer
  type: http
slug: modeltunnel-ai-authentication
source_filename: modeltunnel-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://modeltunnel.ai/docs/api\ndocs: https://modeltunnel.ai/docs/api\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key sent as \"Authorization: Bearer sk-mt-...\". Keys are created on the API page of the console, start with sk-mt- and are shown once.'\n  key_prefix: sk-mt-\n  applies_to: https://modeltunnel.ai/v1 (Chat Completions API) and https://modeltunnel.ai/mcp (MCP server)\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'The same sk-mt- key may alternatively be sent as \"x-api-key: sk-mt-...\".'\n  applies_to: https://modeltunnel.ai/v1\n- name: facilitatorKey\n  type: http\n  scheme: bearer\n  description: 'x402 Facilitator: /verify and /settle require \"Authorization: Bearer fk_...\"; /supported is public. fk_ keys are created in the Facilitator console after logging in by signing a message with an EVM wallet (EIP-6963), and are shown once.'\n\
  \  key_prefix: fk_\n  applies_to: https://modeltunnel.ai/x402\n  docs: https://modeltunnel.ai/docs/facilitator\noauth2: false\nnotes: No OAuth2/OIDC is documented; API keys are scoped by the permissions assigned to the key and user (GET /models filters models accordingly).\n"
source_yaml_url: https://artifacts.apis.io/modeltunnel-ai/authentication/modeltunnel-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Gateway
- Large Language Models
- Image Generation
- Video Generation
- Chat Completions
- OpenAI Compatible
---

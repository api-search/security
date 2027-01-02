---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vimmerse-agent-api-openapi.yml
  format: yaml
  label: Vimmerse Agent API
  slug: vimmerse-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-agent-api-openapi.yml
- filename: vimmerse-asset-api-openapi.yml
  format: yaml
  label: Vimmerse Asset API
  slug: vimmerse-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-asset-api-openapi.yml
- filename: vimmerse-audio-api-openapi.yml
  format: yaml
  label: Vimmerse Audio API
  slug: vimmerse-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-audio-api-openapi.yml
- filename: vimmerse-event-api-openapi.yml
  format: yaml
  label: Vimmerse Event API
  slug: vimmerse-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-event-api-openapi.yml
- filename: vimmerse-image-api-openapi.yml
  format: yaml
  label: Vimmerse Image API
  slug: vimmerse-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-image-api-openapi.yml
- filename: vimmerse-media-api-openapi.yml
  format: yaml
  label: Vimmerse Media API
  slug: vimmerse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-media-api-openapi.yml
- filename: vimmerse-other-api-openapi.yml
  format: yaml
  label: Vimmerse Other API
  slug: vimmerse-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-other-api-openapi.yml
- filename: vimmerse-statistics-api-openapi.yml
  format: yaml
  label: Vimmerse Statistics API
  slug: vimmerse-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-statistics-api-openapi.yml
- filename: vimmerse-story-api-openapi.yml
  format: yaml
  label: Vimmerse Story API
  slug: vimmerse-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-story-api-openapi.yml
- filename: vimmerse-text-api-openapi.yml
  format: yaml
  label: Vimmerse Text API
  slug: vimmerse-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-text-api-openapi.yml
- filename: vimmerse-video-api-openapi.yml
  format: yaml
  label: Vimmerse Video API
  slug: vimmerse-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-video-api-openapi.yml
- filename: vimmerse-workflow-api-openapi.yml
  format: yaml
  label: Vimmerse Workflow API
  slug: vimmerse-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-workflow-api-openapi.yml
- filename: vimmerse-zeroclick-api-openapi.yml
  format: yaml
  label: Vimmerse Zeroclick API
  slug: vimmerse-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-zeroclick-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: Vimmerse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vimmerse secures its APIs with apiKey, http, and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vimmerse
provider_slug: vimmerse
scheme_count: 6
schemes:
- description: 'Pay-per-use access. An unpaid call returns 402 Payment Required with a signed challenge; settle it with a supported payment method (x402 or MPP today) and retry with the proof in this header (x402) or as Authorization: Payment (MPP; use ZC-Agent-Authorization for a separate buyer bearer). No upstream API key is needed, and an agent without a payment method can set one up instantly at no cost.'
  in: header
  name: payPerUse
  parameter: x-payment
  sources:
  - openapi/vimmerse-agents-openapi.yml
  type: apiKey
- description: 'Agent identity credential, required on every call: register once (anonymous registration is one free API call; the recipe is at https://agents.vimmerse.net/auth.md), exchange the assertion for an access token, and send Authorization: Bearer <token> - or ZC-Agent-Authorization: Bearer <token> when Authorization carries an MPP Payment credential. A call without it answers 401 bearer_required before '
  name: agentBearer
  scheme: bearer
  sources:
  - openapi/vimmerse-agents-openapi.yml
  type: http
- description: Signed $0 x402 proof from the 402 challenge
  in: header
  name: sellerAgentX402
  parameter: Payment-Signature
  sources:
  - openapi/vimmerse-agents-openapi.yml
  type: apiKey
- description: Signed $0 MPP proof from the 402 challenge
  name: sellerAgentMpp
  scheme: Payment
  sources:
  - openapi/vimmerse-agents-openapi.yml
  type: http
- in: header
  name: APIKeyHeader
  parameter: X-Api-Key
  sources:
  - openapi/vimmerse-openapi.yml
  type: apiKey
- api: Vimmerse MCP Server
  authorization_endpoint: https://api.vimmerse.net/auth/authorize
  authorization_server: https://api.vimmerse.net
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  name: mcpOAuth
  note: The /agents page offers "Email Account (Recommended)" OAuth sign-in or a "Dedicated Key" for the remote MCP server.
  scopes:
  - mcp:tools
  - openid
  - profile
  - email
  source: https://api.vimmerse.net/.well-known/oauth-authorization-server (HTTP 200)
  type: oauth2
slug: vimmerse-authentication
source_filename: vimmerse-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/vimmerse-agents-openapi.yml, openapi/vimmerse-openapi.yml; https://vimmerse-api.redoc.ly; https://www.vimmerse.net/agents; https://api.vimmerse.net/.well-known/oauth-protected-resource;\n  https://api.vimmerse.net/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: payPerUse\n  type: apiKey\n  in: header\n  parameter: x-payment\n  description: 'Pay-per-use access. An unpaid call returns 402 Payment Required with a signed challenge; settle it with a supported payment method (x402 or MPP today) and retry with the proof in this header\n    (x402) or as Authorization: Payment (MPP; use ZC-Agent-Authorization for a separate buyer bearer). No upstream API key is needed, and an agent without a payment method can set one up instantly at no\n    cost.'\n  sources:\n  - openapi/vimmerse-agents-openapi.yml\n- name: agentBearer\n  type: http\n\
  \  scheme: bearer\n  description: 'Agent identity credential, required on every call: register once (anonymous registration is one free API call; the recipe is at https://agents.vimmerse.net/auth.md), exchange the assertion\n    for an access token, and send Authorization: Bearer <token> - or ZC-Agent-Authorization: Bearer <token> when Authorization carries an MPP Payment credential. A call without it answers 401 bearer_required\n    before '\n  sources:\n  - openapi/vimmerse-agents-openapi.yml\n- name: sellerAgentX402\n  type: apiKey\n  in: header\n  parameter: Payment-Signature\n  description: Signed $0 x402 proof from the 402 challenge\n  sources:\n  - openapi/vimmerse-agents-openapi.yml\n- name: sellerAgentMpp\n  type: http\n  scheme: Payment\n  description: Signed $0 MPP proof from the 402 challenge\n  sources:\n  - openapi/vimmerse-agents-openapi.yml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/vimmerse-openapi.yml\n- name:\
  \ mcpOAuth\n  type: oauth2\n  api: Vimmerse MCP Server\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  authorization_server: https://api.vimmerse.net\n  authorization_endpoint: https://api.vimmerse.net/auth/authorize\n  scopes:\n  - mcp:tools\n  - openid\n  - profile\n  - email\n  source: https://api.vimmerse.net/.well-known/oauth-authorization-server (HTTP 200)\n  note: The /agents page offers \"Email Account (Recommended)\" OAuth sign-in or a \"Dedicated Key\" for the remote MCP server.\ndocs: https://vimmerse-api.redoc.ly\n"
source_yaml_url: https://artifacts.apis.io/vimmerse/authentication/vimmerse-authentication.yml
summary_line: apiKey/http/oauth2 · 6 schemes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Generative AI
- Audio
- MCP
- Agentic Commerce
- Media
---

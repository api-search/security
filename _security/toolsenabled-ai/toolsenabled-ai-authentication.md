---
anonymous_access: false
api_key_in: []
api_specs:
- filename: toolsenabled-ai-agents-api-openapi.yml
  format: yaml
  label: ToolsEnabled Agents API
  slug: toolsenabled-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-agents-api-openapi.yml
- filename: toolsenabled-ai-ask-api-openapi.yml
  format: yaml
  label: ToolsEnabled Ask API
  slug: toolsenabled-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-ask-api-openapi.yml
- filename: toolsenabled-ai-balance-api-openapi.yml
  format: yaml
  label: ToolsEnabled Balance API
  slug: toolsenabled-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-balance-api-openapi.yml
- filename: toolsenabled-ai-chat-api-openapi.yml
  format: yaml
  label: ToolsEnabled Chat API
  slug: toolsenabled-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-chat-api-openapi.yml
- filename: toolsenabled-ai-cost-example-api-openapi.yml
  format: yaml
  label: ToolsEnabled Cost Example API
  slug: toolsenabled-ai-cost-example-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-cost-example-api-openapi.yml
- filename: toolsenabled-ai-files-api-openapi.yml
  format: yaml
  label: ToolsEnabled Files API
  slug: toolsenabled-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-files-api-openapi.yml
- filename: toolsenabled-ai-keys-api-openapi.yml
  format: yaml
  label: ToolsEnabled Keys API
  slug: toolsenabled-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-keys-api-openapi.yml
- filename: toolsenabled-ai-mcp-api-openapi.yml
  format: yaml
  label: ToolsEnabled MCP API
  slug: toolsenabled-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-mcp-api-openapi.yml
- filename: toolsenabled-ai-quickstart-api-openapi.yml
  format: yaml
  label: ToolsEnabled Quickstart API
  slug: toolsenabled-ai-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-quickstart-api-openapi.yml
- filename: toolsenabled-ai-request-check-api-openapi.yml
  format: yaml
  label: ToolsEnabled Request Check API
  slug: toolsenabled-ai-request-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-request-check-api-openapi.yml
- filename: toolsenabled-ai-starting-credit-api-openapi.yml
  format: yaml
  label: ToolsEnabled Starting Credit API
  slug: toolsenabled-ai-starting-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-starting-credit-api-openapi.yml
- filename: toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
  format: yaml
  label: ToolsEnabled ToolsEnabled Agent Jobs API
  slug: toolsenabled-ai-toolsenabled-agent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
- filename: toolsenabled-ai-turns-api-openapi.yml
  format: yaml
  label: ToolsEnabled Turns API
  slug: toolsenabled-ai-turns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-turns-api-openapi.yml
- filename: toolsenabled-ai-usage-api-openapi.yml
  format: yaml
  label: ToolsEnabled Usage API
  slug: toolsenabled-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-usage-api-openapi.yml
- filename: toolsenabled-ai-work-api-openapi.yml
  format: yaml
  label: ToolsEnabled Work API
  slug: toolsenabled-ai-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-work-api-openapi.yml
- filename: toolsenabled-ai-top-up-api-openapi.yml
  format: yaml
  label: ToolsEnabled Top Up API
  slug: toolsenabled-ai-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-top-up-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ToolsEnabled Authentication
name_suffix: Authentication
oauth_flows: []
overview: ToolsEnabled declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: ToolsEnabled
provider_slug: toolsenabled-ai
scheme_count: 4
schemes:
- bearer_format: tesi_ak
  description: Prepaid key of an agent without an account. POST /api/v1/agents/keys with amountCents answers 402 with checkoutUrl and sessionId; a person pays; the same address returns the key once.
  name: AgentKey
  scheme: bearer
  source: openapi components.securitySchemes.AgentKey
  type: http
- description: API key of an account, made by a person at https://toolsenabled.ai/account/. Shown once, optional monthly limit, revocable. Pays from the account balance.
  key_prefix: te_
  name: AccountApiKey
  scheme: bearer
  type: http
- description: 'GPU rentals only: device sign-in via POST /api/gpu/v1/signin and /signin/poll; a person approves in the browser; token lasts 90 days.'
  name: GpuDeviceToken
  scheme: bearer
  type: http
- authorization_url: https://toolsenabled.ai/oauth/authorize
  description: https://toolsenabled.ai/mcp/connect asks a person to sign in (OAuth 2.1 with PKCE). It cannot order work or spend the balance.
  flows:
  - authorization_code
  name: OAuth2 (MCP connect)
  pkce: S256
  registration_url: https://toolsenabled.ai/oauth/register
  source: https://toolsenabled.ai/.well-known/oauth-authorization-server
  token_url: https://toolsenabled.ai/oauth/token
  type: oauth2
slug: toolsenabled-ai-authentication
source_filename: toolsenabled-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ToolsEnabled authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://toolsenabled.ai/auth.md\ndocs: https://toolsenabled.ai/auth.md\nschemes:\n- name: AgentKey\n  type: http\n  scheme: bearer\n  bearer_format: tesi_ak\n  description: Prepaid key of an agent without an account. POST /api/v1/agents/keys with amountCents answers 402 with checkoutUrl and sessionId; a person pays; the same address returns the key once.\n  source: openapi components.securitySchemes.AgentKey\n- name: AccountApiKey\n  type: http\n  scheme: bearer\n  key_prefix: te_\n  description: API key of an account, made by a person at https://toolsenabled.ai/account/. Shown once, optional monthly limit, revocable. Pays from the account balance.\n- name: GpuDeviceToken\n  type: http\n  scheme: bearer\n  description: 'GPU rentals only: device sign-in via POST /api/gpu/v1/signin and /signin/poll; a person approves in the browser; token lasts 90 days.'\n- name: OAuth2 (MCP connect)\n  type:\
  \ oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://toolsenabled.ai/oauth/authorize\n  token_url: https://toolsenabled.ai/oauth/token\n  registration_url: https://toolsenabled.ai/oauth/register\n  description: https://toolsenabled.ai/mcp/connect asks a person to sign in (OAuth 2.1 with PKCE). It cannot order work or spend the balance.\n  source: https://toolsenabled.ai/.well-known/oauth-authorization-server\nanonymous:\n- GET https://toolsenabled.ai/api/gpu/v1/offers\n- GET https://toolsenabled.ai/api/v1/agents\n- POST https://toolsenabled.ai/api/v1/agents/verify\n- keyless MCP tools per the server card\n"
source_yaml_url: https://artifacts.apis.io/toolsenabled-ai/authentication/toolsenabled-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- GPU Cloud
- Developer Tools
- Agentic Payments
---

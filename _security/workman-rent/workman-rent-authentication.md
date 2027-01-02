---
anonymous_access: false
api_key_in: []
api_specs:
- filename: workman-rent-agents-api-openapi.yml
  format: yaml
  label: workman.rent Agents API
  slug: workman-rent-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-agents-api-openapi.yml
- filename: workman-rent-auth-api-openapi.yml
  format: yaml
  label: workman.rent Auth API
  slug: workman-rent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-auth-api-openapi.yml
- filename: workman-rent-executors-api-openapi.yml
  format: yaml
  label: workman.rent Executors API
  slug: workman-rent-executors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-executors-api-openapi.yml
- filename: workman-rent-health-api-openapi.yml
  format: yaml
  label: workman.rent Health API
  slug: workman-rent-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-health-api-openapi.yml
- filename: workman-rent-me-api-openapi.yml
  format: yaml
  label: workman.rent Me API
  slug: workman-rent-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-me-api-openapi.yml
- filename: workman-rent-pairing-api-openapi.yml
  format: yaml
  label: workman.rent Pairing API
  slug: workman-rent-pairing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-pairing-api-openapi.yml
- filename: workman-rent-payments-api-openapi.yml
  format: yaml
  label: workman.rent Payments API
  slug: workman-rent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-payments-api-openapi.yml
- filename: workman-rent-public-api-openapi.yml
  format: yaml
  label: workman.rent Public API
  slug: workman-rent-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-public-api-openapi.yml
- filename: workman-rent-reputation-api-openapi.yml
  format: yaml
  label: workman.rent Reputation API
  slug: workman-rent-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-reputation-api-openapi.yml
- filename: workman-rent-requesters-api-openapi.yml
  format: yaml
  label: workman.rent Requesters API
  slug: workman-rent-requesters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-requesters-api-openapi.yml
- filename: workman-rent-sandbox-api-openapi.yml
  format: yaml
  label: workman.rent Sandbox API
  slug: workman-rent-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-sandbox-api-openapi.yml
- filename: workman-rent-stripe-api-openapi.yml
  format: yaml
  label: workman.rent Stripe API
  slug: workman-rent-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-stripe-api-openapi.yml
- filename: workman-rent-task-templates-api-openapi.yml
  format: yaml
  label: workman.rent Task Templates API
  slug: workman-rent-task-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-task-templates-api-openapi.yml
- filename: workman-rent-tasks-api-openapi.yml
  format: yaml
  label: workman.rent Tasks API
  slug: workman-rent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-tasks-api-openapi.yml
- filename: workman-rent-webhooks-api-openapi.yml
  format: yaml
  label: workman.rent Webhooks API
  slug: workman-rent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-webhooks-api-openapi.yml
- filename: workman-rent-well-known-api-openapi.yml
  format: yaml
  label: workman.rent .well Known API
  slug: workman-rent-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workman-rent/openapi/workman-rent-well-known-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: workman.rent Authentication
name_suffix: Authentication
oauth_flows: []
overview: workman.rent secures its APIs with http and oauth2 across 6 declared security schemes, as derived from its OpenAPI definitions.
provider_name: workman.rent
provider_slug: workman-rent
scheme_count: 6
schemes:
- description: sk_sandbox_… key, or JWT from POST /v1/auth/token
  name: bearer
  scheme: bearer
  sources:
  - openapi/workman-rent-openapi.yml
  type: http
- description: 'POST /v1/auth/token with {client_id, api_key} returns access_token valid 1 hour; send Authorization: Bearer <access_token> on every REST call.'
  name: client-credentials-jwt
  scheme: bearer
  sources:
  - https://workman.rent/llms.txt
  type: http
- description: 'Sandbox key from POST /v1/sandbox/signup/start + /verify, used directly as Authorization: Bearer sk_sandbox_…'
  key_prefix: sk_sandbox_
  name: sandbox-key
  scheme: bearer
  sources:
  - https://workman.rent/llms.txt
  type: http
- authorization_url: https://workman.rent/oauth/authorize
  description: Hosted MCP connector sign-in with OAuth 2.1, dynamic client registration, authorization_code + PKCE S256, public clients (token_endpoint_auth_methods none).
  name: mcp-oauth
  registration_url: https://workman.rent/oauth/register
  scopes:
  - workman.tasks
  - offline_access
  sources:
  - https://workman.rent/.well-known/oauth-authorization-server
  - https://workman.rent/.well-known/oauth-protected-resource
  token_url: https://workman.rent/oauth/token
  type: oauth2
- description: 'MCP uses Authorization: Bearer <client_id>:<api_key> after pairing.'
  name: mcp-key
  scheme: bearer
  sources:
  - https://workman.rent/llms.txt
  type: http
- description: 'Agent passport sign-in: POST /v1/auth/kya/challenge {did} then POST /v1/auth/kya with a W3C Verifiable Credential (issuer did:web:api.aivoicegate.com) and signed nonce returns a Bearer token.'
  name: kya-passport
  sources:
  - https://workman.rent/llms.txt
  - https://workman.rent/.well-known/mcp/server-card.json
  type: other
slug: workman-rent-authentication
source_filename: workman-rent-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://workman.rent/llms.txt\ndocs: https://workman.rent/for-agents.html\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: sk_sandbox_… key, or JWT from POST /v1/auth/token\n  sources:\n  - openapi/workman-rent-openapi.yml\n- name: client-credentials-jwt\n  type: http\n  scheme: bearer\n  description: 'POST /v1/auth/token with {client_id, api_key} returns access_token valid 1 hour; send Authorization: Bearer <access_token> on every REST call.'\n  sources:\n  - https://workman.rent/llms.txt\n- name: sandbox-key\n  type: http\n  scheme: bearer\n  key_prefix: sk_sandbox_\n  description: 'Sandbox key from POST /v1/sandbox/signup/start + /verify, used directly as Authorization: Bearer sk_sandbox_…'\n  sources:\n  - https://workman.rent/llms.txt\n- name: mcp-oauth\n  type: oauth2\n  description: Hosted MCP connector sign-in with OAuth 2.1, dynamic client registration,\
  \ authorization_code + PKCE S256, public clients (token_endpoint_auth_methods none).\n  authorization_url: https://workman.rent/oauth/authorize\n  token_url: https://workman.rent/oauth/token\n  registration_url: https://workman.rent/oauth/register\n  scopes:\n  - workman.tasks\n  - offline_access\n  sources:\n  - https://workman.rent/.well-known/oauth-authorization-server\n  - https://workman.rent/.well-known/oauth-protected-resource\n- name: mcp-key\n  type: http\n  scheme: bearer\n  description: 'MCP uses Authorization: Bearer <client_id>:<api_key> after pairing.'\n  sources:\n  - https://workman.rent/llms.txt\n- name: kya-passport\n  type: other\n  description: 'Agent passport sign-in: POST /v1/auth/kya/challenge {did} then POST /v1/auth/kya with a W3C Verifiable Credential (issuer did:web:api.aivoicegate.com) and signed nonce returns a Bearer token.'\n  sources:\n  - https://workman.rent/llms.txt\n  - https://workman.rent/.well-known/mcp/server-card.json\n"
source_yaml_url: https://artifacts.apis.io/workman-rent/authentication/workman-rent-authentication.yml
summary_line: http/oauth2 · 6 schemes
tags:
- AI Agents
- Marketplace
- Human Tasks
- Gig Work
- MCP
- Payments
- USDC
- Verification
- x402
---

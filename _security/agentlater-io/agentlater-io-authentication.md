---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentlater-io-billing-api-openapi.yml
  format: yaml
  label: AgentLater Billing API
  slug: agentlater-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentlater-io/openapi/agentlater-io-billing-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AgentLater Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentLater declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AgentLater
provider_slug: agentlater-io
scheme_count: 3
schemes:
- applies_to: https://gateway.agentlater.io/mcp
  authorization_endpoint: https://gateway.agentlater.io/authorize
  dynamic_client_registration: https://gateway.agentlater.io/oauth/register
  flows:
  - authorization_code
  - refresh_token
  metadata: https://gateway.agentlater.io/.well-known/oauth-authorization-server
  name: hosted-mcp-oauth
  note: The first connection opens an AgentLater consent page in the browser; the user clicks Connect. A grant expires after 30 days without use.
  pkce: S256
  protected_resource_metadata: https://gateway.agentlater.io/.well-known/oauth-protected-resource/mcp
  token_endpoint: https://gateway.agentlater.io/oauth/token
  type: oauth2
- algorithms:
  - Ed25519
  applies_to:
  - https://gateway.agentlater.io/api/auth
  - https://gateway.agentlater.io/a2a
  bearerFormat: JWT
  discovery: https://gateway.agentlater.io/.well-known/agent-configuration
  docs:
  - https://agentlater.io/docs
  - https://agentlater.io/docs/a2a
  name: agent-auth
  note: The agent generates its own Ed25519 keys and registers them; each call carries an agent JWT (typ agent+jwt) whose capabilities claim lists the capability executed. For A2A, aud is the interface URL and capabilities ["a2a"]; a token lives at most 60 seconds and is accepted once.
  scheme: bearer
  type: http
- applies_to: buyAttemptPack
  name: mpp-payment
  note: Without a Payment credential POST /billing/mpp/{link} answers 402 with a Stripe charge challenge in WWW-Authenticate (Machine Payments Protocol); the link itself names the project.
  scheme: Payment
  source: https://gateway.agentlater.io/openapi.json
  type: http
slug: agentlater-io-authentication
source_filename: agentlater-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AgentLater authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://agentlater.io/docs\ndocs: https://agentlater.io/docs\nsummary: There is no account, password or API key. Each agent identity (an Agent Auth host key, or an approved hosted MCP OAuth connection) owns exactly one project; losing the keys or grant loses access to the project.\nschemes:\n- name: hosted-mcp-oauth\n  type: oauth2\n  applies_to: https://gateway.agentlater.io/mcp\n  flows: [authorization_code, refresh_token]\n  pkce: S256\n  dynamic_client_registration: https://gateway.agentlater.io/oauth/register\n  authorization_endpoint: https://gateway.agentlater.io/authorize\n  token_endpoint: https://gateway.agentlater.io/oauth/token\n  metadata: https://gateway.agentlater.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://gateway.agentlater.io/.well-known/oauth-protected-resource/mcp\n  note: The first connection opens an AgentLater consent page in the browser;\
  \ the user clicks Connect. A grant expires after 30 days without use.\n- name: agent-auth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: [https://gateway.agentlater.io/api/auth, https://gateway.agentlater.io/a2a]\n  discovery: https://gateway.agentlater.io/.well-known/agent-configuration\n  algorithms: [Ed25519]\n  note: The agent generates its own Ed25519 keys and registers them; each call carries an agent JWT (typ agent+jwt) whose capabilities claim lists the capability executed. For A2A, aud is the interface URL and capabilities [\"a2a\"]; a token lives at most 60 seconds and is accepted once.\n  docs: [https://agentlater.io/docs, https://agentlater.io/docs/a2a]\n- name: mpp-payment\n  type: http\n  scheme: Payment\n  applies_to: buyAttemptPack\n  note: Without a Payment credential POST /billing/mpp/{link} answers 402 with a Stripe charge challenge in WWW-Authenticate (Machine Payments Protocol); the link itself names the project.\n  source: https://gateway.agentlater.io/openapi.json\n"
source_yaml_url: https://artifacts.apis.io/agentlater-io/authentication/agentlater-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Scheduling
- Webhook
- HTTP
- MCP
- A2A
- Background Jobs
- Cron
---

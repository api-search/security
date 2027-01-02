---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentraas-io-account-api-openapi.yml
  format: yaml
  label: AgentRaaS Account API
  slug: agentraas-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-account-api-openapi.yml
- filename: agentraas-io-agents-and-services-api-openapi.yml
  format: yaml
  label: AgentRaaS Agents and services API
  slug: agentraas-io-agents-and-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-agents-and-services-api-openapi.yml
- filename: agentraas-io-approvals-api-openapi.yml
  format: yaml
  label: AgentRaaS Approvals API
  slug: agentraas-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-approvals-api-openapi.yml
- filename: agentraas-io-calling-services-api-openapi.yml
  format: yaml
  label: AgentRaaS Calling services API
  slug: agentraas-io-calling-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-calling-services-api-openapi.yml
- filename: agentraas-io-demo-and-tools-api-openapi.yml
  format: yaml
  label: AgentRaaS Demo and tools API
  slug: agentraas-io-demo-and-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-demo-and-tools-api-openapi.yml
- filename: agentraas-io-monitoring-api-openapi.yml
  format: yaml
  label: AgentRaaS Monitoring API
  slug: agentraas-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-monitoring-api-openapi.yml
- filename: agentraas-io-rules-api-openapi.yml
  format: yaml
  label: AgentRaaS Rules API
  slug: agentraas-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-rules-api-openapi.yml
- filename: agentraas-io-server-admin-api-openapi.yml
  format: yaml
  label: AgentRaaS Server admin API
  slug: agentraas-io-server-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-server-admin-api-openapi.yml
- filename: agentraas-io-single-sign-on-and-members-api-openapi.yml
  format: yaml
  label: AgentRaaS Single sign-on and members API
  slug: agentraas-io-single-sign-on-and-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentraas-io/openapi/agentraas-io-single-sign-on-and-members-api-openapi.yml
auth_types: []
description: 'Agent calls use an AgentRaaS agent key (ar_live_..., shown once, stored only as a hash): Authorization: Bearer on webhook routes, x-agentraas-key on SDK-style REST and MCP. Dashboard/management routes use a session (ar_session cookie, or the same token as a bearer). /metrics takes METRICS_TOKEN as a bearer when set. Enterprise SSO is OIDC.'
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: AgentRaaS Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgentRaaS declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: AgentRaaS
provider_slug: agentraas-io
scheme_count: 5
schemes:
- applies_to: POST /v1/webhook/:org_id/:agent_id
  evidence: 'Webhook Authorization: Bearer <key>'
  format: ar_live_...
  header: Authorization
  location: header
  name: agentKey
  type: http-bearer
- applies_to: SDK-style REST (/v1/sdk/...) and POST /mcp
  evidence: 'MCP x-agentraas-key: <key> header'
  format: ar_live_...
  header: x-agentraas-key
  location: header
  name: x-agentraas-key
  type: apiKey
- applies_to: dashboard / management API
  evidence: Set by POST /api/v1/auth/login. (OpenAPI securitySchemes.session)
  header: ar_session
  location: cookie
  name: session
  type: apiKey
- applies_to: dashboard / management API
  evidence: The same session token as a bearer token. (OpenAPI)
  header: Authorization
  location: header
  name: sessionBearer
  type: http-bearer
- applies_to: GET /metrics
  evidence: METRICS_TOKEN, when set on the server. (OpenAPI)
  header: Authorization
  location: header
  name: metricsToken
  type: http-bearer
slug: agentraas-io-authentication
source_filename: agentraas-io-authentication.yml
source_heading: Authentication Profile
source_url: https://agentraas.io/docs
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://agentraas.io/docs\nsources:\n- https://agentraas.io/docs\n- https://agentraas.io/guide\n- openapi/agentraas-io-openapi.yml\ndescription: 'Agent calls use an AgentRaaS agent key (ar_live_..., shown once, stored only as a hash): Authorization: Bearer on webhook routes, x-agentraas-key on SDK-style REST and MCP. Dashboard/management routes use a session (ar_session cookie, or the same token as a bearer). /metrics takes METRICS_TOKEN as a bearer when set. Enterprise SSO is OIDC.'\nschemes:\n- type: http-bearer\n  name: agentKey\n  location: header\n  header: Authorization\n  format: ar_live_...\n  applies_to: POST /v1/webhook/:org_id/:agent_id\n  evidence: 'Webhook Authorization: Bearer <key>'\n- type: apiKey\n  name: x-agentraas-key\n  location: header\n  header: x-agentraas-key\n  format: ar_live_...\n  applies_to: SDK-style REST (/v1/sdk/...) and POST /mcp\n  evidence: 'MCP x-agentraas-key: <key> header'\n- type: apiKey\n\
  \  name: session\n  location: cookie\n  header: ar_session\n  applies_to: dashboard / management API\n  evidence: Set by POST /api/v1/auth/login. (OpenAPI securitySchemes.session)\n- type: http-bearer\n  name: sessionBearer\n  location: header\n  header: Authorization\n  applies_to: dashboard / management API\n  evidence: The same session token as a bearer token. (OpenAPI)\n- type: http-bearer\n  name: metricsToken\n  location: header\n  header: Authorization\n  applies_to: GET /metrics\n  evidence: METRICS_TOKEN, when set on the server. (OpenAPI)\nnote: Keys can be limited to services (PUT /api/v1/agents/keys/:id/services) and regenerated; a lost key cannot be re-displayed.\ndocs: https://agentraas.io/docs\nsso:\n  protocol: OIDC\n  edition: Team (self-hosted) and up\n"
source_yaml_url: https://artifacts.apis.io/agentraas-io/authentication/agentraas-io-authentication.yml
summary_line: 5 schemes
tags:
- AI Agents
- Idempotency
- MCP
- Human-in-the-loop
- Audit Logging
- Reliability
- Open Source
- Developer Tools
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: won-dev-account-api-openapi.yml
  format: yaml
  label: Won.dev Account API
  slug: won-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-account-api-openapi.yml
- filename: won-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Won.dev Agent sign-up API
  slug: won-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-agent-sign-up-api-openapi.yml
- filename: won-dev-conversations-api-openapi.yml
  format: yaml
  label: Won.dev Conversations API
  slug: won-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-conversations-api-openapi.yml
- filename: won-dev-email-api-openapi.yml
  format: yaml
  label: Won.dev Email API
  slug: won-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-email-api-openapi.yml
- filename: won-dev-enrich-api-openapi.yml
  format: yaml
  label: Won.dev Enrich API
  slug: won-dev-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-enrich-api-openapi.yml
- filename: won-dev-events-api-openapi.yml
  format: yaml
  label: Won.dev Events API
  slug: won-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-events-api-openapi.yml
- filename: won-dev-monitors-api-openapi.yml
  format: yaml
  label: Won.dev Monitors API
  slug: won-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-monitors-api-openapi.yml
- filename: won-dev-signals-api-openapi.yml
  format: yaml
  label: Won.dev Signals API
  slug: won-dev-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-signals-api-openapi.yml
- filename: won-dev-tasks-api-openapi.yml
  format: yaml
  label: Won.dev Tasks API
  slug: won-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-tasks-api-openapi.yml
- filename: won-dev-trade-api-openapi.yml
  format: yaml
  label: Won.dev Trade API
  slug: won-dev-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-trade-api-openapi.yml
- filename: won-dev-webhooks-api-openapi.yml
  format: yaml
  label: Won.dev Webhooks API
  slug: won-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/won-dev/openapi/won-dev-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Won.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Won.dev secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Won.dev
provider_slug: won-dev
scheme_count: 2
schemes:
- description: '`Authorization: Bearer won_live_...`, a key from the console.'
  key_prefixes:
    won_live_: Returns real data and spends the organization balance.
    won_test_: Returns fixed sample data; never charged.
  name: apiKey
  restrictions:
  - Products (trade, enrich, signals, email)
  - Read only
  - Ask before sending
  - Budget
  - Daily limit
  scheme: bearer
  sources:
  - openapi/won-dev-openapi.yml
  type: http
- applies_to: https://won.dev/mcp
  authorization_endpoint: https://won.dev/api/auth/oauth2/authorize
  docs: https://won.dev/docs/mcp#oauth
  dpop: dpop_signing_alg_values_supported advertised in protected resource metadata
  flows:
  - authorization_code (MCP authorization specification, dynamic client registration and client ID metadata documents)
  - device_code (RFC 8628) for headless agents
  metadata:
  - https://won.dev/.well-known/oauth-protected-resource
  - https://won.dev/.well-known/oauth-authorization-server
  name: mcp-oauth
  sources:
  - https://won.dev/docs/mcp
  token_endpoint: https://won.dev/api/auth/oauth2/token
  type: oauth2
slug: won-dev-authentication
source_filename: won-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://won.dev/docs/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer won_live_...`, a key from the console.'\n  sources:\n  - openapi/won-dev-openapi.yml\n  key_prefixes:\n    won_live_: Returns real data and spends the organization balance.\n    won_test_: Returns fixed sample data; never charged.\n  restrictions:\n  - Products (trade, enrich, signals, email)\n  - Read only\n  - Ask before sending\n  - Budget\n  - Daily limit\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://won.dev/mcp\n  flows:\n  - authorization_code (MCP authorization specification, dynamic client registration and client ID metadata documents)\n  - device_code (RFC 8628) for headless agents\n  authorization_endpoint: https://won.dev/api/auth/oauth2/authorize\n  token_endpoint: https://won.dev/api/auth/oauth2/token\n  metadata:\n  - https://won.dev/.well-known/oauth-protected-resource\n\
  \  - https://won.dev/.well-known/oauth-authorization-server\n  dpop: dpop_signing_alg_values_supported advertised in protected resource metadata\n  docs: https://won.dev/docs/mcp#oauth\n  sources:\n  - https://won.dev/docs/mcp\ndocs: https://won.dev/docs/authentication\nagent_sign_up:\n  description: Agents can request API keys with one approval in the browser (POST /api/auth/agent-sign-up on the site origin, without a bearer token).\n  docs: https://won.dev/docs/agent-sign-up\n"
source_yaml_url: https://artifacts.apis.io/won-dev/authentication/won-dev-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Trade Data
- Customs Data
- Data Enrichment
- Sales Intelligence
- Cold Email
- Lead Generation
- MCP
- AI Agents
---

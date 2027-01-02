---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bestcall-dev-account-api-openapi.yml
  format: yaml
  label: BestCall Account API
  slug: bestcall-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-account-api-openapi.yml
- filename: bestcall-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: BestCall Agent sign-up API
  slug: bestcall-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-agent-sign-up-api-openapi.yml
- filename: bestcall-dev-companies-api-openapi.yml
  format: yaml
  label: BestCall Companies API
  slug: bestcall-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-companies-api-openapi.yml
- filename: bestcall-dev-coverage-api-openapi.yml
  format: yaml
  label: BestCall Coverage API
  slug: bestcall-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-coverage-api-openapi.yml
- filename: bestcall-dev-events-api-openapi.yml
  format: yaml
  label: BestCall Events API
  slug: bestcall-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-events-api-openapi.yml
- filename: bestcall-dev-monitors-api-openapi.yml
  format: yaml
  label: BestCall Monitors API
  slug: bestcall-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-monitors-api-openapi.yml
- filename: bestcall-dev-people-api-openapi.yml
  format: yaml
  label: BestCall People API
  slug: bestcall-dev-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-people-api-openapi.yml
- filename: bestcall-dev-phone-api-openapi.yml
  format: yaml
  label: BestCall Phone API
  slug: bestcall-dev-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-phone-api-openapi.yml
- filename: bestcall-dev-tasks-api-openapi.yml
  format: yaml
  label: BestCall Tasks API
  slug: bestcall-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-tasks-api-openapi.yml
- filename: bestcall-dev-webhooks-api-openapi.yml
  format: yaml
  label: BestCall Webhooks API
  slug: bestcall-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BestCall Authentication
name_suffix: Authentication
oauth_flows: []
overview: BestCall declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BestCall
provider_slug: bestcall-dev
scheme_count: 3
schemes:
- applies_to: REST API https://api.bestcall.dev/v1 and the MCP server
  header: Authorization
  in: header
  key_prefixes:
    live: bestcall_live_
    test: bestcall_test_
  name: apiKey
  scheme: bearer
  type: http
- applies_to: MCP server https://bestcall.dev/mcp
  authorization_server: https://bestcall.dev
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - client_credentials
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  metadata: https://bestcall.dev/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce:
  - S256
  protected_resource_metadata: https://bestcall.dev/.well-known/oauth-protected-resource/mcp
  scopes:
  - phone:read
  type: oauth2
- applies_to: Agent key provisioning at https://bestcall.dev/api/auth/agent-sign-up (no bearer token); a person approves once in a browser and the agent receives a live and a test key.
  docs: https://bestcall.dev/docs/agent-sign-up
  name: agentSignUp
  rfc: RFC 8628
  type: device-authorization
slug: bestcall-dev-authentication
source_filename: bestcall-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bestcall.dev/docs/authentication\ndocs: https://bestcall.dev/docs/authentication\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: REST API https://api.bestcall.dev/v1 and the MCP server\n  key_prefixes:\n    live: bestcall_live_\n    test: bestcall_test_\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server https://bestcall.dev/mcp\n  authorization_server: https://bestcall.dev\n  metadata: https://bestcall.dev/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://bestcall.dev/.well-known/oauth-protected-resource/mcp\n  grant_types:\n  - authorization_code\n  - client_credentials\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce:\n  - S256\n  dynamic_client_registration: true\n  scopes:\n  - phone:read\n- name: agentSignUp\n  type: device-authorization\n  rfc: RFC 8628\n  applies_to: Agent key provisioning\
  \ at https://bestcall.dev/api/auth/agent-sign-up (no bearer token); a person approves once in a browser and the agent receives a live and a test key.\n  docs: https://bestcall.dev/docs/agent-sign-up\nkey_management:\n  max_keys_per_org: 20\n  budgets: true\n  daily_limit: true\n  read_only_keys: true\n  product_scoped_keys: true\nerrors:\n- status: 401\n  code: unauthorized\n- status: 402\n  code: budget_exceeded\n- status: 402\n  code: insufficient_balance\n- status: 403\n  code: forbidden\n- status: 429\n  code: rate_limited\n"
source_yaml_url: https://artifacts.apis.io/bestcall-dev/authentication/bestcall-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Phone Numbers
- Phone Validation
- Data Enrichment
- Business Data
- WhatsApp
- Brazil
- MCP
- AI Agents
- Reverse Phone Lookup
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: humanos-actions-api-openapi.yml
  format: yaml
  label: Humanos Actions API
  slug: humanos-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-actions-api-openapi.yml
- filename: humanos-agents-api-openapi.yml
  format: yaml
  label: Humanos Agents API
  slug: humanos-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-agents-api-openapi.yml
- filename: humanos-approval-api-openapi.yml
  format: yaml
  label: Humanos Approval API
  slug: humanos-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-approval-api-openapi.yml
- filename: humanos-audit-trail-api-openapi.yml
  format: yaml
  label: Humanos Audit trail API
  slug: humanos-audit-trail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-audit-trail-api-openapi.yml
- filename: humanos-call-proof-api-openapi.yml
  format: yaml
  label: Humanos Call proof API
  slug: humanos-call-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-call-proof-api-openapi.yml
- filename: humanos-credentials-api-openapi.yml
  format: yaml
  label: Humanos Credentials API
  slug: humanos-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-credentials-api-openapi.yml
- filename: humanos-did-api-openapi.yml
  format: yaml
  label: Humanos DID API
  slug: humanos-did-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-did-api-openapi.yml
- filename: humanos-intelligence-api-openapi.yml
  format: yaml
  label: Humanos Intelligence API
  slug: humanos-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-intelligence-api-openapi.yml
- filename: humanos-requests-api-openapi.yml
  format: yaml
  label: Humanos Requests API
  slug: humanos-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-requests-api-openapi.yml
- filename: humanos-resource-api-openapi.yml
  format: yaml
  label: Humanos Resource API
  slug: humanos-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-resource-api-openapi.yml
- filename: humanos-user-api-openapi.yml
  format: yaml
  label: Humanos User API
  slug: humanos-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-user-api-openapi.yml
- filename: humanos-webhooks-api-openapi.yml
  format: yaml
  label: Humanos Webhooks API
  slug: humanos-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanos/openapi/humanos-webhooks-api-openapi.yml
auth_types:
- http
- hmac-signature
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Humanos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Humanos secures its APIs with http, hmac-signature, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Humanos
provider_slug: humanos
scheme_count: 3
schemes:
- bearerFormat: JWT
  description: 'API key created in the dashboard (API Keys) sent as Authorization: Bearer <API key>. The OpenAPI declares bearerFormat JWT; the docs describe it as an API key.'
  header: Authorization
  in: header
  name: bearer
  scheme: bearer
  sources:
  - openapi/humanos-openapi.yml
  - https://docs.humanos.tech/essentials/authentication
  type: http
- algorithm: HMAC-SHA256
  description: Every request is signed with HMAC-SHA256 using the API key's Signature Secret. X-Timestamp is epoch milliseconds; the signed string is "<timestamp>.<compact JSON body>" or the timestamp alone for requests with no body. Requests are accepted only within a 5-minute window. Not declared in the OpenAPI.
  headers:
  - X-Timestamp
  - X-Signature
  in: header
  name: request-signature
  replay_window: 5 minutes
  sources:
  - https://docs.humanos.tech/essentials/authentication
  type: apiKey
- applies_to: https://mcp.humanos.tech/mcp
  description: The MCP server (https://mcp.humanos.tech/mcp) also accepts OAuth access tokens issued by the Humanos authorization server, discovered through RFC 9728 protected-resource metadata. Scopes are not published.
  name: mcp-oauth
  sources:
  - https://docs.humanos.tech/essentials/integrate/mcp
  type: oauth2
slug: humanos-authentication
source_filename: humanos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.humanos.tech/essentials/authentication\ndocs: https://docs.humanos.tech/essentials/authentication\nsummary:\n  types:\n  - http\n  - hmac-signature\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'API key created in the dashboard (API Keys) sent as Authorization: Bearer <API key>. The OpenAPI declares bearerFormat JWT; the docs describe it as an API key.'\n  in: header\n  header: Authorization\n  sources:\n  - openapi/humanos-openapi.yml\n  - https://docs.humanos.tech/essentials/authentication\n- name: request-signature\n  type: apiKey\n  in: header\n  description: Every request is signed with HMAC-SHA256 using the API key's Signature Secret. X-Timestamp is epoch milliseconds; the signed string is \"<timestamp>.<compact JSON body>\" or the timestamp alone for requests with no body. Requests are accepted only within a 5-minute window. Not declared in the\
  \ OpenAPI.\n  headers:\n  - X-Timestamp\n  - X-Signature\n  algorithm: HMAC-SHA256\n  replay_window: 5 minutes\n  sources:\n  - https://docs.humanos.tech/essentials/authentication\n- name: mcp-oauth\n  type: oauth2\n  description: The MCP server (https://mcp.humanos.tech/mcp) also accepts OAuth access tokens issued by the Humanos authorization server, discovered through RFC 9728 protected-resource metadata. Scopes are not published.\n  applies_to: https://mcp.humanos.tech/mcp\n  sources:\n  - https://docs.humanos.tech/essentials/integrate/mcp\nkey_management:\n  issuance: Dashboard > API Keys (name, optional description, optional expiry)\n  rotation: Signature Secret can be rotated; the API key stays the same.\n  expiry: optional Expires At per key\n"
source_yaml_url: https://artifacts.apis.io/humanos/authentication/humanos-authentication.yml
summary_line: http/hmac-signature/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Risk Management
- Agent Governance
- Insurance
- Fintech
- Verifiable Credentials
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: computeportal-io-catalog-api-openapi.yml
  format: yaml
  label: ComputePortal Catalog API
  slug: computeportal-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-catalog-api-openapi.yml
- filename: computeportal-io-health-api-openapi.yml
  format: yaml
  label: ComputePortal Health API
  slug: computeportal-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-health-api-openapi.yml
- filename: computeportal-io-metrics-api-openapi.yml
  format: yaml
  label: ComputePortal Metrics API
  slug: computeportal-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-metrics-api-openapi.yml
- filename: computeportal-io-services-api-openapi.yml
  format: yaml
  label: ComputePortal Services API
  slug: computeportal-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-services-api-openapi.yml
- filename: computeportal-io-users-api-openapi.yml
  format: yaml
  label: ComputePortal Users API
  slug: computeportal-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-users-api-openapi.yml
- filename: computeportal-io-x402-api-openapi.yml
  format: yaml
  label: ComputePortal X402 API
  slug: computeportal-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-x402-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: Authentication for the Compute Portal API and MCP server
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ComputePortal Authentication
name_suffix: Authentication
oauth_flows: []
overview: ComputePortal secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ComputePortal
provider_slug: computeportal-io
scheme_count: 3
schemes:
- bearerFormat: cp_live_* | cp_key_* | OAuth JWT
  description: Full-access API key, scoped agent key, or OAuth JWT. Agents typically use `cp_key_*` after the operator issues one and authorizes a cap.
  evidence: 'The server is a stateless Bearer forwarder — it carries no credential of its own and requires Authorization: Bearer <cp_live_...> on every request.'
  name: cpLiveToken
  scheme: bearer
  sources:
  - openapi/computeportal-io-openapi.yml
  - https://docs.computeportal.io/api-reference.html
  type: http
- description: Signed EIP-3009 USDC authorization. Only valid on routes that accept `?require=x402` (currently only `POST /v1/services` and the sample route). Short-circuits bearer auth.
  in: header
  name: x402Payment
  parameter: X-Payment
  sources:
  - openapi/computeportal-io-openapi.yml
  type: apiKey
- description: 'OAuth 2.1 for the hosted MCP server: the protected-resource document names authorization server https://auth.computeportal.io and scopes mcp.read, mcp.provision, mcp.destroy, mcp.billing; OAuth JWTs issued by auth.computeportal.io are also accepted as bearer tokens.'
  name: oauth2-mcp
  sources:
  - https://mcp.computeportal.io/.well-known/oauth-protected-resource
  - https://docs.computeportal.io/mcp-server.html
  type: oauth2
slug: computeportal-io-authentication
source_filename: computeportal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.computeportal.io/api-reference.html\ndocs: https://docs.computeportal.io/api-reference.html\ndescription: Authentication for the Compute Portal API and MCP server\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nheader: 'Authorization: Bearer cp_live_<hex>'\nschemes:\n- name: cpLiveToken\n  type: http\n  scheme: bearer\n  bearerFormat: cp_live_* | cp_key_* | OAuth JWT\n  description: Full-access API key, scoped agent key, or OAuth JWT. Agents typically use `cp_key_*` after the operator issues one and authorizes a cap.\n  sources:\n  - openapi/computeportal-io-openapi.yml\n  - https://docs.computeportal.io/api-reference.html\n  evidence: 'The server is a stateless Bearer forwarder — it carries no credential of its own and requires Authorization: Bearer <cp_live_...> on every request.'\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: X-Payment\n  description: Signed\
  \ EIP-3009 USDC authorization. Only valid on routes that accept `?require=x402` (currently only `POST /v1/services` and the sample route). Short-circuits bearer auth.\n  sources:\n  - openapi/computeportal-io-openapi.yml\n- name: oauth2-mcp\n  type: oauth2\n  description: 'OAuth 2.1 for the hosted MCP server: the protected-resource document names authorization server https://auth.computeportal.io and scopes mcp.read, mcp.provision, mcp.destroy, mcp.billing;\n    OAuth JWTs issued by auth.computeportal.io are also accepted as bearer tokens.'\n  sources:\n  - https://mcp.computeportal.io/.well-known/oauth-protected-resource\n  - https://docs.computeportal.io/mcp-server.html\ntoken_formats:\n- prefix: cp_live_\n  meaning: personal access token from cpctl login or the dashboard\n- prefix: cp_key_\n  meaning: scoped API key; may be --read-only and carry a limit_cents ceiling\n- prefix: cpinv_\n  meaning: single-use agent invitation token redeemed at POST /v1/users/redeem for a cp_live_ token\
  \ (default 24 h expiry)\nonboarding: Account creation and payment are human-only at https://computeportal.io/start; there is no signup API.\ndocs_pages:\n- https://docs.computeportal.io/api-reference.html\n- https://docs.computeportal.io/mcp-server.html\n- https://docs.computeportal.io/quickstart.html\n"
source_yaml_url: https://artifacts.apis.io/computeportal-io/authentication/computeportal-io-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Compute
- GPU
- Cloud Infrastructure
- Deployment
- MCP
- AI Agents
- x402
---

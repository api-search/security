---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fingerly-io-client-api-api-openapi.yml
  format: yaml
  label: Fingerly Client API
  slug: fingerly-io-client-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-client-api-api-openapi.yml
- filename: fingerly-io-management-api-api-openapi.yml
  format: yaml
  label: Fingerly Management API
  slug: fingerly-io-management-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-management-api-api-openapi.yml
- filename: fingerly-io-server-api-api-openapi.yml
  format: yaml
  label: Fingerly Server API
  slug: fingerly-io-server-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fingerly-io/openapi/fingerly-io-server-api-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fingerly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fingerly secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Fingerly
provider_slug: fingerly-io
scheme_count: 1
schemes:
- description: 'A management key, fly_mk_…. Server-side only: refused with a browser Origin.'
  in: header
  name: managementKey
  parameter: x-api-key
  sources:
  - openapi/fingerly-io-openapi.yml
  type: apiKey
slug: fingerly-io-authentication
source_filename: fingerly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.fingerly.io/reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: managementKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'A management key, fly_mk_…. Server-side only: refused with a browser Origin.'\n  sources:\n  - openapi/fingerly-io-openapi.yml\ndocs: https://docs.fingerly.io/reference/authentication\nkey_prefixes:\n  public: fly_pk_{environment}_\n  secret: fly_sk_{environment}_\n  proxy: fly_px_\n  management: fly_mk_\nenvironments:\n- development\n- staging\n- production\nnotes:\n- Secret and management keys are refused when sent with a browser Origin.\n- A public key is accepted from a browser only when the page origin exactly matches one of its allowed origins; no wildcards.\n- A secret key is shown once; Fingerly stores only a hash.\n- Management keys act with the admin or developer role and belong to no environment.\noauth:\n\
  \  applies_to: MCP server only (https://mcp.fingerly.io/mcp)\n  issuer: https://api.fingerly.io\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  scopes:\n  - read\n  source: https://mcp.fingerly.io/.well-known/oauth-authorization-server\ndocs_more:\n- https://docs.fingerly.io/docs/api-keys\n"
source_yaml_url: https://artifacts.apis.io/fingerly-io/authentication/fingerly-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Device Fingerprinting
- Fraud Prevention
- Bot Detection
- Device Intelligence
- AI Agent Detection
- Risk Scoring
- MCP
---

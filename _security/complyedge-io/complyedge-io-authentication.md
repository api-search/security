---
anonymous_access: false
api_key_in: []
api_specs:
- filename: complyedge-io-openapi-generated.yml
  format: yaml
  label: ComplyEdge API
  slug: complyedge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/complyedge-io/openapi/_ae-authored/complyedge-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ComplyEdge Authentication
name_suffix: Authentication
oauth_flows: []
overview: ComplyEdge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ComplyEdge
provider_slug: complyedge-io
scheme_count: 2
schemes:
- description: Authenticated endpoints expect a Bearer token in the Authorization header (API key or, where noted, a dashboard JWT session)
  format: 'Authorization: Bearer ce_your_api_key'
  header: Authorization
  in: header
  key_prefixes:
    EU: ce_eu_
    US: ce_
  name: bearerApiKey
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: Dashboard JWT session, accepted where the reference notes it (API key management).
  name: dashboardSession
  scheme: bearer
  type: http
slug: complyedge-io-authentication
source_filename: complyedge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ComplyEdge authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://complyedge.io/docs/api-reference.html\ndocs: https://complyedge.io/docs/api-reference.html\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer ce_your_api_key'\n  key_prefixes:\n    US: ce_\n    EU: ce_eu_\n  description: Authenticated endpoints expect a Bearer token in the Authorization header (API key or, where noted, a dashboard JWT session)\n- name: dashboardSession\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Dashboard JWT session, accepted where the reference notes it (API key management).\nunauthenticated:\n- GET /health\n- GET /v1/public/trust/{slug}\n- GET /v1/public/badge/{slug}.svg\nonboarding: Don't have a key yet? Sign in to the dashboard (free, email OTP).\nkey_rotation: Create a new key, switch the integration, then revoke the old one (DELETE /v1/account/api-keys/{key_id});\
  \ the dashboard Rotate key runs that sequence.\nmcp: 'The hosted TrustLint MCP needs no key; its sandbox_check tool needs the API key as Authorization: Bearer.'\n"
source_yaml_url: https://artifacts.apis.io/complyedge-io/authentication/complyedge-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Compliance
- EU AI Act
- AI Governance
- Audit Logging
- Prompt Injection
- Guardrails
- MCP
- RegTech
---

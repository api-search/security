---
anonymous_access: false
api_key_in: []
api_specs:
- filename: truemetrics-openapi-generated.yml
  format: yaml
  label: truemetrics Test Result API
  slug: testresult-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemetrics/openapi/_ae-authored/truemetrics-openapi-generated.yml
auth_types: []
description: Authentication methods as documented for truemetrics
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: truemetrics Authentication
name_suffix: Authentication
oauth_flows: []
overview: truemetrics declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: truemetrics
provider_slug: truemetrics
scheme_count: 3
schemes:
- applies_to:
  - TruemetricsSdk.init
  - GET https://geodata.truemetrics.cloud/V1/testresult
  evidence: A `403` from any endpoint means the key is missing, wrong, or not enabled for that endpoint.
  header: x-api-key
  how_to_obtain: Request keys, or another service on an existing key, at info@truemetrics.io.
  location: header
  name: SDK API key
  type: apiKey
- applies_to:
  - https://mcp.truemetrics.cloud/mcp
  authorization_url: https://mcp.truemetrics.cloud/authorize
  evidence: Your AI tool then opens the truemetrics sign-in page. Sign in with your dashboard account (password or Google, as on the dashboard).
  flows:
  - authorization_code
  name: MCP connector sign-in
  pkce: S256
  registration: dynamic (RFC 7591)
  scopes:
  - dashboard.read
  token_url: https://mcp.truemetrics.cloud/token
  type: oauth2
- algorithm: ES256
  docs: https://docu.truemetrics.cloud/navigation_authentication
  evidence: 'Only `ES256` is accepted: not `HS256` (a shared secret), not `RS256` (RSA).'
  location: request body (NavigationRequest token / navigation app handover)
  name: Driver token
  note: Issued by the customer backend, signed with a P-256 private key whose public half is registered at truemetrics; claims sub (driver), iss (SDK key ID), aud truemetrics, exp.
  type: jwt
slug: truemetrics-authentication
source_filename: truemetrics-authentication.yml
source_heading: Authentication Profile
source_url: https://docu.truemetrics.cloud/api_keys.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local) + manual docs read\nsource: https://docu.truemetrics.cloud/api_keys.md\nsources:\n- https://docu.truemetrics.cloud/api_keys.md\n- https://docu.truemetrics.cloud/navigation_authentication.md\n- https://docu.truemetrics.cloud/mcp_connector.md\n- https://mcp.truemetrics.cloud/.well-known/oauth-authorization-server\ndescription: Authentication methods as documented for truemetrics\nschemes:\n- type: apiKey\n  name: SDK API key\n  evidence: A `403` from any endpoint means the key is missing, wrong, or not enabled for that endpoint.\n  location: header\n  header: x-api-key\n  how_to_obtain: Request keys, or another service on an existing key, at info@truemetrics.io.\n  applies_to:\n  - TruemetricsSdk.init\n  - GET https://geodata.truemetrics.cloud/V1/testresult\n- type: oauth2\n  name: MCP connector sign-in\n  flows:\n  - authorization_code\n  pkce: S256\n  scopes:\n  - dashboard.read\n  authorization_url:\
  \ https://mcp.truemetrics.cloud/authorize\n  token_url: https://mcp.truemetrics.cloud/token\n  registration: dynamic (RFC 7591)\n  evidence: Your AI tool then opens the truemetrics sign-in page. Sign in with your dashboard account (password or Google,\n    as on the dashboard).\n  applies_to:\n  - https://mcp.truemetrics.cloud/mcp\n- type: jwt\n  name: Driver token\n  algorithm: ES256\n  location: request body (NavigationRequest token / navigation app handover)\n  evidence: 'Only `ES256` is accepted: not `HS256` (a shared secret), not `RS256` (RSA).'\n  note: Issued by the customer backend, signed with a P-256 private key whose public half is registered at truemetrics; claims\n    sub (driver), iss (SDK key ID), aud truemetrics, exp.\n  docs: https://docu.truemetrics.cloud/navigation_authentication\ndocs: https://docu.truemetrics.cloud/api_keys\n"
source_yaml_url: https://artifacts.apis.io/truemetrics/authentication/truemetrics-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Logistics
- Last Mile Delivery
- Geolocation
- Mobile SDK
- Sensor Data
- Navigation
- MCP
---

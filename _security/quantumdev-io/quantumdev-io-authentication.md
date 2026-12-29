---
anonymous_access: true
api_key_in: []
api_specs:
- filename: quantumdev-io-events-api-openapi.yml
  format: yaml
  label: QDEV Events API
  slug: quantumdev-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-events-api-openapi.yml
- filename: quantumdev-io-members-api-openapi.yml
  format: yaml
  label: QDEV Members API
  slug: quantumdev-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-members-api-openapi.yml
- filename: quantumdev-io-quantum-computers-api-openapi.yml
  format: yaml
  label: QDEV Quantum computers API
  slug: quantumdev-io-quantum-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-quantum-computers-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QDEV Authentication
name_suffix: Authentication
oauth_flows: []
overview: QDEV declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QDEV
provider_slug: quantumdev-io
scheme_count: 2
schemes:
- applies_to: QDEV Public Data API (https://quantumdev.io, every GET address in /openapi.json)
  description: 'Each answers a `GET` request, with no account, no key and no cookie. There is no other API to sign up for: these addresses are the API.'
  name: none (public data API)
  source: https://quantumdev.io/docs/agents/http-api/index.md
  type: none
- applies_to: QDEV Connector MCP member tools (https://quantumdev.io/mcp); public tools need no sign-in
  audience: https://quantumdev.io/mcp
  bearer_format: 'Authorization: Bearer <token>'
  description: 'The connector follows the MCP authorization specification: OAuth 2.1 with PKCE, discovery through a protected resource document, and dynamic client registration.'
  dynamic_client_registration: true
  errors:
    insufficient_scope: HTTP 403 with error="insufficient_scope" and the scope to ask for
    unauthenticated: 'HTTP 401 with a WWW-Authenticate: Bearer header carrying resource_metadata and scope'
  flows:
  - authorizationCode
  name: QDEV connector member tools (OAuth 2.1)
  pkce: required
  protected_resource_metadata: https://quantumdev.io/.well-known/oauth-protected-resource/mcp
  session_lifetime:
  - app_kind: Claude, added from Claude's connector directory
    lasts: It stays signed in until you remove it.
  - app_kind: An app that registers itself with QDEV
    approval: You approve it once under Connected apps in your account settings.
    lasts: 30 days, then it asks you to sign in again.
  type: oauth2
slug: quantumdev-io-authentication
source_filename: quantumdev-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://quantumdev.io/docs/connector/sign-in/index.md\ndocs: https://quantumdev.io/docs/connector/sign-in/\nname: QDEV authentication\nschemes:\n- name: none (public data API)\n  type: none\n  applies_to: QDEV Public Data API (https://quantumdev.io, every GET address in /openapi.json)\n  description: \"Each answers a `GET` request, with no account, no key and no cookie. There is no other API to sign up for: these addresses are the API.\"\n  source: https://quantumdev.io/docs/agents/http-api/index.md\n- name: QDEV connector member tools (OAuth 2.1)\n  type: oauth2\n  applies_to: QDEV Connector MCP member tools (https://quantumdev.io/mcp); public tools need no sign-in\n  flows: [authorizationCode]\n  pkce: required\n  dynamic_client_registration: true\n  bearer_format: \"Authorization: Bearer <token>\"\n  audience: https://quantumdev.io/mcp\n  protected_resource_metadata: https://quantumdev.io/.well-known/oauth-protected-resource/mcp\n\
  \  description: \"The connector follows the MCP authorization specification: OAuth 2.1 with PKCE, discovery through a protected resource document, and dynamic client registration.\"\n  errors:\n    unauthenticated: \"HTTP 401 with a WWW-Authenticate: Bearer header carrying resource_metadata and scope\"\n    insufficient_scope: \"HTTP 403 with error=\\\"insufficient_scope\\\" and the scope to ask for\"\n  session_lifetime:\n  - app_kind: Claude, added from Claude's connector directory\n    lasts: It stays signed in until you remove it.\n  - app_kind: An app that registers itself with QDEV\n    lasts: 30 days, then it asks you to sign in again.\n    approval: You approve it once under Connected apps in your account settings.\n"
source_yaml_url: https://artifacts.apis.io/quantumdev-io/authentication/quantumdev-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Quantum Computing
- Developer Education
- Events
- MCP
- Model Context Protocol
- QPU Directory
---

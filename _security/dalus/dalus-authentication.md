---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Dalus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dalus declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dalus
provider_slug: dalus
scheme_count: 1
schemes:
- authorization_servers:
  - https://app.dalus.io
  bearer_methods_supported:
  - header
  description: The MCP endpoint answers 401 unauthenticated (pre-flight probe, 2026-12-15) and publishes RFC 9728 protected-resource metadata naming app.dalus.io as its own authorization server. The docs say to add https://app.dalus.io/api/mcp as a custom connector and "sign in with your Dalus account"; each sign-in goes through a consent screen, and connected applications can be revoked from the Account page.
  evidence:
  - status: 200
    url: https://app.dalus.io/.well-known/oauth-protected-resource
  - note: recorded by the pre-flight contract-discovery probe, not re-called
    status: 401
    url: https://app.dalus.io/api/mcp
  jwks_uri: https://app.dalus.io/api/auth/mcp/jwks
  name: oauth2
  resource_signing_alg_values_supported:
  - RS256
  scopes_ref: scopes/dalus-scopes.yml
  type: oauth2
slug: dalus-authentication
source_filename: dalus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://app.dalus.io/.well-known/oauth-protected-resource\ndocs: https://dalus.io/changelog/2026-08-15\nsurface: Dalus MCP Connector (https://app.dalus.io/api/mcp)\nschemes:\n- name: oauth2\n  type: oauth2\n  description: The MCP endpoint answers 401 unauthenticated (pre-flight probe, 2026-12-15) and publishes\n    RFC 9728 protected-resource metadata naming app.dalus.io as its own authorization server.\n    The docs say to add https://app.dalus.io/api/mcp as a custom connector and \"sign in with your Dalus\n    account\"; each sign-in goes through a consent screen, and connected applications can be revoked\n    from the Account page.\n  authorization_servers:\n  - https://app.dalus.io\n  jwks_uri: https://app.dalus.io/api/auth/mcp/jwks\n  bearer_methods_supported:\n  - header\n  resource_signing_alg_values_supported:\n  - RS256\n  scopes_ref: scopes/dalus-scopes.yml\n  evidence:\n  - url: https://app.dalus.io/.well-known/oauth-protected-resource\n\
  \    status: 200\n  - url: https://app.dalus.io/api/mcp\n    status: 401\n    note: recorded by the pre-flight contract-discovery probe, not re-called\nnon_interactive: false\nnote: No REST API, API keys or service accounts are documented; product docs are behind an early-access\n  code. Interactive user sign-in is the only documented auth path. The authorization-server metadata\n  and token endpoints were deliberately not called.\n"
source_yaml_url: https://artifacts.apis.io/dalus/authentication/dalus-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Model-Based Systems Engineering
- MBSE
- Systems Engineering
- Requirements Management
- Aerospace
- Defense
- Artificial Intelligence
---

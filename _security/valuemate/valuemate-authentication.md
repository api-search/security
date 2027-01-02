---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: ValueMate Authentication
name_suffix: Authentication
oauth_flows: []
overview: ValueMate declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ValueMate
provider_slug: valuemate
scheme_count: 1
schemes:
- applies_to: https://app.valuemate.ai/api/mcp
  authorization_servers:
  - https://vggyczxdgysuknittyqj.supabase.co/auth/v1
  evidence:
  - status: 200
    url: https://app.valuemate.ai/.well-known/oauth-protected-resource
  - status: 401
    url: https://app.valuemate.ai/api/mcp
  in: header
  name: oauth2-bearer
  resource_metadata: https://app.valuemate.ai/.well-known/oauth-protected-resource/api/mcp
  scheme: bearer
  type: oauth2
slug: valuemate-authentication
source_filename: valuemate-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ValueMate authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://app.valuemate.ai/.well-known/oauth-protected-resource\nsummary: >-\n  The only machine surface observed, the MCP endpoint at https://app.valuemate.ai/api/mcp, is an OAuth 2.0\n  protected resource (RFC 9728) that accepts a bearer token in the Authorization header; the advertised\n  authorization server is a Supabase Auth instance. Anonymous calls return 401 with a WWW-Authenticate\n  challenge carrying resource_metadata. No API key scheme or developer credential flow is documented.\nschemes:\n- name: oauth2-bearer\n  type: oauth2\n  scheme: bearer\n  in: header\n  applies_to: https://app.valuemate.ai/api/mcp\n  authorization_servers:\n  - https://vggyczxdgysuknittyqj.supabase.co/auth/v1\n  resource_metadata: https://app.valuemate.ai/.well-known/oauth-protected-resource/api/mcp\n  evidence:\n  - url: https://app.valuemate.ai/.well-known/oauth-protected-resource\n    status: 200\n  - url:\
  \ https://app.valuemate.ai/api/mcp\n    status: 401\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/valuemate/authentication/valuemate-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Real Estate
- Appraisal
- Mortgage
- Artificial Intelligence
- Property Valuation
- MCP
---

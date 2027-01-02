---
anonymous_access: false
api_key_in: []
api_specs:
- filename: antaeus-io-decisions-api-openapi.yml
  format: yaml
  label: Antaeus Decisions API
  slug: antaeus-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antaeus-io/openapi/antaeus-io-decisions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Antaeus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Antaeus secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Antaeus
provider_slug: antaeus-io
scheme_count: 1
schemes:
- description: 'Use HTTPS and Authorization: Bearer <API key> on every API request. Call from your backend; browser CORS access is not provided. Clerk session cookies and JWTs are console credentials, not hosted API keys.'
  format: 'Authorization: Bearer <API key>'
  header: Authorization
  in: header
  key_management: Keys belong to workspace service accounts; only the owner creates keys. New and rotated keys have no expiry by default. Rotation creates a replacement; revoke the old key after verifying.
  name: bearerAuth
  scheme: bearer
  scopes:
  - description: Evaluate inline or published policies
    name: decisions:create
  - description: Validate, list, and read managed policies and versions
    name: policies:read
  - description: Create, edit, publish, archive, and restore policies
    name: policies:write
  sources:
  - openapi/antaeus-io-openapi.yml
  - https://antaeus.io/hosted-api.md
  type: http
slug: antaeus-io-authentication
source_filename: antaeus-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://antaeus.io/hosted-api.md\ndocs: https://antaeus.io/docs\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <API key>'\n  description: 'Use HTTPS and Authorization: Bearer <API key> on every API request. Call from your backend; browser CORS access is not provided. Clerk session cookies and JWTs are console credentials, not hosted API keys.'\n  key_management: Keys belong to workspace service accounts; only the owner creates keys. New and rotated keys have no expiry by default. Rotation creates a replacement; revoke the old key after verifying.\n  scopes:\n  - name: decisions:create\n    description: Evaluate inline or published policies\n  - name: policies:read\n    description: Validate, list, and read managed policies and versions\n  - name: policies:write\n    description: Create, edit, publish, archive,\
  \ and restore policies\n  sources:\n  - openapi/antaeus-io-openapi.yml\n  - https://antaeus.io/hosted-api.md\nmcp:\n  endpoint: https://api.antaeus.io/mcp\n  auth: 'Authorization: Bearer <API key> custom header; OAuth sign-in is not provided'\n  source: https://antaeus.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/antaeus-io/authentication/antaeus-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Policy Enforcement
- Content Moderation
- Open Source
- AI Agents
- MCP
- Trust and Safety
- Governance
---

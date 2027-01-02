---
anonymous_access: true
api_key_in: []
api_specs:
- filename: clavem-io-openapi-generated.yml
  format: yaml
  label: Clavem API
  slug: clavem-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clavem-io/openapi/_ae-authored/clavem-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clavem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clavem declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Clavem
provider_slug: clavem-io
scheme_count: 3
schemes:
- description: 'The License API (/v1/licenses/*, /v1/trials/start) needs no authentication: the license key in the request body is the credential.'
  name: License key (License API)
  type: none
- applies_to: /v1/admin/*
  header: 'Authorization: Bearer sk_clavem_...'
  introspection: GET /v1/admin/access
  key_prefixes:
    live: sk_clavem_
    sandbox: sk_clavem_test_
  name: Management API key
  options:
  - Full access or Read only
  - All products or Only some products
  - Expiry of 7, 30 or 90 days, a date, or none
  scheme: bearer
  type: http
- applies_to: https://clavem.io/mcp only
  authorization_server: https://clavem.io
  flows:
  - authorization_code (PKCE required)
  - refresh_token
  metadata: https://clavem.io/.well-known/oauth-authorization-server
  name: MCP OAuth
  protected_resource_metadata: https://clavem.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: clavem-io-authentication
source_filename: clavem-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Clavem authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://clavem.io/docs/api#management-auth\ndocs: https://clavem.io/docs/api\nschemes:\n- name: License key (License API)\n  type: none\n  description: 'The License API (/v1/licenses/*, /v1/trials/start) needs no authentication: the license key in the request body is the credential.'\n- name: Management API key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer sk_clavem_...'\n  key_prefixes:\n    live: sk_clavem_\n    sandbox: sk_clavem_test_\n  options:\n  - Full access or Read only\n  - All products or Only some products\n  - Expiry of 7, 30 or 90 days, a date, or none\n  introspection: GET /v1/admin/access\n  applies_to: /v1/admin/*\n- name: MCP OAuth\n  type: oauth2\n  flows:\n  - authorization_code (PKCE required)\n  - refresh_token\n  authorization_server: https://clavem.io\n  metadata: https://clavem.io/.well-known/oauth-authorization-server\n  protected_resource_metadata:\
  \ https://clavem.io/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - mcp:read\n  - mcp:write\n  applies_to: https://clavem.io/mcp only\n"
source_yaml_url: https://artifacts.apis.io/clavem-io/authentication/clavem-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Software Licensing
- License Keys
- Payments
- Developer Tools
- MCP
- Software-as-a-Service
---

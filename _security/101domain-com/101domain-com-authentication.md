---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 101domain-com-openapi-generated.yml
  format: yaml
  label: 101domain API
  slug: 101domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/101domain-com/openapi/_ae-authored/101domain-com-openapi-generated.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 101domain Authentication
name_suffix: Authentication
oauth_flows: []
overview: 101domain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 101domain
provider_slug: 101domain-com
scheme_count: 1
schemes:
- applies_to:
  - 101domain API
  - 101domain MCP Server
  description: Every request is authenticated with an API key sent as a Bearer token. Keys are generated in the account Developer Tools, carry scopes fixed at creation, and the same key works for the REST API and the MCP server.
  format: 'Authorization: Bearer [Your_API_Key]'
  header: Authorization
  in: header
  name: bearerApiKey
  scheme: bearer
  type: http
slug: 101domain-com-authentication
source_filename: 101domain-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 101domain authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://help.101domain.com/kb/getting-started-api-keys-and-authentication\ndocs: https://help.101domain.com/kb/getting-started-api-keys-and-authentication\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer [Your_API_Key]'\n  description: Every request is authenticated with an API key sent as a Bearer token. Keys are generated in the account Developer Tools, carry scopes fixed at creation, and the same key works for the REST API and the MCP server.\n  applies_to:\n  - 101domain API\n  - 101domain MCP Server\noauth:\n  supported: false\n  evidence: https://help.101domain.com/kb/connecting-to-the-101domain-mcp-server\n  note: Our MCP Server does not support OAuth 2.0 connections\nkey_management:\n  max_active_keys: 10\n  revoke_docs: https://help.101domain.com/kb/how-to-revoke-an-api-key\n  create_docs: https://help.101domain.com/kb/how-to-get-api-keys\n\
  scopes: scopes/101domain-com-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/101domain-com/authentication/101domain-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Domains
- Domain Registrar
- DNS
- Brand Protection
- MCP
- Registrar
---

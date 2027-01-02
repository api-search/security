---
anonymous_access: true
api_key_in: []
api_specs:
- filename: lumitra-io-openapi-generated.yml
  format: yaml
  label: Lumitra Public Intelligence API
  slug: public-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumitra-io/openapi/_ae-authored/lumitra-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Lumitra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lumitra declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Lumitra
provider_slug: lumitra-io
scheme_count: 2
schemes:
- applies_to: https://api.lumitra.io/mcp
  authorization_endpoint: https://auth.lumitra.io/authorize
  authorization_server: https://auth.lumitra.io/
  bearer_methods:
  - header
  device_authorization_endpoint: https://auth.lumitra.io/oauth/device/code
  dynamic_client_metadata: 'client_id_metadata_document_supported: true'
  evidence: https://api.lumitra.io/.well-known/oauth-protected-resource/mcp
  name: Lumitra OAuth (MCP)
  pkce:
  - S256
  - plain
  token_endpoint: https://auth.lumitra.io/oauth/token
  type: oauth2
- applies_to: https://api.lumitra.io/v1/public/*
  evidence: https://api.lumitra.io/v1/public/intelligence/schema
  name: Public (anonymous)
  note: GET /v1/public/intelligence/schema and public restaurant-location records answered 200 with no credentials; the schema notes a signed-in workspace gets larger statement budgets.
  type: none
slug: lumitra-io-authentication
source_filename: lumitra-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.lumitra.io/.well-known/oauth-protected-resource/mcp\n- https://auth.lumitra.io/.well-known/oauth-authorization-server\n- https://lumitra.io/restaurant-intelligence/connect\n- https://api.lumitra.io/v1/public/intelligence/schema\nschemes:\n- name: Lumitra OAuth (MCP)\n  type: oauth2\n  applies_to: https://api.lumitra.io/mcp\n  authorization_server: https://auth.lumitra.io/\n  authorization_endpoint: https://auth.lumitra.io/authorize\n  token_endpoint: https://auth.lumitra.io/oauth/token\n  device_authorization_endpoint: https://auth.lumitra.io/oauth/device/code\n  pkce:\n  - S256\n  - plain\n  bearer_methods:\n  - header\n  dynamic_client_metadata: 'client_id_metadata_document_supported: true'\n  evidence: https://api.lumitra.io/.well-known/oauth-protected-resource/mcp\n- name: Public (anonymous)\n  type: none\n  applies_to: https://api.lumitra.io/v1/public/*\n  note: GET /v1/public/intelligence/schema and public\
  \ restaurant-location records answered 200 with no credentials; the schema notes a signed-in workspace gets larger statement budgets.\n  evidence: https://api.lumitra.io/v1/public/intelligence/schema\nsummary: Remote MCP uses OAuth 2.0 bearer tokens issued by auth.lumitra.io (RFC 9728 protected-resource metadata advertised in WWW-Authenticate); the /v1/public query API is readable anonymously.\ndocs: https://lumitra.io/restaurant-intelligence/connect\n"
source_yaml_url: https://artifacts.apis.io/lumitra-io/authentication/lumitra-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Restaurant
- Sales Intelligence
- B2B Data
- MCP
- Artificial Intelligence
- CRM
- Data
---

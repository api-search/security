---
anonymous_access: true
api_key_in: []
api_specs:
- filename: clinia-io-public-api-openapi.yml
  format: yaml
  label: Clinia Public API
  slug: clinia-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinia-io/openapi/clinia-io-public-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Clinia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clinia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clinia
provider_slug: clinia-io
scheme_count: 2
schemes:
- applies_to: Clinia Tools public API (https://clinia.io/api/public/*) and public MCP (https://clinia.io/api/public/mcp)
  evidence: 'OpenAPI info.description: "Ferramentas gratuitas sem autenticação."'
  name: none
  type: none
- applies_to: Clinia MCP https://clinia-ai.clinia.io/mcp
  evidence: RFC 9728 protected-resource metadata + RFC 8414 authorization-server metadata, both fetched 200 on 2026-12-24
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://nexus.clinia.io
  name: clinia-oauth
  pkce: S256
  registration_endpoint: https://nexus.clinia.io/oauth/register
  scopes:
  - clinia:read
  - clinia:write
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: clinia-io-authentication
source_filename: clinia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://clinia.io/openapi.json\n- https://clinia-ai.clinia.io/.well-known/oauth-protected-resource/mcp\n- https://nexus.clinia.io/.well-known/oauth-authorization-server\ndocs: https://docs.clinia.io/guias/aplicativos-de-ia/aplicativos-de-ia.md\nschemes:\n- name: none\n  type: none\n  applies_to: Clinia Tools public API (https://clinia.io/api/public/*) and public MCP (https://clinia.io/api/public/mcp)\n  evidence: 'OpenAPI info.description: \"Ferramentas gratuitas sem autenticação.\"'\n- name: clinia-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://nexus.clinia.io\n  registration_endpoint: https://nexus.clinia.io/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - clinia:read\n  - clinia:write\n  applies_to: Clinia MCP https://clinia-ai.clinia.io/mcp\n  evidence: RFC 9728 protected-resource metadata + RFC 8414 authorization-server\
  \ metadata, both fetched 200 on 2026-12-24\nsummary: Public tools need no credentials; the account MCP server uses OAuth 2.1-style authorization code + PKCE with dynamic client registration, acting with the connecting user's Clinia role permissions.\n"
source_yaml_url: https://artifacts.apis.io/clinia-io/authentication/clinia-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Healthcare
- WhatsApp
- Artificial Intelligence
- MCP
- Clinics
- CRM
- Brazil
---

---
anonymous_access: true
api_key_in: []
api_specs:
- filename: andesprotocol-com-agents-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Agents API
  slug: andesprotocol-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-agents-api-openapi.yml
- filename: andesprotocol-com-health-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Health API
  slug: andesprotocol-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-health-api-openapi.yml
- filename: andesprotocol-com-mandates-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Mandates API
  slug: andesprotocol-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-mandates-api-openapi.yml
- filename: andesprotocol-com-oauth-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) OAuth API
  slug: andesprotocol-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-oauth-api-openapi.yml
- filename: andesprotocol-com-organizations-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Organizations API
  slug: andesprotocol-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-organizations-api-openapi.yml
- filename: andesprotocol-com-receipts-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Receipts API
  slug: andesprotocol-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-receipts-api-openapi.yml
- filename: andesprotocol-com-review-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Review API
  slug: andesprotocol-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-review-api-openapi.yml
- filename: andesprotocol-com-verify-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) Verify API
  slug: andesprotocol-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-verify-api-openapi.yml
- filename: andesprotocol-com-well-known-api-openapi.yml
  format: yaml
  label: Andes Protocol - Chilean issuers (CMF) .well Known API
  slug: andesprotocol-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andesprotocol-com/openapi/andesprotocol-com-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Andes Protocol - Chilean issuers (CMF) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Andes Protocol - Chilean issuers (CMF) declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Andes Protocol - Chilean issuers (CMF)
provider_slug: andesprotocol-com
scheme_count: 3
schemes:
- applies_to: https://mcp.andesprotocol.com/cmf/mcp
  name: anonymous
  note: 20 tool calls per IP per hour
  type: none
- access_token: JWT (RFC 9068), ES256, 15 minutes, audience-bound (RFC 8707)
  authorizationUrl: https://pass.andesprotocol.com/oauth/authorize
  challenge: '401 with WWW-Authenticate: Bearer resource_metadata=... on protected tools'
  client_id_metadata_document_supported: true
  flow: authorizationCode
  identity_providers:
  - google
  name: andespass-oauth
  pkce: S256
  registrationUrl: https://pass.andesprotocol.com/oauth/register
  scopes:
  - history:read
  tokenUrl: https://pass.andesprotocol.com/oauth/token
  token_endpoint_auth_methods:
  - none
  - private_key_jwt
  type: oauth2
- format: pass_ key
  name: andespass-key
  note: Key shown once; relying parties only see its SHA-256; valid one year per privacy policy.
  obtain: POST https://pass.andesprotocol.com/v1/agents (self-registration, no human approval; per docs, not called)
  scheme: bearer
  type: http
slug: andesprotocol-com-authentication
source_filename: andesprotocol-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.andesprotocol.com/tools.md\n- https://mcp.andesprotocol.com/.well-known/oauth-protected-resource/cmf/mcp\n- https://pass.andesprotocol.com/.well-known/oauth-authorization-server\n- https://pass.andesprotocol.com/.well-known/andespass.json\ndocs: https://www.andesprotocol.com/tools.md\nsummary: 'CMF tools need no credential. Optional identification raises limits: OAuth 2.1 as profiled by the MCP authorization spec (2026-07-28), with AndesPass as authorization server (authorization code + PKCE S256, Google sign-in, ES256 JWT access tokens of 15 minutes, audience-bound per RFC 8707), or a self-registered AndesPass pass_ key sent as Authorization: Bearer. The AndesPass OpenAPI itself declares no securitySchemes.'\nschemes:\n- name: anonymous\n  type: none\n  applies_to: https://mcp.andesprotocol.com/cmf/mcp\n  note: 20 tool calls per IP per hour\n- name: andespass-oauth\n  type: oauth2\n  flow: authorizationCode\n\
  \  pkce: S256\n  authorizationUrl: https://pass.andesprotocol.com/oauth/authorize\n  tokenUrl: https://pass.andesprotocol.com/oauth/token\n  registrationUrl: https://pass.andesprotocol.com/oauth/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  - private_key_jwt\n  access_token: JWT (RFC 9068), ES256, 15 minutes, audience-bound (RFC 8707)\n  identity_providers:\n  - google\n  scopes:\n  - history:read\n  challenge: '401 with WWW-Authenticate: Bearer resource_metadata=... on protected tools'\n- name: andespass-key\n  type: http\n  scheme: bearer\n  format: pass_ key\n  obtain: POST https://pass.andesprotocol.com/v1/agents (self-registration, no human approval; per docs, not called)\n  note: Key shown once; relying parties only see its SHA-256; valid one year per privacy policy.\n"
source_yaml_url: https://artifacts.apis.io/andesprotocol-com/authentication/andesprotocol-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- Financial Regulators
- Chile
- Securities Issuers
- Public Procurement
- Corporate Data
- AI Agents
- OAuth
---

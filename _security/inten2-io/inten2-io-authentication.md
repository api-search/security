---
anonymous_access: false
api_key_in: []
api_specs:
- filename: inten2-io-openapi-generated.yml
  format: yaml
  label: Inten2 REST API
  slug: inten2-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inten2-io/openapi/_ae-authored/inten2-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Inten2 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Inten2 declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Inten2
provider_slug: inten2-io
scheme_count: 3
schemes:
- applies_to: Inten2 REST API (https://api.inten2.io/api/v1)
  description: 'Requests carry Authorization: Bearer <token>. A token is issued by authorizing a client at the OAuth consent screen and choosing the workspace it may use; it acts as the user, in that workspace only, with that user role. There is no separate endpoint that mints tokens.'
  in: header
  name: bearer
  scheme: bearer
  type: http
- applies_to: Inten2 MCP server (https://mcp.inten2.io/mcp) and REST API tokens
  dynamic_client_registration: https://api.inten2.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.inten2.io/oauth/authorize
      refreshUrl: https://api.inten2.io/oauth/token
      scopes:
        mcp: Access to the workspace chosen at consent
      tokenUrl: https://api.inten2.io/oauth/token
  introspection: https://api.inten2.io/oauth/introspect
  metadata: https://api.inten2.io/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://mcp.inten2.io/.well-known/oauth-protected-resource
  revocation: https://api.inten2.io/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Form webhook deliveries
  description: 'Every delivery is signed with HMAC-SHA256; the key is the lowercase hex SHA-256 of the webhook secret, sent as X-Inten2-Signature: sha256=<hex>.'
  header: X-Inten2-Signature
  in: header
  name: form-webhook-hmac
  type: apiKey
slug: inten2-io-authentication
source_filename: inten2-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Inten2 authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://inten2.io/api/\ndocs: https://inten2.io/api/\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  applies_to: Inten2 REST API (https://api.inten2.io/api/v1)\n  description: 'Requests carry Authorization: Bearer <token>. A token is issued by authorizing a client at the OAuth consent screen and choosing the workspace it may use; it acts as the user, in that workspace only, with that user role. There is no separate endpoint that mints tokens.'\n- name: oauth2\n  type: oauth2\n  applies_to: Inten2 MCP server (https://mcp.inten2.io/mcp) and REST API tokens\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.inten2.io/oauth/authorize\n      tokenUrl: https://api.inten2.io/oauth/token\n      refreshUrl: https://api.inten2.io/oauth/token\n      scopes:\n        mcp: Access to the workspace chosen at consent\n  pkce: S256\n  dynamic_client_registration: https://api.inten2.io/oauth/register\n\
  \  token_endpoint_auth_methods:\n  - none\n  introspection: https://api.inten2.io/oauth/introspect\n  revocation: https://api.inten2.io/oauth/revoke\n  metadata: https://api.inten2.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://mcp.inten2.io/.well-known/oauth-protected-resource\n- name: form-webhook-hmac\n  type: apiKey\n  in: header\n  header: X-Inten2-Signature\n  applies_to: Form webhook deliveries\n  description: 'Every delivery is signed with HMAC-SHA256; the key is the lowercase hex SHA-256 of the webhook secret, sent as X-Inten2-Signature: sha256=<hex>.'\nsession_only_actions: Workspace administration (members, invitations, workspace settings), buying a proxy and switching a worker autonomy stay session-only actions in the app.\ndocs_also:\n- https://inten2.io/knowledgebase/mcp/\n- https://inten2.io/form-webhooks/\n"
source_yaml_url: https://artifacts.apis.io/inten2-io/authentication/inten2-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Lead Generation
- Sales Prospecting
- Outreach
- LinkedIn
- MCP
- AI Agents
- B2B
---

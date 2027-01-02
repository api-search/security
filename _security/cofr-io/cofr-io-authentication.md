---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cofr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cofr declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Cofr
provider_slug: cofr-io
scheme_count: 3
schemes:
- applies_to: Private calls to Cofr-hosted MCP plugins
  bearer_methods:
  - header
  dynamic_client_registration: https://api.cofr.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.cofr.io/oauth/authorize
      refreshUrl: https://api.cofr.io/oauth/token
      scopes:
        mcp: Access to Cofr-hosted MCP services
      tokenUrl: https://api.cofr.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  metadata:
  - well-known/cofr-io-api-oauth-authorization-server.json
  - well-known/cofr-io-09vyfnjv-oauth-protected-resource.json
  name: oauth2
  note: Private calls use OAuth or scoped install credentials. A tool configured for public access may allow an anonymous call.
  pkce:
  - S256
  type: oauth2
- applies_to: Private calls to Cofr-hosted MCP plugins (scoped install credentials)
  name: install-credentials
  note: Scoped install credentials authorize private MCP access and can be revoked to stop future calls.
  type: other
- applies_to: Tools configured for public access
  name: none
  note: The registry-listed Cofr-hosted server https://09vyfnjv.mcp.cofr.io/mcp answered initialize and tools/list with no credentials (probed 2026-12-24).
  type: none
slug: cofr-io-authentication
source_filename: cofr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.cofr.io/trust/privacy\n- https://www.cofr.io/trust\n- https://api.cofr.io/.well-known/oauth-authorization-server\n- https://09vyfnjv.mcp.cofr.io/.well-known/oauth-protected-resource\ndocs: https://www.cofr.io/trust/privacy\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: Private calls to Cofr-hosted MCP plugins\n  note: Private calls use OAuth or scoped install credentials. A tool configured for public access may allow an anonymous call.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.cofr.io/oauth/authorize\n      tokenUrl: https://api.cofr.io/oauth/token\n      refreshUrl: https://api.cofr.io/oauth/token\n      scopes:\n        mcp: Access to Cofr-hosted MCP services\n  pkce:\n  - S256\n  dynamic_client_registration: https://api.cofr.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  bearer_methods:\n  - header\n  metadata:\n  - well-known/cofr-io-api-oauth-authorization-server.json\n\
  \  - well-known/cofr-io-09vyfnjv-oauth-protected-resource.json\n- name: install-credentials\n  type: other\n  applies_to: Private calls to Cofr-hosted MCP plugins (scoped install credentials)\n  note: Scoped install credentials authorize private MCP access and can be revoked to stop future calls.\n- name: none\n  type: none\n  applies_to: Tools configured for public access\n  note: The registry-listed Cofr-hosted server https://09vyfnjv.mcp.cofr.io/mcp answered initialize and tools/list with no credentials (probed 2026-12-24).\nnote: OAuth 2.0 (authorization code + PKCE S256, refresh tokens, dynamic client registration) is advertised by RFC 8414 / RFC 9728 metadata served anonymously from api.cofr.io and from the Cofr-hosted MCP host; the only advertised scope is 'mcp'. The scope description is ours (the metadata lists the scope\n  name only). Cofr's own platform MCP at https://api.cofr.io/mcp/v1 returned 401 to an anonymous request.\n"
source_yaml_url: https://artifacts.apis.io/cofr-io/authentication/cofr-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- AI Agents
- Consulting
- AI Workflows
- Hosting
---

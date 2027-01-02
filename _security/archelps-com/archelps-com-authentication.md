---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Arc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arc declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Arc
provider_slug: archelps-com
scheme_count: 2
schemes:
- applies_to: https://api.archelps.com/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://api.archelps.com/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://api.archelps.com/mcp/oauth/authorize
      refreshUrl: https://api.archelps.com/mcp/oauth/token
      scopes:
        arc.mcp: Access to the Arc engineering workspace MCP resource (name from scopes_supported; no description published)
      tokenUrl: https://api.archelps.com/mcp/oauth/token
  name: arc-mcp-oauth
  pkce: S256
  revocation_endpoint: https://api.archelps.com/mcp/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: arc-free-skills local MCP server
  name: local-stdio
  note: The local stdio server runs on the user's machine against a chosen workspace folder and has no authentication (docs/TOOLS.md).
  type: none
slug: archelps-com-authentication
source_filename: archelps-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://api.archelps.com/.well-known/oauth-protected-resource/mcp\n- https://api.archelps.com/mcp/oauth/.well-known/oauth-authorization-server\nschemes:\n- name: arc-mcp-oauth\n  type: oauth2\n  applies_to: https://api.archelps.com/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.archelps.com/mcp/oauth/authorize\n      tokenUrl: https://api.archelps.com/mcp/oauth/token\n      refreshUrl: https://api.archelps.com/mcp/oauth/token\n      scopes:\n        arc.mcp: Access to the Arc engineering workspace MCP resource (name from scopes_supported; no description published)\n  pkce: S256\n  dynamic_client_registration: https://api.archelps.com/mcp/oauth/register\n  revocation_endpoint: https://api.archelps.com/mcp/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n- name: local-stdio\n  type: none\n  applies_to: arc-free-skills local MCP server\n  note: The local stdio server\
  \ runs on the user's machine against a chosen workspace folder and has no authentication (docs/TOOLS.md).\nsummary: The observed hosted MCP resource uses OAuth 2.0 authorization code with PKCE and dynamic client registration (public clients, no client secret); the published local skills server needs no credentials.\n"
source_yaml_url: https://artifacts.apis.io/archelps-com/authentication/archelps-com-authentication.yml
summary_line: 2 schemes
tags:
- Procurement
- Robotics
- Artificial Intelligence
---

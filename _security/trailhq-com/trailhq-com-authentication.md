---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Trail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trail declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trail
provider_slug: trailhq-com
scheme_count: 1
schemes:
- applies_to: https://app.trailhq.com/api/v1/mcp
  dynamic_client_registration: https://app.trailhq.com/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.trailhq.com/oauth/authorize
      refreshUrl: https://app.trailhq.com/oauth/token
      scopes: {}
      tokenUrl: https://app.trailhq.com/oauth/token
  name: trail-mcp-oauth
  pkce:
  - S256
  protected_resource_metadata: https://app.trailhq.com/.well-known/oauth-protected-resource
  scopes_note: The authorization-server metadata publishes no scopes_supported.
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: trailhq-com-authentication
source_filename: trailhq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.trailhq.com/.well-known/oauth-authorization-server\nschemes:\n- name: trail-mcp-oauth\n  type: oauth2\n  applies_to: https://app.trailhq.com/api/v1/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.trailhq.com/oauth/authorize\n      tokenUrl: https://app.trailhq.com/oauth/token\n      refreshUrl: https://app.trailhq.com/oauth/token\n      scopes: {}\n  pkce:\n  - S256\n  dynamic_client_registration: https://app.trailhq.com/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  protected_resource_metadata: https://app.trailhq.com/.well-known/oauth-protected-resource\n  scopes_note: The authorization-server metadata publishes no scopes_supported.\nnote: Authentication for the marketed REST and GraphQL APIs is not publicly documented (https://trailhq.com/docs\n  is a \"Coming soon\" placeholder).\n"
source_yaml_url: https://artifacts.apis.io/trailhq-com/authentication/trailhq-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Context Graph
- MCP
- Business Rules
- Knowledge Management
- Developer Tools
- Enterprise AI
---

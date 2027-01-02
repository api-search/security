---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Plyxl Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plyxl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Plyxl
provider_slug: plyxl
scheme_count: 1
schemes:
- applies_to: https://oapp.plyxl.com/api/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://oapp.plyxl.com/api/mcp/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://oapp.plyxl.com/mcp/authorize
      refreshUrl: https://oapp.plyxl.com/api/mcp/oauth/token
      scopes:
      - read
      - change
      tokenUrl: https://oapp.plyxl.com/api/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: S256
  revocation_endpoint: https://oapp.plyxl.com/api/mcp/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: plyxl-authentication
source_filename: plyxl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Plyxl authentication\ngenerated: '2026-12-23'\nmethod: probed\nsource:\n- https://oapp.plyxl.com/.well-known/oauth-authorization-server\n- https://oapp.plyxl.com/.well-known/oauth-protected-resource\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://oapp.plyxl.com/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://oapp.plyxl.com/mcp/authorize\n      tokenUrl: https://oapp.plyxl.com/api/mcp/oauth/token\n      refreshUrl: https://oapp.plyxl.com/api/mcp/oauth/token\n      scopes: [read, change]\n  pkce: S256\n  dynamic_client_registration: https://oapp.plyxl.com/api/mcp/oauth/register\n  revocation_endpoint: https://oapp.plyxl.com/api/mcp/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\nsummary:\n  styles: [oauth2]\n  note: Read from the authorization-server and protected-resource metadata documents; none of the endpoints above was called. App sign-in\
  \ itself is at https://app.plyxl.com/sign-in (work email).\n"
source_yaml_url: https://artifacts.apis.io/plyxl/authentication/plyxl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- ERP
- Manufacturing
- Artificial Intelligence
- MCP
- Inventory
- Scheduling
---

---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Units Authentication
name_suffix: Authentication
oauth_flows: []
overview: Units declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Units
provider_slug: units
scheme_count: 1
schemes:
- applies_to: Units Studio MCP server (https://units.school/api/studio/mcp)
  bearer_methods:
  - header
  challenge: 'WWW-Authenticate: Bearer resource_metadata="https://units.school/.well-known/oauth-protected-resource" (observed on an anonymous initialize, HTTP 401)'
  dynamic_client_registration: https://units.school/api/studio/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://units.school/oauth/authorize
      refreshUrl: https://units.school/api/studio/oauth/token
      scopes:
        studio: Access to Units Studio (scope advertised in the protected-resource and authorization-server metadata; no description published)
      tokenUrl: https://units.school/api/studio/oauth/token
  name: units-studio-oauth
  note: 'Studio page: "You sign in with your account in the browser. There is no token to paste."'
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: units-authentication
source_filename: units-authentication.yml
source_heading: Authentication Profile
source_url: https://units.school/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://units.school/.well-known/oauth-authorization-server\nsources:\n- https://units.school/.well-known/oauth-protected-resource\n- https://units.school/.well-known/oauth-authorization-server\n- https://units.school/studio/mcp\nname: Units authentication\ndocs: https://units.school/studio/mcp\nschemes:\n- name: units-studio-oauth\n  type: oauth2\n  applies_to: Units Studio MCP server (https://units.school/api/studio/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://units.school/oauth/authorize\n      tokenUrl: https://units.school/api/studio/oauth/token\n      refreshUrl: https://units.school/api/studio/oauth/token\n      scopes:\n        studio: Access to Units Studio (scope advertised in the protected-resource and authorization-server metadata; no description\n          published)\n  pkce: S256\n  dynamic_client_registration: https://units.school/api/studio/oauth/register\n  token_endpoint_auth_methods:\n\
  \  - none\n  bearer_methods:\n  - header\n  challenge: 'WWW-Authenticate: Bearer resource_metadata=\"https://units.school/.well-known/oauth-protected-resource\" (observed\n    on an anonymous initialize, HTTP 401)'\n  note: 'Studio page: \"You sign in with your account in the browser. There is no token to paste.\"'\nnotes:\n- 'No public REST API: https://units.school/developers says Units does not offer a public API. The only machine surface requiring\n  authentication is the Studio MCP server.'\n"
source_yaml_url: https://artifacts.apis.io/units/authentication/units-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Education
- Online School
- AI Tutoring
- Video Production
- MCP
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: docmake-io-openapi-generated.yml
  format: yaml
  label: DocMake API
  slug: docmake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docmake-io/openapi/_ae-authored/docmake-io-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DocMake Authentication
name_suffix: Authentication
oauth_flows: []
overview: DocMake secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DocMake
provider_slug: docmake-io
scheme_count: 2
schemes:
- applies_to: REST API https://app.docmake.io/api/v1 and the hosted MCP server
  description: 'Workspace API key created in Settings -> API Keys, prefixed dm_, sent as Authorization: Bearer dm_... over HTTPS, never in a query string. A key acts as its workspace owner and reaches nothing else. Two keys on Free, unlimited on Pro.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/_ae-authored/docmake-io-openapi-generated.yml
  - https://docmake.io/developers
  type: http
- applies_to: Hosted MCP server https://app.docmake.io/mcp/v1
  description: OAuth 2.1 with PKCE; the client registers itself, the person signs in, picks one workspace and allows the connection.
  dynamic_client_registration: https://app.docmake.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.docmake.io/oauth/authorize
      scopes:
        mcp:use: Use the MCP tools in one chosen workspace
      tokenUrl: https://app.docmake.io/oauth/token
  name: mcp-oauth
  pkce: S256
  sources:
  - https://app.docmake.io/.well-known/oauth-authorization-server
  - https://docmake.io/mcp
  type: oauth2
slug: docmake-io-authentication
source_filename: docmake-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docmake.io/developers\n- https://docmake.io/mcp\n- https://app.docmake.io/.well-known/oauth-authorization-server\ndocs: https://docmake.io/developers#limits\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: REST API https://app.docmake.io/api/v1 and the hosted MCP server\n  description: 'Workspace API key created in Settings -> API Keys, prefixed dm_, sent as Authorization: Bearer dm_... over HTTPS, never in a query string. A key acts as its workspace owner and reaches nothing else. Two keys on Free, unlimited on Pro.'\n  sources:\n  - openapi/_ae-authored/docmake-io-openapi-generated.yml\n  - https://docmake.io/developers\n- name: mcp-oauth\n  type: oauth2\n  applies_to: Hosted MCP server https://app.docmake.io/mcp/v1\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.docmake.io/oauth/authorize\n      tokenUrl: https://app.docmake.io/oauth/token\n\
  \      scopes:\n        mcp:use: Use the MCP tools in one chosen workspace\n  pkce: S256\n  dynamic_client_registration: https://app.docmake.io/oauth/register\n  description: OAuth 2.1 with PKCE; the client registers itself, the person signs in, picks one workspace and allows the connection.\n  sources:\n  - https://app.docmake.io/.well-known/oauth-authorization-server\n  - https://docmake.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/docmake-io/authentication/docmake-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Document Generation
- PDF
- DOCX
- Templates
- MCP
- Documents
---

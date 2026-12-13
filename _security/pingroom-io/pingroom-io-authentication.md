---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pingroom-io-openapi-generated.yml
  format: yaml
  label: PingRoom API
  slug: pingroom-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingroom-io/openapi/_ae-authored/pingroom-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PingRoom Authentication
name_suffix: Authentication
oauth_flows: []
overview: PingRoom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PingRoom
provider_slug: pingroom-io
scheme_count: 1
schemes:
- authorize_url: https://api.pingroom.io/oauth/authorize
  evidence: Generic MCP clients expect OAuth-shaped flows.
  flows:
  - authorization_code
  name: PingRoom OAuth
  scopes:
  - openid
  - email
  - pingroom:full
  type: oauth2
slug: pingroom-io-authentication
source_filename: pingroom-io-authentication.yml
source_heading: Authentication Profile
source_url: https://pingroom.io/blog/mcp-oauth-and-the-five-minute-connection.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pingroom.io/blog/mcp-oauth-and-the-five-minute-connection.md\nsources:\n- https://pingroom.io/blog/mcp-oauth-and-the-five-minute-connection.md\n- https://pingroom.io/.well-known/oauth-protected-resource\n- https://pingroom.io/.well-known/oauth-authorization-server\n- https://pingroom.io/blog/pair-pingroom-cli-without-copying-a-token.md\nschemes:\n- type: oauth2\n  name: PingRoom OAuth\n  evidence: Generic MCP clients expect OAuth-shaped flows.\n  flows:\n  - authorization_code\n  authorize_url: https://api.pingroom.io/oauth/authorize\n  scopes:\n  - openid\n  - email\n  - pingroom:full\ndocs: https://pingroom.io/blog/mcp-oauth-and-the-five-minute-connection.md\n"
source_yaml_url: https://artifacts.apis.io/pingroom-io/authentication/pingroom-io-authentication.yml
summary_line: 1 scheme
tags:
- Communications
- Short-form
- Messaging
- Collaboration
---

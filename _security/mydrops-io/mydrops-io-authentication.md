---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mydrops-io-openapi-generated.yml
  format: yaml
  label: MyDrops API
  slug: mydrops-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydrops-io/openapi/_ae-authored/mydrops-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MyDrops Authentication
name_suffix: Authentication
oauth_flows: []
overview: MyDrops declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: MyDrops
provider_slug: mydrops-io
scheme_count: 3
schemes:
- header: 'Authorization: Bearer mdk_your_key'
  key_prefix: mdk_
  note: API key from Settings › AI apps, Read or Read+write, shown once, acts as you in one workspace; optional daily new-drop limit.
  scheme: bearer
  type: http
- in: header
  name: X-API-Key
  note: '"X-API-Key: mdk_your_key works too."'
  type: apiKey
- dynamic_client_registration: https://mydrops.io/api/auth/oauth2/register
  flows:
    authorizationCode:
      authorizationUrl: https://mydrops.io/api/auth/oauth2/authorize
      scopes:
      - mydrops:read
      - mydrops:write
      - offline_access
      tokenUrl: https://mydrops.io/api/auth/oauth2/token
  note: Used by MCP clients signing in through the browser.
  pkce: S256
  type: oauth2
slug: mydrops-io-authentication
source_filename: mydrops-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mydrops.io/docs/api/keys ; https://mydrops.io/.well-known/oauth-authorization-server\ndocs: https://mydrops.io/docs/api/keys\nschemes:\n- type: http\n  scheme: bearer\n  header: 'Authorization: Bearer mdk_your_key'\n  key_prefix: mdk_\n  note: API key from Settings › AI apps, Read or Read+write, shown once, acts as you in one workspace; optional daily new-drop limit.\n- type: apiKey\n  in: header\n  name: X-API-Key\n  note: '\"X-API-Key: mdk_your_key works too.\"'\n- type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mydrops.io/api/auth/oauth2/authorize\n      tokenUrl: https://mydrops.io/api/auth/oauth2/token\n      scopes:\n      - mydrops:read\n      - mydrops:write\n      - offline_access\n  pkce: S256\n  dynamic_client_registration: https://mydrops.io/api/auth/oauth2/register\n  note: Used by MCP clients signing in through the browser.\n"
source_yaml_url: https://artifacts.apis.io/mydrops-io/authentication/mydrops-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Bookmarks
- Knowledge Management
- AI Memory
- MCP
- Agents
- Read-it-Later
- Search
---

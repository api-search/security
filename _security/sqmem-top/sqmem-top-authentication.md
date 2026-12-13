---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth2 authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nuto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nuto declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nuto
provider_slug: sqmem-top
scheme_count: 1
schemes:
- authorize_url: https://nuto.sqmem.top/oauth/mcp/authorize
  evidence: '"authorization_endpoint":"https://nuto.sqmem.top/oauth/mcp/authorize"'
  flows:
  - authorization_code
  - refresh_token
  name: OAuth2
  scopes:
  - memory:ro
  - memory:rw
  - issue:ro
  - issue:rw
  - sync
  - calendar:prefs
  type: oauth2
slug: sqmem-top-authentication
source_filename: sqmem-top-authentication.yml
source_heading: Authentication Profile
source_url: https://nuto.sqmem.top/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://nuto.sqmem.top/.well-known/oauth-protected-resource/mcp\nsources:\n- https://nuto.sqmem.top/.well-known/oauth-protected-resource/mcp\n- https://nuto.sqmem.top/.well-known/oauth-authorization-server\ndescription: OAuth2 authentication\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: '\"authorization_endpoint\":\"https://nuto.sqmem.top/oauth/mcp/authorize\"'\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://nuto.sqmem.top/oauth/mcp/authorize\n  scopes:\n  - memory:ro\n  - memory:rw\n  - issue:ro\n  - issue:rw\n  - sync\n  - calendar:prefs\ndocs: https://nuto.sqmem.top/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/sqmem-top/authentication/sqmem-top-authentication.yml
summary_line: 1 scheme
tags:
- Collaboration
- Artificial Intelligence
- Productivity
- Task Management
- Teamwork
---

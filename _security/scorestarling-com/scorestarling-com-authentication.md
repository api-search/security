---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for ScoreStarling MCP server
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScoreStarling Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScoreStarling declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ScoreStarling
provider_slug: scorestarling-com
scheme_count: 1
schemes:
- evidence: 'It sends Authorization: Bearer … on every MCP request.'
  flows:
  - authorization_code
  header: Authorization
  location: header
  name: Bearer
  scopes:
  - openid
  - email
  - profile
  type: http-bearer
slug: scorestarling-com-authentication
source_filename: scorestarling-com-authentication.yml
source_heading: Authentication Profile
source_url: https://scorestarling.com/blog/remote-mcp-server-oauth
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scorestarling.com/blog/remote-mcp-server-oauth\nsources:\n- https://scorestarling.com/blog/remote-mcp-server-oauth\n- https://scorestarling.com/mcp/setup\ndescription: Authentication for ScoreStarling MCP server\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'It sends Authorization: Bearer … on every MCP request.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - email\n  - profile\ndocs: https://scorestarling.com/blog/remote-mcp-server-oauth\n"
source_yaml_url: https://artifacts.apis.io/scorestarling-com/authentication/scorestarling-com-authentication.yml
summary_line: 1 scheme
tags:
- Music
- Artificial Intelligence
- Sheet Music
- Transcription
- Arrangement
---

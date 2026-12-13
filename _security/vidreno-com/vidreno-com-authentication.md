---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Vidreno
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vidreno Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vidreno declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vidreno
provider_slug: vidreno-com
scheme_count: 1
schemes:
- authorize_url: https://vidreno.com/oauth/authorize
  evidence: Agents use OAuth 2.1 bearer tokens issued by https://vidreno.com for the MCP server at https://vidreno.com/mcp.
  flows:
  - authorization_code
  how_to_obtain: Obtain tokens with the authorization‑code flow with PKCE (S256) via the user's browser consent screen.
  name: OAuth 2.1
  scopes:
  - films:read
  - films:write
  - videos:read
  - videos:write
  - earn:read
  - projects:read
  - projects:write
  type: oauth2
slug: vidreno-com-authentication
source_filename: vidreno-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vidreno.com/auth.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vidreno.com/auth.md\nsources:\n- https://vidreno.com/auth.md\n- https://vidreno.com/tutorials/signing-in-to-your-account\ndescription: Authentication methods for Vidreno\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Agents use OAuth 2.1 bearer tokens issued by https://vidreno.com for the MCP server at https://vidreno.com/mcp.\n  flows:\n  - authorization_code\n  authorize_url: https://vidreno.com/oauth/authorize\n  scopes:\n  - films:read\n  - films:write\n  - videos:read\n  - videos:write\n  - earn:read\n  - projects:read\n  - projects:write\n  how_to_obtain: Obtain tokens with the authorization‑code flow with PKCE (S256) via the user's browser consent screen.\ndocs: https://vidreno.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/vidreno-com/authentication/vidreno-com-authentication.yml
summary_line: 1 scheme
tags:
- Video
- Film
- Platform
- Independent
- Creators
---

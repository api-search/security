---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth 2.1 with PKCE. The user signs in with their Osome account in a browser window and approves the connection. No API keys.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Osome2 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Osome2 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Osome2
provider_slug: osome2
scheme_count: 1
schemes:
- evidence: OAuth 2.1 with PKCE. The user signs in with their Osome account in a browser window and approves the connection.
  flows:
  - authorization_code
  how_to_obtain: User signs in via browser and approves the connection; tokens are issued by the authorization server at https://mcp.osome.com/.well-known/oauth-authorization-server
  name: OAuth 2.1 with PKCE
  scopes:
  - company:documents:write
  type: oauth2
slug: osome2-authentication
source_filename: osome2-authentication.yml
source_heading: Authentication Profile
source_url: https://osome.com/ai.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://osome.com/ai.md\nsources:\n- https://osome.com/ai.md\ndescription: OAuth 2.1 with PKCE. The user signs in with their Osome account in a browser window and approves the connection. No API keys.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: OAuth 2.1 with PKCE. The user signs in with their Osome account in a browser window and approves the connection.\n  flows:\n  - authorization_code\n  scopes:\n  - company:documents:write\n  how_to_obtain: User signs in via browser and approves the connection; tokens are issued by the authorization server at https://mcp.osome.com/.well-known/oauth-authorization-server\ndocs: https://osome.com/ai.md\n"
source_yaml_url: https://artifacts.apis.io/osome2/authentication/osome2-authentication.yml
summary_line: 1 scheme
tags:
- Incorporation
- Accounting
- Company Secretarial
- Multi‑currency Bookkeeping
- AI Platform
- Global Business Services
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: penlog-app-openapi-generated.yml
  format: yaml
  label: Penlog API
  slug: penlog-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penlog-app/openapi/_ae-authored/penlog-app-openapi-generated.yml
auth_types: []
description: Authentication methods for Penlog as described in the documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Penlog Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penlog declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Penlog
provider_slug: penlog-app
scheme_count: 2
schemes:
- authorize_url: https://mcp.penlog.app
  evidence: When prompted to authenticate, you'll be taken to mcp.penlog.app to Sign in with Apple and approve access for your account.
  flows:
  - authorization_code
  how_to_obtain: User clicks the connector in the MCP client, is redirected to mcp.penlog.app, signs in with Apple and approves the requested scopes.
  name: Apple Sign‑In OAuth
  type: oauth2
- evidence: Point your client at the endpoint with the token as a bearer credential.
  header: Authorization
  how_to_obtain: In the Penlog app, go to Settings → API tokens, create a token (requires Pro). The token is shown once and starts with plg_live_.
  location: header
  name: plg_live_ token
  type: http-bearer
slug: penlog-app-authentication
source_filename: penlog-app-authentication.yml
source_heading: Authentication Profile
source_url: https://penlog.app/docs/quickstart/
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://penlog.app/docs/quickstart/\nsources:\n- https://penlog.app/docs/quickstart/\n- https://penlog.app/docs/connect/claude/\n- https://penlog.app/docs/remote-mcp/\n- https://penlog.app/docs/troubleshooting/\ndescription: Authentication methods for Penlog as described in the documentation.\nschemes:\n- type: oauth2\n  name: Apple Sign‑In OAuth\n  evidence: When prompted to authenticate, you'll be taken to mcp.penlog.app to Sign in with Apple and approve access for your account.\n  flows:\n  - authorization_code\n  authorize_url: https://mcp.penlog.app\n  how_to_obtain: User clicks the connector in the MCP client, is redirected to mcp.penlog.app, signs in with Apple and approves the requested\n    scopes.\n- type: http-bearer\n  name: plg_live_ token\n  evidence: Point your client at the endpoint with the token as a bearer credential.\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: In the Penlog app, go to Settings → API tokens, create a token (requires Pro). The token is shown once and starts with plg_live_.\ndocs: https://penlog.app/docs/quickstart/\n"
source_yaml_url: https://artifacts.apis.io/penlog-app/authentication/penlog-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- Journaling
- iOS
---

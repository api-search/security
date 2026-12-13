---
anonymous_access: false
api_key_in: []
api_specs:
- filename: worklore-dev-openapi-generated.yml
  format: yaml
  label: Worklore API
  slug: worklore-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklore-dev/openapi/_ae-authored/worklore-dev-openapi-generated.yml
auth_types: []
description: Authentication schemes published on Worklore pages
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Worklore Authentication
name_suffix: Authentication
oauth_flows: []
overview: Worklore declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Worklore
provider_slug: worklore-dev
scheme_count: 2
schemes:
- evidence: 'It turns out an MCP server that requires auth just has to be a small OAuth 2.1 authorization server: publish two discovery documents, support dynamic client registration (the client registers itself), require PKCE, and serve an authorization-code flow with a consent screen.'
  flows:
  - authorization_code
  how_to_obtain: Dynamic client registration via POST /register returns a client_id; the client then performs the standard authorization‑code flow with PKCE (S256) to obtain a bearer token.
  name: OAuth 2.1 Authorization Code with PKCE
  type: oauth2
- authorize_url: https://intervals.icu/oauth/authorize
  evidence: Intervals' OAuth mostly follows the standard authorization-code flow — but four deviations cost me real debugging time, and none of them are documented in one place.
  flows:
  - authorization_code
  how_to_obtain: Client registers with Intervals.icu to receive client_id and client_secret, then builds the authorize URL and redirects the user. After the callback, POST https://intervals.icu/api/oauth/token with form fields client_id, client_secret, code to receive an access_token.
  name: Intervals.icu Authorization Code
  type: oauth2
slug: worklore-dev-authentication
source_filename: worklore-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://worklore.dev/s/2026-09-23-an-mcp-server-that-signs-users-in-oauth-2-1-on-aws-lambda-st
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://worklore.dev/s/2026-09-23-an-mcp-server-that-signs-users-in-oauth-2-1-on-aws-lambda-st\nsources:\n- https://worklore.dev/s/2026-09-23-an-mcp-server-that-signs-users-in-oauth-2-1-on-aws-lambda-st\n- https://worklore.dev/s/2026-04-15-intervals-icu-oauth-quirks-no-refresh-token-duplicate-scope-\n- https://worklore.dev/t/oauth\n- https://worklore.dev/t/authentication\ndescription: Authentication schemes published on Worklore pages\nschemes:\n- type: oauth2\n  name: OAuth 2.1 Authorization Code with PKCE\n  evidence: 'It turns out an MCP server that requires auth just has to be a small OAuth 2.1 authorization server: publish two discovery documents,\n    support dynamic client registration (the client registers itself), require PKCE, and serve an authorization-code flow with a consent screen.'\n  flows:\n  - authorization_code\n  how_to_obtain: Dynamic client registration via\
  \ POST /register returns a client_id; the client then performs the standard authorization‑code\n    flow with PKCE (S256) to obtain a bearer token.\n- type: oauth2\n  name: Intervals.icu Authorization Code\n  evidence: Intervals' OAuth mostly follows the standard authorization-code flow — but four deviations cost me real debugging time, and none of\n    them are documented in one place.\n  flows:\n  - authorization_code\n  authorize_url: https://intervals.icu/oauth/authorize\n  how_to_obtain: Client registers with Intervals.icu to receive client_id and client_secret, then builds the authorize URL and redirects the user.\n    After the callback, POST https://intervals.icu/api/oauth/token with form fields client_id, client_secret, code to receive an access_token.\ndocs: https://worklore.dev/s/2026-09-23-an-mcp-server-that-signs-users-in-oauth-2-1-on-aws-lambda-st\n"
source_yaml_url: https://artifacts.apis.io/worklore-dev/authentication/worklore-dev-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Automation
- Testing
- Analytics
- OAuth
- Serverless
- Python
- Amazon Web Services
---

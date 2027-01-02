---
anonymous_access: false
api_key_in: []
api_specs:
- filename: financier-sh-api-openapi.json
  format: json
  label: Financier API API
  slug: financier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financier-sh/openapi/_original/financier-sh-api-openapi.json
auth_types: []
description: Financier authentication for agents
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Financier Authentication
name_suffix: Authentication
oauth_flows: []
overview: Financier declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Financier
provider_slug: financier-sh
scheme_count: 2
schemes:
- authorize_url: https://financier.sh/auth/oauth2/authorize
  evidence: Acting for a person, interactively | OAuth 2.1 authorization code with PKCE.
  flows:
  - authorization_code
  how_to_obtain: Register an OAuth client with RFC 7591 dynamic client registration at https://financier.sh/auth/oauth2/register, then send the person to the authorize URL with response_type=code, client_id, redirect_uri, scope and a PKCE code_challenge. Exchange the returned code for an access token at the token endpoint.
  name: Authorization Code with PKCE
  scopes:
  - financier:read
  - financier:write
  - offline_access
  type: oauth2
- evidence: A person's own script or agent | API key created by that person, header x-api-key.
  header: x-api-key
  how_to_obtain: A person creates an API key in Settings → Developer; the key is then sent in the x-api-key header.
  location: header
  name: API Key
  type: apiKey
slug: financier-sh-authentication
source_filename: financier-sh-authentication.yml
source_heading: Authentication Profile
source_url: https://financier.sh/auth.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://financier.sh/auth.md\nsources:\n- https://financier.sh/auth.md\n- https://financier.sh/auth.md\ndescription: Financier authentication for agents\nschemes:\n- type: oauth2\n  name: Authorization Code with PKCE\n  evidence: Acting for a person, interactively | OAuth 2.1 authorization code with PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://financier.sh/auth/oauth2/authorize\n  scopes:\n  - financier:read\n  - financier:write\n  - offline_access\n  how_to_obtain: Register an OAuth client with RFC 7591 dynamic client registration at https://financier.sh/auth/oauth2/register, then send the\n    person to the authorize URL with response_type=code, client_id, redirect_uri, scope and a PKCE code_challenge. Exchange the returned code\n    for an access token at the token endpoint.\n- type: apiKey\n  name: API Key\n  evidence: A person's own script or agent | API\
  \ key created by that person, header x-api-key.\n  location: header\n  header: x-api-key\n  how_to_obtain: A person creates an API key in Settings → Developer; the key is then sent in the x-api-key header.\ndocs: https://financier.sh/auth.md\n"
source_yaml_url: https://artifacts.apis.io/financier-sh/authentication/financier-sh-authentication.yml
summary_line: 2 schemes
tags:
- Finance
- PersonalFinance
- Budgeting
- API
- FinTech
---

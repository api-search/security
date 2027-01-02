---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deedarc-com-v1-openapi.json
  format: json
  label: DeedArc V1 API
  slug: deedarc-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deedarc-com/openapi/_original/deedarc-com-v1-openapi.json
auth_types: []
description: DeedArc uses OAuth2 with the authorization code flow and PKCE.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DeedArc Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeedArc declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DeedArc
provider_slug: deedarc-com
scheme_count: 1
schemes:
- authorize_url: https://deedarc.com
  evidence: Use the authorisation code flow with PKCE S256 and one explicit resource.
  flows:
  - authorization_code
  how_to_obtain: Pre‑registered client ID and redirect URI are assigned by DeedArc; there is no open registration.
  name: DeedArc OAuth2 PKCE
  scopes:
  - deals:read
  type: oauth2
slug: deedarc-com-authentication
source_filename: deedarc-com-authentication.yml
source_heading: Authentication Profile
source_url: https://deedarc.com/docs/oauth/
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://deedarc.com/docs/oauth/\nsources:\n- https://deedarc.com/docs/oauth/\n- https://deedarc.com/docs/oauth/\n- https://deedarc.com/docs/indicative-quote/\n- https://deedarc.com/docs/indicative-quote/\ndescription: DeedArc uses OAuth2 with the authorization code flow and PKCE.\nschemes:\n- type: oauth2\n  name: DeedArc OAuth2 PKCE\n  evidence: Use the authorisation code flow with PKCE S256 and one explicit resource.\n  flows:\n  - authorization_code\n  authorize_url: https://deedarc.com\n  scopes:\n  - deals:read\n  how_to_obtain: Pre‑registered client ID and redirect URI are assigned by DeedArc; there is no open registration.\ndocs: https://deedarc.com/docs/oauth/\n"
source_yaml_url: https://artifacts.apis.io/deedarc-com/authentication/deedarc-com-authentication.yml
summary_line: 1 scheme
tags:
- Finance
- Bridging Loans
- United Kingdom
- Fintech
---

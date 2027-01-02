---
anonymous_access: false
api_key_in: []
api_specs:
- filename: redbooth-openapi-generated.yml
  format: yaml
  label: Redbooth API
  slug: redbooth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redbooth/openapi/_ae-authored/redbooth-openapi-generated.yml
auth_types: []
description: Redbooth uses OAuth2 with a three‑legged authorization code flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Redbooth Authentication
name_suffix: Authentication
oauth_flows: []
overview: Redbooth declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Redbooth
provider_slug: redbooth
scheme_count: 1
schemes:
- authorize_url: https://redbooth.com/oauth2/authorize
  evidence: Apps connect to Redbooth via OAuth2, an open standard followed by most last generation APIs to authenticate and authorise external apps.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register an app to get a client_id and client_secret, then direct the user to the authorize URL to obtain an authorization code, exchange it at the token URL for an access token and refresh token.
  name: OAuth2
  scopes:
  - all
  type: oauth2
slug: redbooth-authentication
source_filename: redbooth-authentication.yml
source_heading: Authentication Profile
source_url: https://redbooth.com/api/authentication/
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://redbooth.com/api/authentication/\nsources:\n- https://redbooth.com/api/authentication/\n- https://redbooth.com/api/getting-started/\ndescription: Redbooth uses OAuth2 with a three‑legged authorization code flow.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Apps connect to Redbooth via OAuth2, an open standard followed by most last generation APIs to authenticate and authorise external\n    apps.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://redbooth.com/oauth2/authorize\n  scopes:\n  - all\n  how_to_obtain: Register an app to get a client_id and client_secret, then direct the user to the authorize URL to obtain an authorization code,\n    exchange it at the token URL for an access token and refresh token.\nnote: API calls can include the access token as a query parameter (e.g., ?access_token=...), but the authentication scheme is\
  \ OAuth2.\ndocs: https://redbooth.com/api/authentication/\n"
source_yaml_url: https://artifacts.apis.io/redbooth/authentication/redbooth-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Project Management
- Collaboration
- Software-as-a-Service
- Productivity
---

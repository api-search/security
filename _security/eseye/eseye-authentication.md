---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eseye-openapi-generated.yml
  format: yaml
  label: Eseye API
  slug: eseye-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eseye/openapi/_ae-authored/eseye-openapi-generated.yml
auth_types: []
description: Eseye APIs use the OAuth 2.0 client credentials grant to obtain a bearer token, which is then sent in the Authorization header of each request.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Eseye Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eseye declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Eseye
provider_slug: eseye
scheme_count: 1
schemes:
- evidence: Authenticate an API service account with OAuth 2.0 client credentials.
  flows:
  - client_credentials
  how_to_obtain: Provide the client ID and client secret (Base64‑encoded as Basic Authorization header) to the token endpoint to receive an access token.
  name: OAuth 2.0 Client Credentials
  scopes:
  - api/api
  token_url: https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token
  type: oauth2
slug: eseye-authentication
source_filename: eseye-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.eseye.com/api-reference/authentication.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.eseye.com/api-reference/authentication.md\nsources:\n- https://docs.eseye.com/api-reference/authentication.md\n- https://docs.eseye.com/api-reference/authentication/request-access-token.md\n- https://docs.eseye.com/api-reference/connectivity-metrics/authentication-metrics.md\n- https://docs.eseye.com/api-reference/add-a-user-for-infinity-api-access.md\ndescription: Eseye APIs use the OAuth 2.0 client credentials grant to obtain a bearer token, which is then sent in the Authorization header of\n  each request.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: Authenticate an API service account with OAuth 2.0 client credentials.\n  flows:\n  - client_credentials\n  token_url: https://eseye-idp-prod.auth.<region>.amazoncognito.com/oauth2/token\n  scopes:\n  - api/api\n  how_to_obtain: Provide the client ID and client secret (Base64‑encoded as\
  \ Basic Authorization header) to the token endpoint to receive an access\n    token.\ndocs: https://docs.eseye.com/api-reference/authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/eseye/authentication/eseye-authentication.yml
summary_line: 1 scheme
tags:
- IoT
- Connectivity
- eSIM
- Platform
- Enterprise
---

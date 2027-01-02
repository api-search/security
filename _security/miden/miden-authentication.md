---
anonymous_access: false
api_key_in: []
api_specs:
- filename: miden-openapi-generated.yml
  format: yaml
  label: Miden API
  slug: miden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miden/openapi/_ae-authored/miden-openapi-generated.yml
auth_types: []
description: Miden uses OAuth 2.0 client credentials flow. A client first authenticates to the token endpoint with HTTP Basic using its client_id and client_secret, receives a short‑lived Bearer token, and then includes that token in the Authorization header of subsequent API calls.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Miden Authentication
name_suffix: Authentication
oauth_flows: []
overview: Miden declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Miden
provider_slug: miden
scheme_count: 2
schemes:
- evidence: The endpoint uses **Basic Authentication:**
  header: Authorization
  how_to_obtain: Register, login, and fetch your client ID and client secret from the developer page in the dashboard; then Base64‑encode "client_id:client_secret" and send it in the Authorization header when POSTing to the token endpoint.
  location: header
  name: OAuth Token Endpoint Basic Authentication
  token_url: https://sandbox-identityserver.midencards.io/connect/token
  type: http-basic
- evidence: 'Once you have the access_token, include it as a Bearer token in the Authorization header of every subsequent API request:Authorization: Bearer <access_token>'
  header: Authorization
  how_to_obtain: Obtain a short‑lived access token by exchanging the client ID and client secret at the token endpoint (see the Basic Authentication scheme).
  location: header
  name: Bearer Access Token
  type: http-bearer
slug: miden-authentication
source_filename: miden-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.miden.co/authentication/get-access-token.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.miden.co/authentication/get-access-token.md\nsources:\n- https://docs.miden.co/authentication/get-access-token.md\n- https://docs.miden.co/authentication/generate-signature.md\n- https://docs.miden.co/authentication/errors-and-status-codes.md\n- https://docs.miden.co/authentication/idempotency-in-miden-apis.md\ndescription: Miden uses OAuth 2.0 client credentials flow. A client first authenticates to the token endpoint with HTTP Basic using its client_id\n  and client_secret, receives a short‑lived Bearer token, and then includes that token in the Authorization header of subsequent API calls.\nschemes:\n- type: http-basic\n  name: OAuth Token Endpoint Basic Authentication\n  evidence: The endpoint uses **Basic Authentication:**\n  location: header\n  header: Authorization\n  token_url: https://sandbox-identityserver.midencards.io/connect/token\n  how_to_obtain: Register,\
  \ login, and fetch your client ID and client secret from the developer page in the dashboard; then Base64‑encode \"client_id:client_secret\"\n    and send it in the Authorization header when POSTing to the token endpoint.\n- type: http-bearer\n  name: Bearer Access Token\n  evidence: 'Once you have the access_token, include it as a Bearer token in the Authorization header of every subsequent API request:Authorization:\n    Bearer <access_token>'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a short‑lived access token by exchanging the client ID and client secret at the token endpoint (see the Basic Authentication\n    scheme).\ndocs: https://docs.miden.co/authentication/get-access-token.md\n"
source_yaml_url: https://artifacts.apis.io/miden/authentication/miden-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Fintech
- Africa
- Enterprise
---

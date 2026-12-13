---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Stellify supports two authentication capabilities: Laravel Sanctum simple bearer tokens and Laravel Passport full OAuth2 server.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Stellify Software Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stellify Software Ltd declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Stellify Software Ltd
provider_slug: stellisoft-com
scheme_count: 2
schemes:
- evidence: 'Requests carry it as Authorization: Bearer … .'
  header: Authorization
  how_to_obtain: Call $user->createToken('name') in your code; the plain‑text token is shown once and returned to the caller.
  location: header
  name: Sanctum
  type: http-bearer
- evidence: Third parties exchange credentials at a token endpoint for short‑lived access tokens (with refresh tokens).
  how_to_obtain: Create a client via \Laravel\Passport\ClientRepository (client_credentials or password grant) and capture the client_id and client_secret; then POST to the token endpoint with appropriate grant_type.
  name: Passport
  token_url: https://stellisoft.com/oauth/{projectId}/token
  type: oauth2
slug: stellisoft-com-authentication
source_filename: stellisoft-com-authentication.yml
source_heading: Authentication Profile
source_url: https://stellisoft.com/stellify/documentation/api-authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://stellisoft.com/stellify/documentation/api-authentication\nsources:\n- https://stellisoft.com/stellify/documentation/api-authentication\n- https://stellisoft.com/stellify/api/authentication\n- https://stellisoft.com/stellify/documentation/getting-started\ndescription: 'Stellify supports two authentication capabilities: Laravel Sanctum simple bearer tokens and Laravel Passport full OAuth2 server.'\nschemes:\n- type: http-bearer\n  name: Sanctum\n  evidence: 'Requests carry it as Authorization: Bearer … .'\n  location: header\n  header: Authorization\n  how_to_obtain: Call $user->createToken('name') in your code; the plain‑text token is shown once and returned to the caller.\n- type: oauth2\n  name: Passport\n  evidence: Third parties exchange credentials at a token endpoint for short‑lived access tokens (with refresh tokens).\n  token_url: https://stellisoft.com/oauth/{projectId}/token\n\
  \  how_to_obtain: Create a client via \\Laravel\\Passport\\ClientRepository (client_credentials or password grant) and capture the client_id and client_secret;\n    then POST to the token endpoint with appropriate grant_type.\ndocs: https://stellisoft.com/stellify/documentation/api-authentication\n"
source_yaml_url: https://artifacts.apis.io/stellisoft-com/authentication/stellisoft-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Platform
- Developer Tools
- Documentation
---

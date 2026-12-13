---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simsolid-openapi-generated.yml
  format: yaml
  label: Simcenter Simsolid API
  slug: simsolid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simsolid/openapi/_ae-authored/simsolid-openapi-generated.yml
auth_types: []
description: Authentication methods for the listed Siemens APIs
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Simcenter Simsolid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simcenter Simsolid declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Simcenter Simsolid
provider_slug: simsolid
scheme_count: 5
schemes:
- evidence: 'When you try to access Polarion''s REST API you must provide a Polarion Personal Access Token in the Authorization header of each request.

    `Authorization: Bearer {personal_access_token}`'
  header: Authorization
  how_to_obtain: Generated/renewed by logging into Polarion (see Polarion UI for token management).
  location: header
  name: Polarion Personal Access Token (PAT)
  type: http-bearer
- evidence: To authenticate through the Polarion REST API, you can use the `X-Polarion-Rest-Token` header, which is bound to the authenticated session and follows the same lifecycle.
  header: X-Polarion-REST-Token
  how_to_obtain: Obtained from the `top.getRestApiToken()` JavaScript function while in an active Polarion UI session.
  location: header
  name: Polarion X-Polarion-REST-Token
  type: other
- evidence: Requests to Senseye's APIs should include an access token in the `Authorization` header prefixed with `Bearer`.
  header: Authorization
  how_to_obtain: POST to the token endpoint with grant_type=password, username and password (Resource Owner Password Credentials flow).
  location: header
  name: Senseye User Token
  token_url: https://api.senseye.io/oauth/token
  type: http-bearer
- evidence: Both types of token can be used, however it is recommended to use machine tokens for integration purposes (machine-machine interfaces).
  header: Authorization
  how_to_obtain: Issued by Senseye support upon request via support ticket or email.
  location: header
  name: Senseye Machine Token
  type: http-bearer
- evidence: Authentication is handled using OAuth 2.0 Client Credentials Grant.
  header: Authorization
  how_to_obtain: POST JSON to the token URL with audience, grant_type=client_credentials, client_id and client_secret.
  location: header
  name: Siesmart Client Credentials
  token_url: https://sfs-q-001.siemens-sfs.auth0app.com/oauth/token
  type: oauth2
slug: simsolid-authentication
source_filename: simsolid-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.siemens.com/polarion/2512/authentication.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.siemens.com/polarion/2512/authentication.md\nsources:\n- https://developer.siemens.com/polarion/2512/authentication.md\n- https://developer.siemens.com/polarion/latest/authentication.md\n- https://developer.siemens.com/senseye/introduction/authentication.md\n- https://developer.siemens.com/siesmart/reference/api-authentication.md\ndescription: Authentication methods for the listed Siemens APIs\nschemes:\n- type: http-bearer\n  name: Polarion Personal Access Token (PAT)\n  evidence: 'When you try to access Polarion''s REST API you must provide a Polarion Personal Access Token in the Authorization header of each\n    request.\n\n    `Authorization: Bearer {personal_access_token}`'\n  location: header\n  header: Authorization\n  how_to_obtain: Generated/renewed by logging into Polarion (see Polarion UI for token management).\n- type: other\n  name: Polarion X-Polarion-REST-Token\n\
  \  evidence: To authenticate through the Polarion REST API, you can use the `X-Polarion-Rest-Token` header, which is bound to the authenticated\n    session and follows the same lifecycle.\n  location: header\n  header: X-Polarion-REST-Token\n  how_to_obtain: Obtained from the `top.getRestApiToken()` JavaScript function while in an active Polarion UI session.\n- type: http-bearer\n  name: Senseye User Token\n  evidence: Requests to Senseye's APIs should include an access token in the `Authorization` header prefixed with `Bearer`.\n  location: header\n  header: Authorization\n  token_url: https://api.senseye.io/oauth/token\n  how_to_obtain: POST to the token endpoint with grant_type=password, username and password (Resource Owner Password Credentials flow).\n- type: http-bearer\n  name: Senseye Machine Token\n  evidence: Both types of token can be used, however it is recommended to use machine tokens for integration purposes (machine-machine interfaces).\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Issued by Senseye support upon request via support ticket or email.\n- type: oauth2\n  name: Siesmart Client Credentials\n  evidence: Authentication is handled using OAuth 2.0 Client Credentials Grant.\n  location: header\n  header: Authorization\n  token_url: https://sfs-q-001.siemens-sfs.auth0app.com/oauth/token\n  how_to_obtain: POST JSON to the token URL with audience, grant_type=client_credentials, client_id and client_secret.\ndocs: https://developer.siemens.com/polarion/2512/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/simsolid/authentication/simsolid-authentication.yml
summary_line: 5 schemes
tags:
- Simulation
- Structural-Analysis
- CAD integration
- mechanical simulation
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rxvantage-openapi-generated.yml
  format: yaml
  label: RxVantage API
  slug: rxvantage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rxvantage/openapi/_ae-authored/rxvantage-openapi-generated.yml
auth_types: []
description: Authentication schemes as described in RxVantage documentation
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: RxVantage Authentication
name_suffix: Authentication
oauth_flows: []
overview: RxVantage declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: RxVantage
provider_slug: rxvantage
scheme_count: 4
schemes:
- evidence: Once you have an RxVantage user JWT token, you will use that as a Bearer token in subsequent API request. The Bearer token should be placed in the header as an Authorization.
  header: Authorization
  how_to_obtain: Obtain the RxVantage user JWT token by completing the External User Login flow (steps 1‑5) and then use it as a Bearer token.
  location: header
  name: User JWT Bearer
  type: http-bearer
- evidence: Once you have an authorization token, you will use that as a BearToken on subsequent API requests. The Bearer token should be placed in the header as an Authorization header.
  header: Authorization
  how_to_obtain: Request a machine JWT token by sending your client ID, client secret and appKey to the Machine Authentication Endpoint.
  location: header
  name: Machine JWT Bearer
  type: http-bearer
- evidence: 'Step 3 : Call RxVantage External Login Endpoint and send the JWT constructed in Step 2 above.'
  how_to_obtain: Construct and sign a user JWT token using a pre‑agreed signing secret, then send it to the External Login Endpoint.
  name: External User JWT (initial login)
  type: jwt
- evidence: 'Step 2A : Request and authorization token using the Machine Authentication Endpoint . This endpoint will require you to enter your client ID, client secret and appKey.'
  how_to_obtain: Send client ID, client secret and appKey to the Machine Authentication Endpoint to receive a machine JWT token.
  name: Machine JWT (initial request)
  type: jwt
slug: rxvantage-authentication
source_filename: rxvantage-authentication.yml
source_heading: Authentication Profile
source_url: https://rxvantage-docs.netlify.app/docs/authentication/external-user-login
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rxvantage-docs.netlify.app/docs/authentication/external-user-login\nsources:\n- https://rxvantage-docs.netlify.app/docs/authentication/external-user-login\n- https://rxvantage-docs.netlify.app/docs/authentication/machine\n- https://rxvantage-docs.netlify.app/docs/authentication/summary\n- https://rxvantage-docs.netlify.app/docs/authentication/user\ndescription: Authentication schemes as described in RxVantage documentation\nschemes:\n- type: http-bearer\n  name: User JWT Bearer\n  evidence: Once you have an RxVantage user JWT token, you will use that as a Bearer token in subsequent API request. The Bearer token should\n    be placed in the header as an Authorization.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the RxVantage user JWT token by completing the External User Login flow (steps 1‑5) and then use it as a Bearer token.\n- type: http-bearer\n\
  \  name: Machine JWT Bearer\n  evidence: Once you have an authorization token, you will use that as a BearToken on subsequent API requests. The Bearer token should be placed\n    in the header as an Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Request a machine JWT token by sending your client ID, client secret and appKey to the Machine Authentication Endpoint.\n- type: jwt\n  name: External User JWT (initial login)\n  evidence: 'Step 3 : Call RxVantage External Login Endpoint and send the JWT constructed in Step 2 above.'\n  how_to_obtain: Construct and sign a user JWT token using a pre‑agreed signing secret, then send it to the External Login Endpoint.\n- type: jwt\n  name: Machine JWT (initial request)\n  evidence: 'Step 2A : Request and authorization token using the Machine Authentication Endpoint . This endpoint will require you to enter your\n    client ID, client secret and appKey.'\n  how_to_obtain: Send client ID, client secret and appKey\
  \ to the Machine Authentication Endpoint to receive a machine JWT token.\ndocs: https://rxvantage-docs.netlify.app/docs/authentication/external-user-login\n"
source_yaml_url: https://artifacts.apis.io/rxvantage/authentication/rxvantage-authentication.yml
summary_line: 4 schemes
tags:
- Healthcare
- Education
- Virtual Meetings
- Life Sciences
- Platform
---

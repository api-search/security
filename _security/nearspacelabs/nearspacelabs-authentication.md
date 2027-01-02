---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nearspacelabs-tile-openapi.json
  format: json
  label: Tile Server API
  slug: tile-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearspacelabs/openapi/nearspacelabs-tile-openapi.json
auth_types: []
description: 'Near Space Labs uses two authentication mechanisms: OAuth 2.0 client‑credentials flow returning a Bearer token, and a long‑lived static API key passed as a query parameter.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nearspacelabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nearspacelabs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nearspacelabs
provider_slug: nearspacelabs
scheme_count: 1
schemes:
- evidence: Authentication is required for all endpoints and is implemented using OAuth 2.0 with the Client Credentials flow.
  flows:
  - client_credentials
  how_to_obtain: 'Call POST /oauth/token with your NSL client id + secret (client_id, client_secret, audience, grant_type=client_credentials). The response contains an access_token which must be sent as `Authorization: Bearer <access_token>` on every downstream request.'
  name: OAuth 2.0 Client Credentials
  token_url: https://api.nearspacelabs.net/oauth/token
  type: oauth2
slug: nearspacelabs-authentication
source_filename: nearspacelabs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.nearspacelabs.com:443/api/oauth/
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.nearspacelabs.com:443/api/oauth/\nsources:\n- https://docs.nearspacelabs.com:443/api/oauth/\n- https://docs.nearspacelabs.com:443/api/oauth/\n- https://docs.nearspacelabs.com:443/authentication/\n- https://docs.nearspacelabs.com:443/authentication/\ndescription: 'Near Space Labs uses two authentication mechanisms: OAuth 2.0 client‑credentials flow returning a Bearer token, and a long‑lived\n  static API key passed as a query parameter.'\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: Authentication is required for all endpoints and is implemented using OAuth 2.0 with the Client Credentials flow.\n  flows:\n  - client_credentials\n  token_url: https://api.nearspacelabs.net/oauth/token\n  how_to_obtain: 'Call POST /oauth/token with your NSL client id + secret (client_id, client_secret, audience, grant_type=client_credentials).\n    The response\
  \ contains an access_token which must be sent as `Authorization: Bearer <access_token>` on every downstream request.'\ndocs: https://docs.nearspacelabs.com:443/api/oauth/\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/nearspacelabs/authentication/nearspacelabs-authentication.yml
summary_line: 1 scheme
tags:
- Geospatial
- Earth Observation
- Imaging
- Data Services
---

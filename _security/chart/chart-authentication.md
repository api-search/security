---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chart-openapi-generated.yml
  format: yaml
  label: Chart API
  slug: chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chart/openapi/_ae-authored/chart-openapi-generated.yml
auth_types: []
description: Authentication methods for Chart API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Chart Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chart declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Chart
provider_slug: chart
scheme_count: 3
schemes:
- evidence: Exchange the authorization code for an access token.
  flows:
  - authorization_code
  how_to_obtain: client_id and client_secret from Chart developer dashboard
  name: Chart OAuth
  token_url: https://api.trychart.com/auth/token
  type: oauth2
- evidence: Please use your access_token returned from the /auth/token endpoint.
  how_to_obtain: access_token returned from /auth/token endpoint
  name: bearerAuth
  type: http-bearer
- evidence: Please use base64 encoded client_id:client_secret.
  how_to_obtain: base64 encoded client_id:client_secret
  name: clientAuth
  type: http-bearer
slug: chart-authentication
source_filename: chart-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.trychart.com/implementation/connect/retrieve-access-token.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.trychart.com/implementation/connect/retrieve-access-token.md\nsources:\n- https://developer.trychart.com/implementation/connect/retrieve-access-token.md\n- https://developer.trychart.com/implementation/secure/store.md\n- https://developer.trychart.com/api-reference/management/token.md\n- https://developer.trychart.com/api-reference/management/access_token.md\ndescription: Authentication methods for Chart API\nschemes:\n- type: oauth2\n  name: Chart OAuth\n  evidence: Exchange the authorization code for an access token.\n  flows:\n  - authorization_code\n  token_url: https://api.trychart.com/auth/token\n  how_to_obtain: client_id and client_secret from Chart developer dashboard\n- type: http-bearer\n  name: bearerAuth\n  evidence: Please use your access_token returned from the /auth/token endpoint.\n  how_to_obtain: access_token returned from /auth/token endpoint\n\
  - type: http-bearer\n  name: clientAuth\n  evidence: Please use base64 encoded client_id:client_secret.\n  how_to_obtain: base64 encoded client_id:client_secret\ndocs: https://developer.trychart.com/implementation/connect/retrieve-access-token.md\n"
source_yaml_url: https://artifacts.apis.io/chart/authentication/chart-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Fintech
- Tax Data
- Real-Time
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: airsign-com-au-api-docs-openapi.json
  format: json
  label: AirSign API Api-docs API
  slug: airsign-api-api-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airsign-com-au/openapi/_original/airsign-com-au-api-docs-openapi.json
auth_types: []
description: Authentication schemes published on AirSign API documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AirSign Authentication
name_suffix: Authentication
oauth_flows: []
overview: AirSign declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AirSign
provider_slug: airsign-com-au
scheme_count: 1
schemes:
- evidence: Authenticate with the AirSign API using OAuth 2.0 Client Credentials flow.
  flows:
  - client_credentials
  how_to_obtain: 'Send a POST request to the token endpoint with Content-Type: application/x-www-form-urlencoded, Authorization: Basic {base64(client_id:client_secret)}, grant_type=client_credentials and scope=api:all. The response contains a Bearer access token to be used in API calls.'
  name: OAuth 2.0 Client Credentials
  scopes:
  - api:all
  token_url: https://api.airsign.com.au/oidc/token
  type: oauth2
slug: airsign-com-au-authentication
source_filename: airsign-com-au-authentication.yml
source_heading: Authentication Profile
source_url: https://airsign.com.au/api-docs/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://airsign.com.au/api-docs/authentication\nsources:\n- https://airsign.com.au/api-docs/authentication\n- https://airsign.com.au/guides/first-signing-session\n- https://airsign.com.au/guides/overview\ndescription: Authentication schemes published on AirSign API documentation\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: Authenticate with the AirSign API using OAuth 2.0 Client Credentials flow.\n  flows:\n  - client_credentials\n  token_url: https://api.airsign.com.au/oidc/token\n  scopes:\n  - api:all\n  how_to_obtain: 'Send a POST request to the token endpoint with Content-Type: application/x-www-form-urlencoded, Authorization: Basic {base64(client_id:client_secret)},\n    grant_type=client_credentials and scope=api:all. The response contains a Bearer access token to be used in API calls.'\ndocs: https://airsign.com.au/api-docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/airsign-com-au/authentication/airsign-com-au-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Signature
- Digital Signature
- Australia
---

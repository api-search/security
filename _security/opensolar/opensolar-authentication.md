---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opensolar-openapi-generated.yml
  format: yaml
  label: Opensolar API
  slug: opensolar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensolar/openapi/_ae-authored/opensolar-openapi-generated.yml
auth_types: []
description: All OpenSolar API requests require an OpenSolar API bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Opensolar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opensolar declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Opensolar
provider_slug: opensolar
scheme_count: 1
schemes:
- evidence: 'All OpenSolar API requests require an OpenSolar API bearer token . Send it in the request header: Authorization: Bearer <your_token>'
  header: Authorization
  how_to_obtain: Obtain a token via the API endpoint POST https://api.opensolar.com/api-token-auth/ with username and password (or other methods described).
  location: header
  name: Bearer token
  type: http-bearer
slug: opensolar-authentication
source_filename: opensolar-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.opensolar.com/mcp/authentication/
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.opensolar.com/mcp/authentication/\nsources:\n- https://developers.opensolar.com/mcp/authentication/\n- https://developers.opensolar.com/api/getting-bearer-tokens/\n- https://developers.opensolar.com/api/using-bearer-tokens/\ndescription: All OpenSolar API requests require an OpenSolar API bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'All OpenSolar API requests require an OpenSolar API bearer token . Send it in the request header: Authorization: Bearer <your_token>'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a token via the API endpoint POST https://api.opensolar.com/api-token-auth/ with username and password (or other methods\n    described).\nnote: No OAuth2, apiKey, http-basic, or other authentication types are documented on the provided pages.\ndocs: https://developers.opensolar.com/mcp/authentication/\n"
source_yaml_url: https://artifacts.apis.io/opensolar/authentication/opensolar-authentication.yml
summary_line: 1 scheme
tags:
- Solar Design
- Project Management
- Finance Integration
- Marketplace
- Supplier Services
- CRM
---

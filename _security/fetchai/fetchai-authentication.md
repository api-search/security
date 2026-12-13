---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fetchai-hosting-v1-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v1 API
  slug: fetchai-hosting-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v1-api-openapi.yml
- filename: fetchai-hosting-v2-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v2 API
  slug: fetchai-hosting-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v2-api-openapi.yml
- filename: fetchai-internal-api-openapi.yml
  format: yaml
  label: Fetchai Internal API
  slug: fetchai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-internal-api-openapi.yml
- filename: fetchai-search-api-openapi.yml
  format: yaml
  label: Fetchai Search API
  slug: fetchai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-search-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Fetchai Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Fetchai secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Fetchai
provider_slug: fetchai
scheme_count: 1
schemes:
- flows:
  - flow: authorizationCode
    scopes: 0
    tokenUrl: token
  name: FaunaAuthorizationScheme
  sources:
  - openapi/hosting_openapi.json
  type: oauth2
slug: fetchai-authentication
source_filename: fetchai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/hosting_openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: FaunaAuthorizationScheme\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    tokenUrl: token\n    scopes: 0\n  sources:\n  - openapi/hosting_openapi.json\n"
source_yaml_url: https://artifacts.apis.io/fetchai/authentication/fetchai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Blockchain
- Decentralized
- Autonomous Agents
---

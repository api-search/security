---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xipdrive-api-openapi.yml
  format: yaml
  label: XipDrive API
  slug: xipdrive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xipdrive-api/openapi/xipdrive-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: XipDrive Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: XipDrive secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: XipDrive
provider_slug: xipdrive-api
scheme_count: 2
schemes:
- name: apiKey
  scheme: bearer
  sources:
  - openapi/xipdrive-api-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://backend.xipdrive.com/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://backend.xipdrive.com/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/xipdrive-api-openapi.yml
  type: oauth2
slug: xipdrive-api-authentication
source_filename: xipdrive-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/xipdrive-api-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/xipdrive-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://backend.xipdrive.com/auth/oauth2/authorize\n    tokenUrl: https://backend.xipdrive.com/auth/oauth2/token\n    scopes: 2\n  sources:\n  - openapi/xipdrive-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/xipdrive-api/authentication/xipdrive-api-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- File
- File Storage
- IPFS
- Audit
- MCP
---

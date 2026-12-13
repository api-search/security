---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Sourcey Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- implicit
overview: Sourcey secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and implicit flow(s).
provider_name: Sourcey
provider_slug: sourcey-com
scheme_count: 3
schemes:
- description: 'API key authentication. Include your API key in the `X-API-Key` header.


    This is an example scheme. Supply credentials from your own service when adapting this contract.'
  in: header
  name: api_key
  parameter: X-API-Key
  sources:
  - openapi/sourcey-com-openapi.json
  type: apiKey
- description: OAuth2 authentication for full API access
  flows:
  - authorizationUrl: https://cheese.example.com/oauth/authorize
    flow: implicit
    scopes: 4
  - authorizationUrl: https://cheese.example.com/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://cheese.example.com/oauth/token
  name: cheesy_oauth
  sources:
  - openapi/sourcey-com-openapi.json
  type: oauth2
- bearerFormat: JWT
  description: JWT token obtained from the `/customer/login` endpoint
  name: bearer_auth
  scheme: bearer
  sources:
  - openapi/sourcey-com-openapi.json
  type: http
slug: sourcey-com-authentication
source_filename: sourcey-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sourcey-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - implicit\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: |-\n    API key authentication. Include your API key in the `X-API-Key` header.\n\n    This is an example scheme. Supply credentials from your own service when adapting this contract.\n  sources:\n  - openapi/sourcey-com-openapi.json\n- name: cheesy_oauth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://cheese.example.com/oauth/authorize\n    scopes: 4\n  - flow: authorizationCode\n    authorizationUrl: https://cheese.example.com/oauth/authorize\n    tokenUrl: https://cheese.example.com/oauth/token\n    scopes: 4\n  description: OAuth2 authentication for full API access\n  sources:\n  - openapi/sourcey-com-openapi.json\n- name: bearer_auth\n\
  \  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT token obtained from the `/customer/login` endpoint\n  sources:\n  - openapi/sourcey-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sourcey-com/authentication/sourcey-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Documentation
- Open Source
- Developer Tools
- Software Engineering
- API Management
---

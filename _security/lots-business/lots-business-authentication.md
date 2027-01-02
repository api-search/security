---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lots-business-openapi.yml
  format: yaml
  label: LotsBusiness API
  slug: lots-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-business/openapi/lots-business-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: LotsBusiness Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: LotsBusiness secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: LotsBusiness
provider_slug: lots-business
scheme_count: 3
schemes:
- description: An API key from https://www.lotstech.com/api, or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/lots-business-openapi.yml
  type: http
- description: An API key from https://www.lotstech.com/api.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/lots-business-openapi.yml
  type: apiKey
- description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.lots.business/api/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://api.lots.business/api/oauth/token
  name: oauth2
  sources:
  - openapi/lots-business-openapi.yml
  type: oauth2
slug: lots-business-authentication
source_filename: lots-business-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/lots-business-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from https://www.lotstech.com/api, or an OAuth access token.\n  sources:\n  - openapi/lots-business-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: An API key from https://www.lotstech.com/api.\n  sources:\n  - openapi/lots-business-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.lots.business/api/oauth/authorize\n    tokenUrl: https://api.lots.business/api/oauth/token\n    scopes: 6\n  description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'\n  sources:\n  - openapi/lots-business-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/lots-business/authentication/lots-business-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Business
- Websites
- Artificial Intelligence
- Email
- Branding
---

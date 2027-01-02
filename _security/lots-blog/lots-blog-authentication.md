---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lots-blog-lots-blog-api-openapi.yml
  format: yaml
  label: LotsBlog Lots.Blog API
  slug: lots-blog-lots-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-blog/openapi/lots-blog-lots-blog-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: LotsBlog Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: LotsBlog secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: LotsBlog
provider_slug: lots-blog
scheme_count: 3
schemes:
- description: An API key from https://www.lotstech.com/api, or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/lots-blog-lots-blog-api-openapi.yml
  type: http
- description: An API key from https://www.lotstech.com/api.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/lots-blog-lots-blog-api-openapi.yml
  type: apiKey
- description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.lots.blog/api/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://api.lots.blog/api/oauth/token
  name: oauth2
  sources:
  - openapi/lots-blog-lots-blog-api-openapi.yml
  type: oauth2
slug: lots-blog-authentication
source_filename: lots-blog-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/lots-blog-lots-blog-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from https://www.lotstech.com/api, or an OAuth access token.\n  sources:\n  - openapi/lots-blog-lots-blog-api-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: An API key from https://www.lotstech.com/api.\n  sources:\n  - openapi/lots-blog-lots-blog-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.lots.blog/api/oauth/authorize\n    tokenUrl: https://api.lots.blog/api/oauth/token\n    scopes: 6\n  description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'\n  sources:\n  - openapi/lots-blog-lots-blog-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/lots-blog/authentication/lots-blog-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Blogging
- Content Creation
- Automation
---

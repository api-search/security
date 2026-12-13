---
anonymous_access: false
api_key_in: []
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Posy Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Posy secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Posy
provider_slug: posy-page
scheme_count: 2
schemes:
- description: A "posy_…" API key from the dashboard
  name: bearer
  scheme: bearer
  sources:
  - openapi/posy-page-openapi.json
  type: http
- flows:
  - authorizationUrl: https://posy.page/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://posy.page/api/auth/oauth2/token
  name: oauth
  sources:
  - openapi/posy-page-openapi.json
  type: oauth2
slug: posy-page-authentication
source_filename: posy-page-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/posy-page-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A \"posy_…\" API key from the dashboard\n  sources:\n  - openapi/posy-page-openapi.json\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://posy.page/api/auth/oauth2/authorize\n    tokenUrl: https://posy.page/api/auth/oauth2/token\n    scopes: 1\n  sources:\n  - openapi/posy-page-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/posy-page/authentication/posy-page-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Link-in-bio
- Software-as-a-Service
- Personalization
- Artificial Intelligence
- Free Tier
---

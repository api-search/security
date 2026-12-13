---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: TvojeLajky.cz Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: TvojeLajky.cz secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: TvojeLajky.cz
provider_slug: tvojelajky-cz
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://tvojelajky.cz/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://tvojelajky.cz/oauth/token
  name: OAuth
  sources:
  - openapi/tvojelajky-cz-openapi.yml
  type: oauth2
- in: header
  name: OrderToken
  parameter: X-Order-Token
  sources:
  - openapi/tvojelajky-cz-openapi.yml
  type: apiKey
slug: tvojelajky-cz-authentication
source_filename: tvojelajky-cz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tvojelajky-cz-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: OAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://tvojelajky.cz/oauth/authorize\n    tokenUrl: https://tvojelajky.cz/oauth/token\n    scopes: 4\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n- name: OrderToken\n  type: apiKey\n  in: header\n  parameter: X-Order-Token\n  sources:\n  - openapi/tvojelajky-cz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tvojelajky-cz/authentication/tvojelajky-cz-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Instagram
- TikTok
- Followers
---

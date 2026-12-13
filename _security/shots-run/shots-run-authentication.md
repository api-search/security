---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Shots Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Shots secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Shots
provider_slug: shots-run
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://shots.run/connect
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://shots.run/api/oauth2/token
  name: oauth2
  sources:
  - openapi/shots-run-openapi.json
  type: oauth2
slug: shots-run-authentication
source_filename: shots-run-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shots-run-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://shots.run/connect\n    tokenUrl: https://shots.run/api/oauth2/token\n    scopes: 1\n  sources:\n  - openapi/shots-run-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shots-run/authentication/shots-run-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Artificial Intelligence
- App Store
- Screenshot Generator
- Localization
- MCP
---

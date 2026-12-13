---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prizmad-com-avatars-api-openapi.yml
  format: yaml
  label: Prizmad Avatars API
  slug: prizmad-com-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-avatars-api-openapi.yml
- filename: prizmad-com-templates-api-openapi.yml
  format: yaml
  label: Prizmad Templates API
  slug: prizmad-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-templates-api-openapi.yml
- filename: prizmad-com-upload-api-openapi.yml
  format: yaml
  label: Prizmad Upload API
  slug: prizmad-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-upload-api-openapi.yml
- filename: prizmad-com-videos-api-openapi.yml
  format: yaml
  label: Prizmad Videos API
  slug: prizmad-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-videos-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Prizmad Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Prizmad secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Prizmad
provider_slug: prizmad-com
scheme_count: 2
schemes:
- description: Prizmad API key or OAuth 2.0 access token from POST /oauth/token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/prizmad-com-openapi.json
  type: http
- description: OAuth 2.0 client_credentials flow. Use your API key as client_secret.
  flows:
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://prizmad.com/oauth/token
  name: oauth2
  sources:
  - openapi/prizmad-com-openapi.json
  type: oauth2
slug: prizmad-com-authentication
source_filename: prizmad-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prizmad-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Prizmad API key or OAuth 2.0 access token from POST /oauth/token\n  sources:\n  - openapi/prizmad-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://prizmad.com/oauth/token\n    scopes: 2\n  description: OAuth 2.0 client_credentials flow. Use your API key as client_secret.\n  sources:\n  - openapi/prizmad-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prizmad-com/authentication/prizmad-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- Video Ads
- E-Commerce
- Marketing
- Automation
---

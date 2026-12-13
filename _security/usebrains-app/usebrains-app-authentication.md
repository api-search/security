---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: usebrains-app-auth-api-openapi.yml
  format: yaml
  label: Brains Auth API
  slug: usebrains-app-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-auth-api-openapi.yml
- filename: usebrains-app-discovery-api-openapi.yml
  format: yaml
  label: Brains Discovery API
  slug: usebrains-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-discovery-api-openapi.yml
- filename: usebrains-app-health-api-openapi.yml
  format: yaml
  label: Brains Health API
  slug: usebrains-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-health-api-openapi.yml
- filename: usebrains-app-session-api-openapi.yml
  format: yaml
  label: Brains Session API
  slug: usebrains-app-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-session-api-openapi.yml
- filename: usebrains-app-tools-api-openapi.yml
  format: yaml
  label: Brains Tools API
  slug: usebrains-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-tools-api-openapi.yml
- filename: usebrains-app-wiki-api-openapi.yml
  format: yaml
  label: Brains Wiki API
  slug: usebrains-app-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebrains-app/openapi/usebrains-app-wiki-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Brains Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Brains secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Brains
provider_slug: usebrains-app
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://lets.usebrains.app/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://lets.usebrains.app/oauth/token
  name: OAuth2
  sources:
  - openapi/usebrains-app-openapi.json
  type: oauth2
- in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/usebrains-app-openapi.json
  type: apiKey
slug: usebrains-app-authentication
source_filename: usebrains-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usebrains-app-openapi.json\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://lets.usebrains.app/oauth/authorize\n    tokenUrl: https://lets.usebrains.app/oauth/token\n    scopes: 2\n  sources:\n  - openapi/usebrains-app-openapi.json\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  sources:\n  - openapi/usebrains-app-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/usebrains-app/authentication/usebrains-app-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- AI Assistant
- Project Memory
- Data Export
---

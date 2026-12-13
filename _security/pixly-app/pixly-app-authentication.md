---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pixly-app-account-api-openapi.yml
  format: yaml
  label: Pixly Account API
  slug: pixly-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-account-api-openapi.yml
- filename: pixly-app-jobs-api-openapi.yml
  format: yaml
  label: Pixly Jobs API
  slug: pixly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-jobs-api-openapi.yml
- filename: pixly-app-tools-api-openapi.yml
  format: yaml
  label: Pixly Tools API
  slug: pixly-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-tools-api-openapi.yml
- filename: pixly-app-uploads-api-openapi.yml
  format: yaml
  label: Pixly Uploads API
  slug: pixly-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pixly-app/openapi/pixly-app-uploads-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Pixly Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Pixly secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Pixly
provider_slug: pixly-app
scheme_count: 2
schemes:
- description: An API key (pixly_sk_…) created at https://pixly.app/app/settings.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/pixly-app-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE; public clients, dynamic registration or Client ID Metadata Documents.
  flows:
  - authorizationUrl: https://pixly.app/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://pixly.app/api/oauth/token
  name: oauth
  sources:
  - openapi/pixly-app-openapi.yml
  type: oauth2
slug: pixly-app-authentication
source_filename: pixly-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pixly-app-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key (pixly_sk_…) created at https://pixly.app/app/settings.\n  sources:\n  - openapi/pixly-app-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://pixly.app/oauth/authorize\n    tokenUrl: https://pixly.app/api/oauth/token\n    scopes: 1\n  description: OAuth 2.1 with PKCE; public clients, dynamic registration or Client ID Metadata\n    Documents.\n  sources:\n  - openapi/pixly-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/pixly-app/authentication/pixly-app-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Virtual Staging
- Real Estate
- AI Design
- Floor Plan Software
- Video Tours
- Property Lines
- Real Estate Marketing
---

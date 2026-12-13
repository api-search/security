---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apis-guru-apis-api-openapi.yml
  format: yaml
  label: APIs.guru APIs API
  slug: apis-guru-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-apis-api-openapi.yml
- filename: apis-guru-documents-api-openapi.yml
  format: yaml
  label: APIs.guru Documents API
  slug: apis-guru-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apis-guru/openapi/apis-guru-documents-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: APIs.guru Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- implicit
overview: APIs.guru secures its APIs with oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and implicit flow(s).
provider_name: APIs.guru
provider_slug: apis-guru
scheme_count: 2
schemes:
- description: Oauth 2.0 implicit authentication
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: implicit
    scopes: 5
  name: Oauth2
  sources:
  - openapi/apis-guru-documents-api-openapi.yml
  type: oauth2
- description: Oauth 2.0 authorizationCode authentication
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://accounts.google.com/o/oauth2/token
  name: Oauth2c
  sources:
  - openapi/apis-guru-documents-api-openapi.yml
  type: oauth2
slug: apis-guru-authentication
source_filename: apis-guru-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/apis-guru-documents-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - implicit\nschemes:\n- name: Oauth2\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    scopes: 5\n  description: Oauth 2.0 implicit authentication\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n- name: Oauth2c\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://accounts.google.com/o/oauth2/token\n    scopes: 5\n  description: Oauth 2.0 authorizationCode authentication\n  sources:\n  - openapi/apis-guru-documents-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/apis-guru/authentication/apis-guru-authentication.yml
summary_line: oauth2 · 2 schemes
tags:
- API Catalog
- API Directory
- API Discovery
- Community
- GraphQL
- Open Source
- OpenAPI
---

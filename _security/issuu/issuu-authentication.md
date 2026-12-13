---
anonymous_access: false
api_key_in: []
api_specs:
- filename: issuu-drafts-api-openapi.yml
  format: yaml
  label: Issuu Drafts API
  slug: issuu-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-drafts-api-openapi.yml
- filename: issuu-oauth-api-openapi.yml
  format: yaml
  label: Issuu OAuth API
  slug: issuu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-oauth-api-openapi.yml
- filename: issuu-publications-api-openapi.yml
  format: yaml
  label: Issuu Publications API
  slug: issuu-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-publications-api-openapi.yml
- filename: issuu-stacks-api-openapi.yml
  format: yaml
  label: Issuu Stacks API
  slug: issuu-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-stacks-api-openapi.yml
- filename: issuu-statistics-api-openapi.yml
  format: yaml
  label: Issuu Statistics API
  slug: issuu-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-statistics-api-openapi.yml
- filename: issuu-user-api-openapi.yml
  format: yaml
  label: Issuu User API
  slug: issuu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/issuu/openapi/issuu-user-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Issuu Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Issuu secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Issuu
provider_slug: issuu
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://oauth.issuu.com/oauth2/auth
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://oauth.issuu.com/oauth2/token
  name: oauth2
  sources:
  - openapi/issuu-openapi.json
  - openapi/issuu-openapi.yml
  type: oauth2
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/issuu-openapi.json
  - openapi/issuu-openapi.yml
  type: http
slug: issuu-authentication
source_filename: issuu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/issuu-openapi.json, openapi/issuu-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://oauth.issuu.com/oauth2/auth\n    tokenUrl: https://oauth.issuu.com/oauth2/token\n    scopes: 4\n  sources:\n  - openapi/issuu-openapi.json\n  - openapi/issuu-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/issuu-openapi.json\n  - openapi/issuu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/issuu/authentication/issuu-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Publishing
- Digital Media
- Content Creation
- Marketing
- Education
- Company
---

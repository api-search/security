---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: senior-sign-communities-api-openapi.yml
  format: yaml
  label: Senior Sign Communities API
  slug: senior-sign-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-communities-api-openapi.yml
- filename: senior-sign-companies-api-openapi.yml
  format: yaml
  label: Senior Sign Companies API
  slug: senior-sign-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-companies-api-openapi.yml
- filename: senior-sign-packets-api-openapi.yml
  format: yaml
  label: Senior Sign Packets API
  slug: senior-sign-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-packets-api-openapi.yml
- filename: senior-sign-residents-api-openapi.yml
  format: yaml
  label: Senior Sign Residents API
  slug: senior-sign-residents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-residents-api-openapi.yml
- filename: senior-sign-users-api-openapi.yml
  format: yaml
  label: Senior Sign Users API
  slug: senior-sign-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/senior-sign/openapi/senior-sign-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Senior Sign Authentication
name_suffix: Authentication
oauth_flows: []
overview: Senior Sign secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Senior Sign
provider_slug: senior-sign
scheme_count: 2
schemes:
- description: API key for authentication (e.g. Bearer <key> or ApiKey <key>)
  in: header
  name: ApiKeyAuth
  parameter: Authorization
  sources:
  - openapi/senior-sign-openapi.yml
  type: apiKey
- description: 'Listed in the docs API reference introduction ("HTTP: Basic Auth", HTTP Authorization Scheme: basic) alongside ApiKeyAuth; not declared in the served Swagger.'
  name: Basic Auth
  scheme: basic
  sources:
  - https://docs.seniorsign.com/docs/api/seniorsign-api
  type: http
slug: senior-sign-authentication
source_filename: senior-sign-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.seniorsign.com/docs/api/seniorsign-api\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: API key for authentication (e.g. Bearer <key> or ApiKey <key>)\n  sources:\n  - openapi/senior-sign-openapi.yml\n- name: Basic Auth\n  type: http\n  scheme: basic\n  description: 'Listed in the docs API reference introduction (\"HTTP: Basic Auth\", HTTP Authorization Scheme: basic) alongside ApiKeyAuth; not declared in the served Swagger.'\n  sources:\n  - https://docs.seniorsign.com/docs/api/seniorsign-api\ndocs: https://docs.seniorsign.com/docs/api/seniorsign-api\nnotes:\n- The docs Authentication Overview page (https://docs.seniorsign.com/docs/authentication/authentication-overview) is marked TODO.\n- Sandbox setup issues an app key and secret after a 2FA-gated development app and sandbox request are\
  \ approved (https://docs.seniorsign.com/docs/development-and-testing/sandbox).\n- Unauthenticated GET https://api.seniorsign.com/api/v1 returns 401 {\"success\":false,\"message\":\"Missing API key\"}.\n"
source_yaml_url: https://artifacts.apis.io/senior-sign/authentication/senior-sign-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Senior Living
- Move‑in Platform
- Integration
- Compliance
- Reporting
- Onboarding
---

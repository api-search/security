---
anonymous_access: false
api_key_in: []
api_specs:
- filename: codev-auth-api-openapi.yml
  format: yaml
  label: Codev Auth API
  slug: codev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-auth-api-openapi.yml
- filename: codev-campaigns-api-openapi.yml
  format: yaml
  label: Codev Campaigns API
  slug: codev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-campaigns-api-openapi.yml
- filename: codev-companies-api-openapi.yml
  format: yaml
  label: Codev Companies API
  slug: codev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-companies-api-openapi.yml
- filename: codev-coverage-api-openapi.yml
  format: yaml
  label: Codev Coverage API
  slug: codev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-coverage-api-openapi.yml
- filename: codev-credits-api-openapi.yml
  format: yaml
  label: Codev Credits API
  slug: codev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-credits-api-openapi.yml
- filename: codev-email-api-api-openapi.yml
  format: yaml
  label: Codev Email API
  slug: codev-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-email-api-api-openapi.yml
- filename: codev-health-api-openapi.yml
  format: yaml
  label: Codev Health API
  slug: codev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-health-api-openapi.yml
- filename: codev-instantly-api-openapi.yml
  format: yaml
  label: Codev Instantly API
  slug: codev-instantly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-instantly-api-openapi.yml
- filename: codev-leads-api-openapi.yml
  format: yaml
  label: Codev Leads API
  slug: codev-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-leads-api-openapi.yml
- filename: codev-lookups-api-openapi.yml
  format: yaml
  label: Codev Lookups API
  slug: codev-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-lookups-api-openapi.yml
- filename: codev-projects-api-openapi.yml
  format: yaml
  label: Codev Projects API
  slug: codev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-projects-api-openapi.yml
- filename: codev-users-api-openapi.yml
  format: yaml
  label: Codev Users API
  slug: codev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-users-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Codev Authentication
name_suffix: Authentication
oauth_flows:
- password
overview: Codev secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the password flow(s).
provider_name: Codev
provider_slug: codev
scheme_count: 1
schemes:
- flows:
  - flow: password
    scopes: 0
    tokenUrl: auth/login
  name: OAuth2PasswordBearer
  sources:
  - openapi/emailmarketing-openapi.json
  type: oauth2
slug: codev-authentication
source_filename: codev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/emailmarketing-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - password\nschemes:\n- name: OAuth2PasswordBearer\n  type: oauth2\n  flows:\n  - flow: password\n    tokenUrl: auth/login\n    scopes: 0\n  sources:\n  - openapi/emailmarketing-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/codev/authentication/codev-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
---

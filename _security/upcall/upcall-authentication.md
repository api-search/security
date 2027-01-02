---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: upcall-answers-api-openapi.yml
  format: yaml
  label: Upcall Answers API
  slug: upcall-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-answers-api-openapi.yml
- filename: upcall-calls-api-openapi.yml
  format: yaml
  label: Upcall Calls API
  slug: upcall-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-calls-api-openapi.yml
- filename: upcall-campaigns-api-openapi.yml
  format: yaml
  label: Upcall Campaigns API
  slug: upcall-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-campaigns-api-openapi.yml
- filename: upcall-contacts-api-openapi.yml
  format: yaml
  label: Upcall Contacts API
  slug: upcall-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-contacts-api-openapi.yml
- filename: upcall-oauthauthorizedapplications-api-openapi.yml
  format: yaml
  label: Upcall OAUTH Authorized Applications API
  slug: upcall-oauthauthorizedapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-oauthauthorizedapplications-api-openapi.yml
- filename: upcall-questions-api-openapi.yml
  format: yaml
  label: Upcall Questions API
  slug: upcall-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-questions-api-openapi.yml
- filename: upcall-webhooks-api-openapi.yml
  format: yaml
  label: Upcall Webhooks API
  slug: upcall-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-webhooks-api-openapi.yml
- filename: upcall-custom-fields-api-openapi.yml
  format: yaml
  label: Upcall Custom Fields API
  slug: upcall-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upcall/openapi/upcall-custom-fields-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Upcall Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Upcall secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Upcall
provider_slug: upcall
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://www.upcall.com/oauth/authorize
    flow: clientCredentials
    scopes: 1
    tokenUrl: https://www.upcall.com/oauth/token
  name: oauth2
  sources:
  - openapi/upcall-openapi.yml
  type: oauth2
- description: Application api token.
  in: header
  name: api_key
  parameter: Token
  sources:
  - openapi/upcall-openapi.yml
  type: apiKey
slug: upcall-authentication
source_filename: upcall-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/upcall-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    authorizationUrl: https://www.upcall.com/oauth/authorize\n    tokenUrl: https://www.upcall.com/oauth/token\n    scopes: 1\n  sources:\n  - openapi/upcall-openapi.yml\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: Token\n  description: Application api token.\n  sources:\n  - openapi/upcall-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/upcall/authentication/upcall-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Outbound Calling
- Lead Qualification
- Call Center
- Sales
- Telemarketing
- Appointment-Setting
- MCP
---

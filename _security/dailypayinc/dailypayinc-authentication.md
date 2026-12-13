---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dailypayinc-accounts-api-openapi.yml
  format: yaml
  label: Dailypayinc Accounts API
  slug: dailypayinc-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-accounts-api-openapi.yml
- filename: dailypayinc-card-tokenization-api-openapi.yml
  format: yaml
  label: Dailypayinc Card Tokenization API
  slug: dailypayinc-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-card-tokenization-api-openapi.yml
- filename: dailypayinc-health-api-openapi.yml
  format: yaml
  label: Dailypayinc Health API
  slug: dailypayinc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-health-api-openapi.yml
- filename: dailypayinc-jobs-api-openapi.yml
  format: yaml
  label: Dailypayinc Jobs API
  slug: dailypayinc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-jobs-api-openapi.yml
- filename: dailypayinc-organizations-api-openapi.yml
  format: yaml
  label: Dailypayinc Organizations API
  slug: dailypayinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-organizations-api-openapi.yml
- filename: dailypayinc-paychecks-api-openapi.yml
  format: yaml
  label: Dailypayinc Paychecks API
  slug: dailypayinc-paychecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-paychecks-api-openapi.yml
- filename: dailypayinc-people-api-openapi.yml
  format: yaml
  label: Dailypayinc People API
  slug: dailypayinc-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-people-api-openapi.yml
- filename: dailypayinc-transfers-api-openapi.yml
  format: yaml
  label: Dailypayinc Transfers API
  slug: dailypayinc-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypayinc/openapi/dailypayinc-transfers-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Dailypayinc Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: Dailypayinc secures its APIs with oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: Dailypayinc
provider_slug: dailypayinc
scheme_count: 2
schemes:
- flows:
  - flow: clientCredentials
    scopes: 1
    tokenUrl: https://auth.dailypay.com/oauth2/token
  name: oauth_client_credentials_token
  sources:
  - openapi/dailypayinc-openapi.yml
  type: oauth2
- flows:
  - authorizationUrl: https://auth.dailypay.com/oauth2/auth
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://auth.dailypay.com/oauth2/token
  name: oauth_user_token
  sources:
  - openapi/dailypayinc-openapi.yml
  type: oauth2
slug: dailypayinc-authentication
source_filename: dailypayinc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/dailypayinc-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: oauth_client_credentials_token\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.dailypay.com/oauth2/token\n    scopes: 1\n  sources:\n  - openapi/dailypayinc-openapi.yml\n- name: oauth_user_token\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.dailypay.com/oauth2/auth\n    tokenUrl: https://auth.dailypay.com/oauth2/token\n    scopes: 2\n  sources:\n  - openapi/dailypayinc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dailypayinc/authentication/dailypayinc-authentication.yml
summary_line: oauth2 · 2 schemes
tags:
- Company
---

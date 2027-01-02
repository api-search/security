---
anonymous_access: false
api_key_in: []
api_specs:
- filename: significo4530-app-user-api-openapi.yml
  format: yaml
  label: Significo App user API
  slug: significo4530-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-app-user-api-openapi.yml
- filename: significo4530-authentication-api-openapi.yml
  format: yaml
  label: Significo Authentication API
  slug: significo4530-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-authentication-api-openapi.yml
- filename: significo4530-feed-api-openapi.yml
  format: yaml
  label: Significo Feed API
  slug: significo4530-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-feed-api-openapi.yml
- filename: significo4530-metric-api-openapi.yml
  format: yaml
  label: Significo Metric API
  slug: significo4530-metric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-metric-api-openapi.yml
- filename: significo4530-questionnaire-api-openapi.yml
  format: yaml
  label: Significo Questionnaire API
  slug: significo4530-questionnaire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-questionnaire-api-openapi.yml
- filename: significo4530-recommendation-api-openapi.yml
  format: yaml
  label: Significo Recommendation API
  slug: significo4530-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/significo4530/openapi/significo4530-recommendation-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Significo Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Significo secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Significo
provider_slug: significo4530
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: to_be_defined
    flow: authorizationCode
    scopes: 0
    tokenUrl: to_be_defined
  name: oauth2
  sources:
  - openapi/significo4530-recco-openapi.yml
  type: oauth2
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/significo4530-recco-openapi.yml
  type: http
slug: significo4530-authentication
source_filename: significo4530-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/SignificoHealth/recco-web-cloud-docs\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: to_be_defined\n    tokenUrl: to_be_defined\n    scopes: 0\n  sources:\n  - openapi/significo4530-recco-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/significo4530-recco-openapi.yml\ndocs: https://github.com/SignificoHealth/recco-web-cloud-docs\nderived_from: openapi/significo4530-recco-openapi.yml\nnotes: 'Docs describe a token chain: App-Token (created in the Recco Backoffice) as\n  Bearer + Client-User-Id header -> POST /api/v1/app_users/transient_tokens returns\n  a Transient-Token that expires after 1 minute -> POST /api/v1/app_users/tokens with\n  the Transient-Token as Bearer returns a Session-Token, passed to the web client\n  as ?session-token=.\
  \ The SDK README says API keys are obtained by emailing recco@significo.com.\n  The declared oauth2 scheme has authorizationUrl/tokenUrl \"to_be_defined\" and no\n  scopes, so it is a placeholder, not a usable OAuth flow.'\n"
source_yaml_url: https://artifacts.apis.io/significo4530/authentication/significo4530-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Healthcare
- Digital Health
- Health Insurance
- Employee Wellbeing
- HR Technology
- Software Development
---

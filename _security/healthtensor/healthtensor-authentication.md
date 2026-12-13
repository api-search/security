---
anonymous_access: false
api_key_in: []
api_specs:
- filename: healthtensor-customers-api-openapi.yml
  format: yaml
  label: Regard Customers API
  slug: healthtensor-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-customers-api-openapi.yml
- filename: healthtensor-dragon-copilot-api-openapi.yml
  format: yaml
  label: Regard Dragon Copilot API
  slug: healthtensor-dragon-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-dragon-copilot-api-openapi.yml
- filename: healthtensor-emr-auth-api-openapi.yml
  format: yaml
  label: Regard Emr Auth API
  slug: healthtensor-emr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-emr-auth-api-openapi.yml
- filename: healthtensor-hcc-mapping-api-openapi.yml
  format: yaml
  label: Regard Hcc Mapping API
  slug: healthtensor-hcc-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-hcc-mapping-api-openapi.yml
- filename: healthtensor-internal-api-openapi.yml
  format: yaml
  label: Regard Internal API
  slug: healthtensor-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-api-openapi.yml
- filename: healthtensor-internal-review-api-openapi.yml
  format: yaml
  label: Regard Internal Review API
  slug: healthtensor-internal-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-review-api-openapi.yml
- filename: healthtensor-outpatient-api-openapi.yml
  format: yaml
  label: Regard Outpatient API
  slug: healthtensor-outpatient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-outpatient-api-openapi.yml
- filename: healthtensor-patient-hccs-api-openapi.yml
  format: yaml
  label: Regard Patient Hccs API
  slug: healthtensor-patient-hccs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patient-hccs-api-openapi.yml
- filename: healthtensor-patients-api-openapi.yml
  format: yaml
  label: Regard Patients API
  slug: healthtensor-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patients-api-openapi.yml
- filename: healthtensor-health-check-api-openapi.yml
  format: yaml
  label: Regard Health Check API
  slug: healthtensor-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-health-check-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Regard Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
- implicit
overview: Regard secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials and implicit flow(s).
provider_name: Regard
provider_slug: healthtensor
scheme_count: 2
schemes:
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/healthtensor-openapi.json
  type: http
- flows:
  - authorizationUrl: https://regard.us.auth0.com/authorize?audience=regard-admin
    flow: implicit
    scopes: 0
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://regard.us.auth0.com/oauth/token
  name: OAuth2RegardHybridAuth
  sources:
  - openapi/healthtensor-openapi.json
  type: oauth2
slug: healthtensor-authentication
source_filename: healthtensor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/healthtensor-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\n  - implicit\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/healthtensor-openapi.json\n- name: OAuth2RegardHybridAuth\n  type: oauth2\n  flows:\n  - flow: implicit\n    authorizationUrl: https://regard.us.auth0.com/authorize?audience=regard-admin\n    scopes: 0\n  - flow: clientCredentials\n    tokenUrl: https://regard.us.auth0.com/oauth/token\n    scopes: 0\n  sources:\n  - openapi/healthtensor-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/healthtensor/authentication/healthtensor-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Healthcare
- Clinical Documentation
- Revenue Cycle
---

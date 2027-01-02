---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phenomix-sciences-account-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Account APIs API
  slug: phenomix-sciences-account-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-account-apis-api-openapi.yml
- filename: phenomix-sciences-admin-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Admin APIs API
  slug: phenomix-sciences-admin-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-admin-apis-api-openapi.yml
- filename: phenomix-sciences-app-config-api-openapi.yml
  format: yaml
  label: Phenomix Sciences App Config API
  slug: phenomix-sciences-app-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-app-config-api-openapi.yml
- filename: phenomix-sciences-auth-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Auth apis API
  slug: phenomix-sciences-auth-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-auth-apis-api-openapi.yml
- filename: phenomix-sciences-check-sample-id-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Check Sample ID API
  slug: phenomix-sciences-check-sample-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-check-sample-id-api-openapi.yml
- filename: phenomix-sciences-external-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences External apis API
  slug: phenomix-sciences-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-external-apis-api-openapi.yml
- filename: phenomix-sciences-health-check-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Health check API
  slug: phenomix-sciences-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-health-check-api-openapi.yml
- filename: phenomix-sciences-kpi-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences KPI apis API
  slug: phenomix-sciences-kpi-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-kpi-apis-api-openapi.yml
- filename: phenomix-sciences-patient-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Patient APIs API
  slug: phenomix-sciences-patient-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-patient-apis-api-openapi.yml
- filename: phenomix-sciences-public-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Public APIs API
  slug: phenomix-sciences-public-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-public-apis-api-openapi.yml
- filename: phenomix-sciences-status-apis-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status apis API
  slug: phenomix-sciences-status-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-apis-api-openapi.yml
- filename: phenomix-sciences-status-simulate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Status Simulate API
  slug: phenomix-sciences-status-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-status-simulate-api-openapi.yml
- filename: phenomix-sciences-subdomain-validate-api-openapi.yml
  format: yaml
  label: Phenomix Sciences Subdomain Validate API
  slug: phenomix-sciences-subdomain-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenomix-sciences/openapi/phenomix-sciences-subdomain-validate-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Phenomix Sciences Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
- password
overview: Phenomix Sciences secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials and password flow(s).
provider_name: Phenomix Sciences
provider_slug: phenomix-sciences
scheme_count: 1
schemes:
- flows:
  - flow: password
    scopes: 0
    tokenUrl: /api/v1/oauth/token
  - flow: clientCredentials
    scopes: 0
    tokenUrl: /api/v1/oauth/access-token
  name: OAuth2ClientCredentials
  sources:
  - openapi/aiq-openapi.json
  - openapi/ct-openapi.json
  - openapi/lab-openapi.json
  type: oauth2
slug: phenomix-sciences-authentication
source_filename: phenomix-sciences-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/aiq-openapi.json, openapi/ct-openapi.json, openapi/lab-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\n  - password\nschemes:\n- name: OAuth2ClientCredentials\n  type: oauth2\n  flows:\n  - flow: password\n    tokenUrl: /api/v1/oauth/token\n    scopes: 0\n  - flow: clientCredentials\n    tokenUrl: /api/v1/oauth/access-token\n    scopes: 0\n  sources:\n  - openapi/aiq-openapi.json\n  - openapi/ct-openapi.json\n  - openapi/lab-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/phenomix-sciences/authentication/phenomix-sciences-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
---

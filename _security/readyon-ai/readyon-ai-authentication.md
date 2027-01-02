---
anonymous_access: false
api_key_in: []
api_specs:
- filename: readyon-ai-attributes-api-openapi.yml
  format: yaml
  label: ReadyOn Attributes API
  slug: readyon-ai-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-attributes-api-openapi.yml
- filename: readyon-ai-authentication-api-openapi.yml
  format: yaml
  label: ReadyOn Authentication API
  slug: readyon-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-authentication-api-openapi.yml
- filename: readyon-ai-automated-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Automated Scheduling API
  slug: readyon-ai-automated-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-automated-scheduling-api-openapi.yml
- filename: readyon-ai-hierarchies-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchies API
  slug: readyon-ai-hierarchies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchies-api-openapi.yml
- filename: readyon-ai-hierarchy-management-api-openapi.yml
  format: yaml
  label: ReadyOn Hierarchy Management API
  slug: readyon-ai-hierarchy-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-hierarchy-management-api-openapi.yml
- filename: readyon-ai-notifications-api-openapi.yml
  format: yaml
  label: ReadyOn Notifications API
  slug: readyon-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-notifications-api-openapi.yml
- filename: readyon-ai-reporting-api-openapi.yml
  format: yaml
  label: ReadyOn Reporting API
  slug: readyon-ai-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-reporting-api-openapi.yml
- filename: readyon-ai-robo-fill-scheduling-api-openapi.yml
  format: yaml
  label: ReadyOn Robo-Fill Scheduling API
  slug: readyon-ai-robo-fill-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-robo-fill-scheduling-api-openapi.yml
- filename: readyon-ai-schedules-api-openapi.yml
  format: yaml
  label: ReadyOn Schedules API
  slug: readyon-ai-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-schedules-api-openapi.yml
- filename: readyon-ai-shift-management-api-openapi.yml
  format: yaml
  label: ReadyOn Shift Management API
  slug: readyon-ai-shift-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-shift-management-api-openapi.yml
- filename: readyon-ai-workers-api-openapi.yml
  format: yaml
  label: ReadyOn Workers API
  slug: readyon-ai-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyon-ai/openapi/readyon-ai-workers-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ReadyOn Authentication
name_suffix: Authentication
oauth_flows:
- implicit
overview: ReadyOn secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the implicit flow(s).
provider_name: ReadyOn
provider_slug: readyon-ai
scheme_count: 2
schemes:
- name: Verify JWT Token
  scheme: bearer
  sources:
  - openapi/readyon-ai-openapi.yml
  type: http
- flows:
  - flow: implicit
    scopes: 0
  name: OAuth 2.0 Key
  sources:
  - openapi/readyon-ai-openapi.yml
  type: oauth2
slug: readyon-ai-authentication
source_filename: readyon-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.readyon.ai/docs/readyon-apis/31c457nbb94eb-ready-on-api-suite\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - implicit\nschemes:\n- name: Verify JWT Token\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/readyon-ai-openapi.yml\n- name: OAuth 2.0 Key\n  type: oauth2\n  flows:\n  - flow: implicit\n    scopes: 0\n  sources:\n  - openapi/readyon-ai-openapi.yml\ndocs: https://docs.readyon.ai/docs/readyon-apis/31c457nbb94eb-ready-on-api-suite\nderived_from: openapi/readyon-ai-openapi.yml\ndocs_statement: 'Provide your bearer token in the Authorization header when making requests to protected resources. Example: Authorization: Bearer 123'\nportal_statement: Authenticate securely with JWT or OAuth. (https://docs.readyon.ai/)\ntoken_endpoint:\n  operation: POST /auth/token\n  operationId: oauth20Token\n  content_type: application/x-www-form-urlencoded\n  grant_type: client_credentials\n  fields:\n\
  \  - grant_type\n  - client_id\n  - client_secret\n  expires_in_example: 3600\nnote: The contract labels the oauth2 scheme with an implicit flow and empty authorizationUrl, while the documented token operation takes client_id/client_secret with grant_type client_credentials; the token\n  is then sent as a bearer token. Token verification is POST /auth/verify-jwt-token.\n"
source_yaml_url: https://artifacts.apis.io/readyon-ai/authentication/readyon-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Workforce Management
- Scheduling
- Frontline Workforce
- Human Resources
- Labor Optimization
- Artificial Intelligence
- Shift Management
---

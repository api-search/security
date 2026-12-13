---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: apigit-mocks-api-openapi.yml
  format: yaml
  label: APIGit Mocks API
  slug: apigit-mocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-mocks-api-openapi.yml
- filename: apigit-repositories-api-openapi.yml
  format: yaml
  label: APIGit Repositories API
  slug: apigit-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-repositories-api-openapi.yml
- filename: apigit-apis-api-openapi.yml
  format: yaml
  label: APIGit APIs API
  slug: apigit-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-apis-api-openapi.yml
- filename: apigit-tests-api-openapi.yml
  format: yaml
  label: APIGit Tests API
  slug: apigit-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigit/openapi/apigit-tests-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: APIGit Authentication
name_suffix: Authentication
oauth_flows: []
overview: APIGit secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: APIGit
provider_slug: apigit
scheme_count: 1
schemes:
- description: 'Personal access token, sent as `Authorization: token <token>` (verified 2026-12-05: app.apigit.com/api/v1 answers 401 "token is required" without it and reads the Authorization header, not X-API-Key). The MCP endpoints use OAuth. Source: https://apigit.com/doc/admin/access-tokens'
  in: header
  name: tokenAuth
  parameter: Authorization
  sources:
  - openapi/apigit-api.yaml
  type: apiKey
slug: apigit-authentication
source_filename: apigit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/apigit-api.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: tokenAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Personal access token, sent as `Authorization: token <token>` (verified 2026-12-05: app.apigit.com/api/v1\n    answers 401 \"token is required\" without it and reads the Authorization header, not X-API-Key). The MCP endpoints use OAuth.\n    Source: https://apigit.com/doc/admin/access-tokens'\n  sources:\n  - openapi/apigit-api.yaml\n"
source_yaml_url: https://artifacts.apis.io/apigit/authentication/apigit-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- API Design
- API Lifecycle
- Developer Tools
- Documentation
- Version Control
- Governance
- Mocking
- Platform
---

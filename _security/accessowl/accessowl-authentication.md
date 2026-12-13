---
anonymous_access: false
api_key_in: []
api_specs:
- filename: accessowl-access-requests-api-openapi.yml
  format: yaml
  label: AccessOwl Access Requests API
  slug: accessowl-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-requests-api-openapi.yml
- filename: accessowl-access-revocations-api-openapi.yml
  format: yaml
  label: AccessOwl Access Revocations API
  slug: accessowl-access-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-revocations-api-openapi.yml
- filename: accessowl-access-states-api-openapi.yml
  format: yaml
  label: AccessOwl Access States API
  slug: accessowl-access-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-states-api-openapi.yml
- filename: accessowl-applications-api-openapi.yml
  format: yaml
  label: AccessOwl Applications API
  slug: accessowl-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-applications-api-openapi.yml
- filename: accessowl-policies-api-openapi.yml
  format: yaml
  label: AccessOwl Policies API
  slug: accessowl-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-policies-api-openapi.yml
- filename: accessowl-users-api-openapi.yml
  format: yaml
  label: AccessOwl Users API
  slug: accessowl-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AccessOwl Authentication
name_suffix: Authentication
oauth_flows: []
overview: AccessOwl secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AccessOwl
provider_slug: accessowl
scheme_count: 1
schemes:
- description: Bearer token authentication. Pass your AccessOwl API token in the `Authorization` header as `Bearer <token>`.
  name: bearer
  scheme: bearer
  sources:
  - openapi/accessowl-openapi.json
  type: http
slug: accessowl-authentication
source_filename: accessowl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/accessowl-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Bearer token authentication. Pass your AccessOwl API token in the `Authorization`\n    header as `Bearer <token>`.\n  sources:\n  - openapi/accessowl-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/accessowl/authentication/accessowl-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Access Governance
- SaaS Management
- Automation
- Shadow IT
---

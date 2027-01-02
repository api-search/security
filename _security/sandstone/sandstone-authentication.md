---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sandstone-auth-api-openapi.yml
  format: yaml
  label: Sandstone Auth API
  slug: sandstone-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-auth-api-openapi.yml
- filename: sandstone-crm-api-openapi.yml
  format: yaml
  label: Sandstone CRM API
  slug: sandstone-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-crm-api-openapi.yml
- filename: sandstone-documents-api-openapi.yml
  format: yaml
  label: Sandstone Documents API
  slug: sandstone-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-documents-api-openapi.yml
- filename: sandstone-issues-api-openapi.yml
  format: yaml
  label: Sandstone Issues API
  slug: sandstone-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-issues-api-openapi.yml
- filename: sandstone-labels-api-openapi.yml
  format: yaml
  label: Sandstone Labels API
  slug: sandstone-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-labels-api-openapi.yml
- filename: sandstone-meta-api-openapi.yml
  format: yaml
  label: Sandstone Meta API
  slug: sandstone-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-meta-api-openapi.yml
- filename: sandstone-teams-api-openapi.yml
  format: yaml
  label: Sandstone Teams API
  slug: sandstone-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-teams-api-openapi.yml
- filename: sandstone-threads-api-openapi.yml
  format: yaml
  label: Sandstone Threads API
  slug: sandstone-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sandstone/openapi/sandstone-threads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sandstone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sandstone secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sandstone
provider_slug: sandstone
scheme_count: 1
schemes:
- description: 'Bearer token. In production the API gateway injects/validates auth and the proxy forwards the `Authorization` header (along with `x-workspace-id`, `x-user-id`) to the GraphQL gateway. Supply your gateway-issued token as `Authorization: Bearer <token>`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sandstone-openapi.yml
  type: http
slug: sandstone-authentication
source_filename: sandstone-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/sandstone-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Bearer token. In production the API gateway injects/validates auth and the proxy\n    forwards the `Authorization` header (along with `x-workspace-id`, `x-user-id`) to the GraphQL\n    gateway. Supply your gateway-issued token as `Authorization: Bearer <token>`.'\n  sources:\n  - openapi/sandstone-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sandstone/authentication/sandstone-authentication.yml
summary_line: http · 1 scheme
tags:
- Legal Tech
- Artificial Intelligence
- Workflow Automation
- Knowledge Management
- In-House Legal
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: replit-deployments-api-openapi.yml
  format: yaml
  label: Replit Deployments API
  slug: replit-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-deployments-api-openapi.yml
- filename: replit-repls-api-openapi.yml
  format: yaml
  label: Replit Repls API
  slug: replit-repls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-repls-api-openapi.yml
- filename: replit-users-api-openapi.yml
  format: yaml
  label: Replit Users API
  slug: replit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-users-api-openapi.yml
- filename: replit-approval-requests-api-openapi.yml
  format: yaml
  label: Replit Approval requests API
  slug: replit-approval-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-approval-requests-api-openapi.yml
- filename: replit-budgets-api-openapi.yml
  format: yaml
  label: Replit Budgets API
  slug: replit-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-budgets-api-openapi.yml
- filename: replit-compliance-api-openapi.yml
  format: yaml
  label: Replit Compliance API
  slug: replit-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-compliance-api-openapi.yml
- filename: replit-groups-api-openapi.yml
  format: yaml
  label: Replit Groups API
  slug: replit-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-groups-api-openapi.yml
- filename: replit-members-api-openapi.yml
  format: yaml
  label: Replit Members API
  slug: replit-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-members-api-openapi.yml
- filename: replit-projects-api-openapi.yml
  format: yaml
  label: Replit Projects API
  slug: replit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-projects-api-openapi.yml
- filename: replit-usage-api-openapi.yml
  format: yaml
  label: Replit Usage API
  slug: replit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-usage-api-openapi.yml
- filename: replit-workspaces-api-openapi.yml
  format: yaml
  label: Replit Workspaces API
  slug: replit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-workspaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Replit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Replit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Replit
provider_slug: replit
scheme_count: 1
schemes:
- bearerFormat: API Token from https://replit.com/account#api-tokens
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/replit-openapi.yml
  type: http
slug: replit-authentication
source_filename: replit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/replit-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Token from https://replit.com/account#api-tokens\n  sources:\n  - openapi/replit-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/replit/authentication/replit-authentication.yml
summary_line: http · 1 scheme
tags:
- Code
- Compiling
- Developer Tools
- Development Environment
- Programming Language
- Version Control
---

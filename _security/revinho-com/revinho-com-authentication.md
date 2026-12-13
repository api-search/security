---
anonymous_access: false
api_key_in: []
api_specs:
- filename: revinho-com-discovery-api-openapi.yml
  format: yaml
  label: Revinho Discovery API
  slug: revinho-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinho-com/openapi/revinho-com-discovery-api-openapi.yml
- filename: revinho-com-workspace-reports-api-openapi.yml
  format: yaml
  label: Revinho Workspace reports API
  slug: revinho-com-workspace-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revinho-com/openapi/revinho-com-workspace-reports-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Revinho Authentication
name_suffix: Authentication
oauth_flows: []
overview: Revinho secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Revinho
provider_slug: revinho-com
scheme_count: 1
schemes:
- bearerFormat: rv_live_ token
  description: Create a revocable, workspace-scoped token from Setup your agent in Revinho.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/revinho-com-openapi.json
  type: http
slug: revinho-com-authentication
source_filename: revinho-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/revinho-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: rv_live_ token\n  description: Create a revocable, workspace-scoped token from Setup your agent in Revinho.\n  sources:\n  - openapi/revinho-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/revinho-com/authentication/revinho-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Analytics
- Revenue
- Growth
- Data Platform
- Software-as-a-Service
---

---
anonymous_access: false
api_key_in: []
api_specs:
- filename: optifunder-authenticate-api-openapi.yml
  format: yaml
  label: OptiFunder Authenticate API
  slug: optifunder-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-authenticate-api-openapi.yml
- filename: optifunder-authentication-api-openapi.yml
  format: yaml
  label: OptiFunder Authentication API
  slug: optifunder-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-authentication-api-openapi.yml
- filename: optifunder-fedref-api-openapi.yml
  format: yaml
  label: OptiFunder Fedref API
  slug: optifunder-fedref-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-fedref-api-openapi.yml
- filename: optifunder-health-check-api-openapi.yml
  format: yaml
  label: OptiFunder Health Check API
  slug: optifunder-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-health-check-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: OptiFunder Authentication
name_suffix: Authentication
oauth_flows: []
overview: OptiFunder secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OptiFunder
provider_slug: optifunder
scheme_count: 2
schemes:
- name: HTTPBasic
  scheme: basic
  sources:
  - openapi/optifunder-openapi.yml
  type: http
- name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/optifunder-openapi.yml
  type: http
slug: optifunder-authentication
source_filename: optifunder-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/optifunder-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: HTTPBasic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/optifunder-openapi.yml\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/optifunder-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/optifunder/authentication/optifunder-authentication.yml
summary_line: http · 2 schemes
tags:
- Warehouse Management
- Mortgage Originators
- Warehouse Lenders
- Funding Lifecycle
- Mortgage
- Fintech
- Lending
---

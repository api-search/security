---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verbaterm-com-account-api-openapi.yml
  format: yaml
  label: Verbaterm Account API
  slug: verbaterm-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-account-api-openapi.yml
- filename: verbaterm-com-ai-actions-api-openapi.yml
  format: yaml
  label: Verbaterm AI actions API
  slug: verbaterm-com-ai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-ai-actions-api-openapi.yml
- filename: verbaterm-com-discovery-api-openapi.yml
  format: yaml
  label: Verbaterm Discovery API
  slug: verbaterm-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-discovery-api-openapi.yml
- filename: verbaterm-com-public-library-api-openapi.yml
  format: yaml
  label: Verbaterm Public library API
  slug: verbaterm-com-public-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-public-library-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Verbaterm Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verbaterm secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Verbaterm
provider_slug: verbaterm-com
scheme_count: 1
schemes:
- description: Clerk User/Organization API key created in Account → Developer API, or Clerk Dashboard.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/verbaterm-com-openapi.json
  type: http
slug: verbaterm-com-authentication
source_filename: verbaterm-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/verbaterm-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Clerk User/Organization API key created in Account → Developer API, or Clerk\n    Dashboard.\n  sources:\n  - openapi/verbaterm-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/verbaterm-com/authentication/verbaterm-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Policy Review
- Legal Tech
- Software-as-a-Service
- Artificial Intelligence
---

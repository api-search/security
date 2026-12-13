---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vepathos-com-deliveries-api-openapi.yml
  format: yaml
  label: Vepathos Deliveries API
  slug: vepathos-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-deliveries-api-openapi.yml
- filename: vepathos-com-drivers-api-openapi.yml
  format: yaml
  label: Vepathos Drivers API
  slug: vepathos-com-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-drivers-api-openapi.yml
- filename: vepathos-com-fleets-api-openapi.yml
  format: yaml
  label: Vepathos Fleets API
  slug: vepathos-com-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-fleets-api-openapi.yml
- filename: vepathos-com-lots-api-openapi.yml
  format: yaml
  label: Vepathos Lots API
  slug: vepathos-com-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-lots-api-openapi.yml
- filename: vepathos-com-milestones-api-openapi.yml
  format: yaml
  label: Vepathos Milestones API
  slug: vepathos-com-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-milestones-api-openapi.yml
- filename: vepathos-com-templates-api-openapi.yml
  format: yaml
  label: Vepathos Templates API
  slug: vepathos-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-templates-api-openapi.yml
- filename: vepathos-com-vehicles-api-openapi.yml
  format: yaml
  label: Vepathos Vehicles API
  slug: vepathos-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vepathos-com/openapi/vepathos-com-vehicles-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vepathos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vepathos secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vepathos
provider_slug: vepathos-com
scheme_count: 2
schemes:
- description: 'Access token from `POST /api/token`, sent as `Authorization: Bearer <access_token>`. Create the credential in Dashboard, Credentials.'
  in: header
  name: APIKeyHeader
  parameter: Authorization
  sources:
  - openapi/vepathos-com-openapi.json
  type: apiKey
- bearerFormat: JWT
  description: 'Short-lived JWT, from `POST /api/token` or the signed-in web session, sent as `Authorization: Bearer <token>`.'
  name: bearerJWT
  scheme: bearer
  sources:
  - openapi/vepathos-com-openapi.json
  type: http
slug: vepathos-com-authentication
source_filename: vepathos-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vepathos-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Access token from `POST /api/token`, sent as `Authorization: Bearer <access_token>`.\n    Create the credential in Dashboard, Credentials.'\n  sources:\n  - openapi/vepathos-com-openapi.json\n- name: bearerJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'Short-lived JWT, from `POST /api/token` or the signed-in web session, sent as\n    `Authorization: Bearer <token>`.'\n  sources:\n  - openapi/vepathos-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vepathos-com/authentication/vepathos-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Logistics
- Route Optimization
- Delivery
- Software-as-a-Service
---

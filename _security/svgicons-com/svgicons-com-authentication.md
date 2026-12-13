---
anonymous_access: false
api_key_in: []
api_specs:
- filename: svgicons-com-auth-api-openapi.yml
  format: yaml
  label: SVG Icons Auth API
  slug: svgicons-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-auth-api-openapi.yml
- filename: svgicons-com-exports-api-openapi.yml
  format: yaml
  label: SVG Icons Exports API
  slug: svgicons-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-exports-api-openapi.yml
- filename: svgicons-com-icon-collections-api-openapi.yml
  format: yaml
  label: SVG Icons Icon Collections API
  slug: svgicons-com-icon-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icon-collections-api-openapi.yml
- filename: svgicons-com-icons-api-openapi.yml
  format: yaml
  label: SVG Icons Icons API
  slug: svgicons-com-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icons-api-openapi.yml
- filename: svgicons-com-search-api-openapi.yml
  format: yaml
  label: SVG Icons Search API
  slug: svgicons-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SVG Icons Authentication
name_suffix: Authentication
oauth_flows: []
overview: SVG Icons secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SVG Icons
provider_slug: svgicons-com
scheme_count: 1
schemes:
- bearerFormat: Sanctum personal access token
  description: 'Use a Pro API token from the account page in the Authorization header: Bearer TOKEN.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/svgicons-com-openapi.yml
  type: http
slug: svgicons-com-authentication
source_filename: svgicons-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/svgicons-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Sanctum personal access token\n  description: 'Use a Pro API token from the account page in the Authorization header: Bearer\n    TOKEN.'\n  sources:\n  - openapi/svgicons-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/svgicons-com/authentication/svgicons-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Icons
- SVG
- Open Source
---

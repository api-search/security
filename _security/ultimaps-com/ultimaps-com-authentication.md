---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: ultimaps-com-account-api-openapi.yml
  format: yaml
  label: Ultimaps Account API
  slug: ultimaps-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-account-api-openapi.yml
- filename: ultimaps-com-catalog-api-openapi.yml
  format: yaml
  label: Ultimaps Catalog API
  slug: ultimaps-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-catalog-api-openapi.yml
- filename: ultimaps-com-renders-api-openapi.yml
  format: yaml
  label: Ultimaps Renders API
  slug: ultimaps-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultimaps-com/openapi/ultimaps-com-renders-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Ultimaps Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ultimaps secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ultimaps
provider_slug: ultimaps-com
scheme_count: 2
schemes:
- description: 'The canonical form: Authorization: Bearer <api key>. Create a key in Studio under Workspace → API.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ultimaps-com-openapi.json
  type: http
- description: Accepted alias for low-code tools that cannot set the Authorization header.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/ultimaps-com-openapi.json
  type: apiKey
slug: ultimaps-com-authentication
source_filename: ultimaps-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/ultimaps-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'The canonical form: Authorization: Bearer <api key>. Create a key in Studio\n    under Workspace → API.'\n  sources:\n  - openapi/ultimaps-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Accepted alias for low-code tools that cannot set the Authorization header.\n  sources:\n  - openapi/ultimaps-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/ultimaps-com/authentication/ultimaps-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Mapping
- Data Visualization
- GIS
- Software-as-a-Service
- Free
---

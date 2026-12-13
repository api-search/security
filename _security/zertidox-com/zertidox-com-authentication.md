---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zertidox-com-account-api-openapi.yml
  format: yaml
  label: Zertidox Account API
  slug: zertidox-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-account-api-openapi.yml
- filename: zertidox-com-catalog-api-openapi.yml
  format: yaml
  label: Zertidox Catalog API
  slug: zertidox-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-catalog-api-openapi.yml
- filename: zertidox-com-requests-api-openapi.yml
  format: yaml
  label: Zertidox Requests API
  slug: zertidox-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-requests-api-openapi.yml
- filename: zertidox-com-webhooks-api-openapi.yml
  format: yaml
  label: Zertidox Webhooks API
  slug: zertidox-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zertidox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zertidox secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zertidox
provider_slug: zertidox-com
scheme_count: 1
schemes:
- bearerFormat: cd_…
  description: 'Send `Authorization: Bearer cd_…`. Keys are created at https://zertidox.com/dashboard/api-keys and need an active Zertidox Business plan.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/zertidox-com-openapi.yml
  type: http
slug: zertidox-com-authentication
source_filename: zertidox-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zertidox-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: cd_…\n  description: 'Send `Authorization: Bearer cd_…`. Keys are created at https://zertidox.com/dashboard/api-keys\n    and need an active Zertidox Business plan.'\n  sources:\n  - openapi/zertidox-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/zertidox-com/authentication/zertidox-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Certificates
- Legal Tech
- Spain
- Artificial Intelligence
---

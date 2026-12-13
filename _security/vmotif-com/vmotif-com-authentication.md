---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vmotif-com-catalog-api-openapi.yml
  format: yaml
  label: Vmotif Catalog API
  slug: vmotif-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-catalog-api-openapi.yml
- filename: vmotif-com-generations-api-openapi.yml
  format: yaml
  label: Vmotif Generations API
  slug: vmotif-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-generations-api-openapi.yml
- filename: vmotif-com-images-api-openapi.yml
  format: yaml
  label: Vmotif Images API
  slug: vmotif-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-images-api-openapi.yml
- filename: vmotif-com-workflows-api-openapi.yml
  format: yaml
  label: Vmotif Workflows API
  slug: vmotif-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Vmotif Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vmotif secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Vmotif
provider_slug: vmotif-com
scheme_count: 1
schemes:
- description: 'An API key created in Settings → API, sent as `Authorization: Bearer vmk_live_...`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/vmotif-com-openapi.yml
  type: http
slug: vmotif-com-authentication
source_filename: vmotif-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vmotif-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API key created in Settings → API, sent as `Authorization: Bearer vmk_live_...`.'\n  sources:\n  - openapi/vmotif-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vmotif-com/authentication/vmotif-com-authentication.yml
summary_line: http · 1 scheme
tags:
- UI Generation
- Brand Assets
---

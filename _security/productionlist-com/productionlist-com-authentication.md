---
anonymous_access: false
api_key_in: []
api_specs:
- filename: productionlist-com-companies-api-openapi.yml
  format: yaml
  label: Production List Companies API
  slug: productionlist-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-companies-api-openapi.yml
- filename: productionlist-com-productions-api-openapi.yml
  format: yaml
  label: Production List Productions API
  slug: productionlist-com-productions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-productions-api-openapi.yml
- filename: productionlist-com-taxonomies-api-openapi.yml
  format: yaml
  label: Production List Taxonomies API
  slug: productionlist-com-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-taxonomies-api-openapi.yml
- filename: productionlist-com-weekly-edition-api-openapi.yml
  format: yaml
  label: Production List Weekly Edition API
  slug: productionlist-com-weekly-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productionlist-com/openapi/productionlist-com-weekly-edition-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Production List Authentication
name_suffix: Authentication
oauth_flows: []
overview: Production List secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Production List
provider_slug: productionlist-com
scheme_count: 1
schemes:
- bearerFormat: pl_live_…
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/productionlist-com-openapi.json
  type: http
slug: productionlist-com-authentication
source_filename: productionlist-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/productionlist-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pl_live_…\n  sources:\n  - openapi/productionlist-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/productionlist-com/authentication/productionlist-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Film
- Television
- Production
- Directory
- Entertainment
---

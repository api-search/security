---
anonymous_access: false
api_key_in: []
api_specs:
- filename: virtualeconomyindex-com-games-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Games API
  slug: virtualeconomyindex-com-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-games-api-openapi.yml
- filename: virtualeconomyindex-com-indexes-api-openapi.yml
  format: yaml
  label: Virtual Economy Index Indexes API
  slug: virtualeconomyindex-com-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtualeconomyindex-com/openapi/virtualeconomyindex-com-indexes-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Virtual Economy Index Authentication
name_suffix: Authentication
oauth_flows: []
overview: Virtual Economy Index secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Virtual Economy Index
provider_slug: virtualeconomyindex-com
scheme_count: 1
schemes:
- description: A free key from https://virtualeconomyindex.com/account/api-keys/
  name: key
  scheme: bearer
  sources:
  - openapi/virtualeconomyindex-com-openapi.yml
  type: http
slug: virtualeconomyindex-com-authentication
source_filename: virtualeconomyindex-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/virtualeconomyindex-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  description: A free key from https://virtualeconomyindex.com/account/api-keys/\n  sources:\n  - openapi/virtualeconomyindex-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/virtualeconomyindex-com/authentication/virtualeconomyindex-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Gaming
- Prices
- Market Data
- Index
- Virtual Goods
- Counter-Strike 2
- Open Data
---

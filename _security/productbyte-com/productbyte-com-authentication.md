---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ProductByte Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProductByte secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ProductByte
provider_slug: productbyte-com
scheme_count: 1
schemes:
- description: A workspace API key, for example `pb_live_…`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/productbyte-com-openapi.json
  type: http
slug: productbyte-com-authentication
source_filename: productbyte-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/productbyte-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A workspace API key, for example `pb_live_…`.\n  sources:\n  - openapi/productbyte-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/productbyte-com/authentication/productbyte-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Campaign Management
- Creative Studio
- Marketplace Sync
- E‑commerce Insights
- Integration
- Agentic Commerce
---

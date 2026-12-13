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
name: Pricewatcha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pricewatcha secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pricewatcha
provider_slug: pricewatcha-com
scheme_count: 1
schemes:
- description: Login session token from POST /api/auth/login. Used to create the first API key without a browser (headless bootstrap). Not required for routine API v1 calls once you have a pwk_live_… key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/pricewatcha-com-openapi.json
  type: http
slug: pricewatcha-com-authentication
source_filename: pricewatcha-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pricewatcha-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Login session token from POST /api/auth/login. Used to create the first API key\n    without a browser (headless bootstrap). Not required for routine API v1 calls once you have\n    a pwk_live_… key.\n  sources:\n  - openapi/pricewatcha-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pricewatcha-com/authentication/pricewatcha-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Price Tracking
- Artificial Intelligence
- E-Commerce
- Consumer
- Developers
---

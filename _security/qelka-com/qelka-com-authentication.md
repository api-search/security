---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qelka-com-openapi.yml
  format: yaml
  label: Qelka API
  slug: qelka-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qelka-com/openapi/qelka-com-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Qelka Authentication
name_suffix: Authentication
oauth_flows: []
overview: Qelka secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Qelka
provider_slug: qelka-com
scheme_count: 1
schemes:
- bearerFormat: API key
  description: sk_live_... for real lookups, sk_test_... for simulated, free responses.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/qelka-com-openapi.yml
  type: http
slug: qelka-com-authentication
source_filename: qelka-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/qelka-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: sk_live_... for real lookups, sk_test_... for simulated, free responses.\n  sources:\n  - openapi/qelka-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/qelka-com/authentication/qelka-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Phone Validation
- Email Verification
- IP Geolocation
- Data Enrichment
- Fraud Prevention
- Sanctions Screening
- MCP
---

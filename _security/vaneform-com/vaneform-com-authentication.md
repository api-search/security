---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vaneform-com-compare-api-openapi.yml
  format: yaml
  label: Vaneform Compare API
  slug: vaneform-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-compare-api-openapi.yml
- filename: vaneform-com-domain-api-openapi.yml
  format: yaml
  label: Vaneform Domain API
  slug: vaneform-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-domain-api-openapi.yml
- filename: vaneform-com-keyword-api-openapi.yml
  format: yaml
  label: Vaneform Keyword API
  slug: vaneform-com-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-keyword-api-openapi.yml
- filename: vaneform-com-account-api-openapi.yml
  format: yaml
  label: Vaneform Account API
  slug: vaneform-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-account-api-openapi.yml
- filename: vaneform-com-bulk-traffic-api-openapi.yml
  format: yaml
  label: Vaneform Bulk Traffic API
  slug: vaneform-com-bulk-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaneform-com/openapi/vaneform-com-bulk-traffic-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vaneform Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vaneform secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vaneform
provider_slug: vaneform-com
scheme_count: 2
schemes:
- bearerFormat: vf_live_…
  description: Send a vf_live_ key in Authorization. Query parameters api_key and key are rejected.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/vaneform-com-openapi.json
  type: http
- description: Alternative for clients that cannot set Authorization. Ignored when Authorization is present.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/vaneform-com-openapi.json
  type: apiKey
slug: vaneform-com-authentication
source_filename: vaneform-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/vaneform-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: vf_live_…\n  description: Send a vf_live_ key in Authorization. Query parameters api_key and key are rejected.\n  sources:\n  - openapi/vaneform-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Alternative for clients that cannot set Authorization. Ignored when Authorization\n    is present.\n  sources:\n  - openapi/vaneform-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vaneform-com/authentication/vaneform-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Analytics
- Traffic
- SEO
- Web
- Free
---

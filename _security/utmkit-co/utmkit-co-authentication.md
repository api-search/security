---
anonymous_access: false
api_key_in: []
api_specs:
- filename: utmkit-co-analytics-api-openapi.yml
  format: yaml
  label: UTMKit Analytics API
  slug: utmkit-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-analytics-api-openapi.yml
- filename: utmkit-co-campaigns-api-openapi.yml
  format: yaml
  label: UTMKit Campaigns API
  slug: utmkit-co-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-campaigns-api-openapi.yml
- filename: utmkit-co-conversions-api-openapi.yml
  format: yaml
  label: UTMKit Conversions API
  slug: utmkit-co-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-conversions-api-openapi.yml
- filename: utmkit-co-links-api-openapi.yml
  format: yaml
  label: UTMKit Links API
  slug: utmkit-co-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-links-api-openapi.yml
- filename: utmkit-co-reports-api-openapi.yml
  format: yaml
  label: UTMKit Reports API
  slug: utmkit-co-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-reports-api-openapi.yml
- filename: utmkit-co-rules-api-openapi.yml
  format: yaml
  label: UTMKit Rules API
  slug: utmkit-co-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-rules-api-openapi.yml
- filename: utmkit-co-tags-api-openapi.yml
  format: yaml
  label: UTMKit Tags API
  slug: utmkit-co-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utmkit-co/openapi/utmkit-co-tags-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: UTMKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: UTMKit secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: UTMKit
provider_slug: utmkit-co
scheme_count: 1
schemes:
- description: utmk_<lookup><secret>, minted on /tokens
  name: bearer
  scheme: bearer
  sources:
  - openapi/utmkit-co-openapi.yml
  type: http
slug: utmkit-co-authentication
source_filename: utmkit-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/utmkit-co-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: utmk_<lookup><secret>, minted on /tokens\n  sources:\n  - openapi/utmkit-co-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/utmkit-co/authentication/utmkit-co-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- UTM
- URL Shorteners
- Artificial Intelligence
- Analytics
---

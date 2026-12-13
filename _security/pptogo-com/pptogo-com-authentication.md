---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pptogo-com-campaigns-api-openapi.yml
  format: yaml
  label: PPToGo Campaigns API
  slug: pptogo-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-campaigns-api-openapi.yml
- filename: pptogo-com-earnings-api-openapi.yml
  format: yaml
  label: PPToGo Earnings API
  slug: pptogo-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-earnings-api-openapi.yml
- filename: pptogo-com-products-api-openapi.yml
  format: yaml
  label: PPToGo Products API
  slug: pptogo-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-products-api-openapi.yml
- filename: pptogo-com-profiles-api-openapi.yml
  format: yaml
  label: PPToGo Profiles API
  slug: pptogo-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-profiles-api-openapi.yml
- filename: pptogo-com-tracking-links-api-openapi.yml
  format: yaml
  label: PPToGo Tracking Links API
  slug: pptogo-com-tracking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pptogo-com/openapi/pptogo-com-tracking-links-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PPToGo Authentication
name_suffix: Authentication
oauth_flows: []
overview: PPToGo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PPToGo
provider_slug: pptogo-com
scheme_count: 1
schemes:
- bearerFormat: API key (pptg_sk_live_*)
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pptogo-com-openapi.json
  type: http
slug: pptogo-com-authentication
source_filename: pptogo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/pptogo-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key (pptg_sk_live_*)\n  sources:\n  - openapi/pptogo-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pptogo-com/authentication/pptogo-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Affiliates
- Commerce
- Platform
- Creators
---

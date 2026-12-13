---
anonymous_access: false
api_key_in: []
api_specs:
- filename: varoriya-com-account-api-openapi.yml
  format: yaml
  label: Varoriya AI Account API
  slug: varoriya-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-account-api-openapi.yml
- filename: varoriya-com-billing-api-openapi.yml
  format: yaml
  label: Varoriya AI Billing API
  slug: varoriya-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-billing-api-openapi.yml
- filename: varoriya-com-files-api-openapi.yml
  format: yaml
  label: Varoriya AI Files API
  slug: varoriya-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-files-api-openapi.yml
- filename: varoriya-com-generate-api-openapi.yml
  format: yaml
  label: Varoriya AI Generate API
  slug: varoriya-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-generate-api-openapi.yml
- filename: varoriya-com-jobs-api-openapi.yml
  format: yaml
  label: Varoriya AI Jobs API
  slug: varoriya-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-jobs-api-openapi.yml
- filename: varoriya-com-path-api-openapi.yml
  format: yaml
  label: Varoriya AI Path API
  slug: varoriya-com-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-path-api-openapi.yml
- filename: varoriya-com-pricing-api-openapi.yml
  format: yaml
  label: Varoriya AI Pricing API
  slug: varoriya-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-pricing-api-openapi.yml
- filename: varoriya-com-registry-api-openapi.yml
  format: yaml
  label: Varoriya AI Registry API
  slug: varoriya-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varoriya-com/openapi/varoriya-com-registry-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Varoriya AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Varoriya AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Varoriya AI
provider_slug: varoriya-com
scheme_count: 1
schemes:
- description: 'Your generation key: varo_gk_xxxxxxxx'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/openapi.yaml
  - openapi/varoriya-com-openapi.yml
  type: http
slug: varoriya-com-authentication
source_filename: varoriya-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/openapi.yaml, openapi/varoriya-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your generation key: varo_gk_xxxxxxxx'\n  sources:\n  - openapi/openapi.yaml\n  - openapi/varoriya-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/varoriya-com/authentication/varoriya-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative Media
- Image Generation
- Video Generation
- Audio Generation
---

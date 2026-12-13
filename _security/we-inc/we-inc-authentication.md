---
anonymous_access: false
api_key_in: []
api_specs:
- filename: we-inc-analytics-api-openapi.yml
  format: yaml
  label: We.Inc Analytics API
  slug: we-inc-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-analytics-api-openapi.yml
- filename: we-inc-clients-api-openapi.yml
  format: yaml
  label: We.Inc Clients API
  slug: we-inc-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-clients-api-openapi.yml
- filename: we-inc-plans-api-openapi.yml
  format: yaml
  label: We.Inc Plans API
  slug: we-inc-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-plans-api-openapi.yml
- filename: we-inc-projects-api-openapi.yml
  format: yaml
  label: We.Inc Projects API
  slug: we-inc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-projects-api-openapi.yml
- filename: we-inc-templates-api-openapi.yml
  format: yaml
  label: We.Inc Templates API
  slug: we-inc-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-templates-api-openapi.yml
- filename: we-inc-usage-api-openapi.yml
  format: yaml
  label: We.Inc Usage API
  slug: we-inc-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-usage-api-openapi.yml
- filename: we-inc-webhooks-api-openapi.yml
  format: yaml
  label: We.Inc Webhooks API
  slug: we-inc-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/we-inc/openapi/we-inc-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: We.Inc Authentication
name_suffix: Authentication
oauth_flows: []
overview: We.Inc secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: We.Inc
provider_slug: we-inc
scheme_count: 1
schemes:
- description: 'API key generated from your agency dashboard. Pass as `Authorization: Bearer wk_...`'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/we-inc-openapi.json
  type: http
slug: we-inc-authentication
source_filename: we-inc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/we-inc-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key generated from your agency dashboard. Pass as `Authorization: Bearer\n    wk_...`'\n  sources:\n  - openapi/we-inc-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/we-inc/authentication/we-inc-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Website Builder
- No-Code
- Small Business
---

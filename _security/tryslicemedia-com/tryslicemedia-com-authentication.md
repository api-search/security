---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryslicemedia-com-account-api-openapi.yml
  format: yaml
  label: Slice Account API
  slug: tryslicemedia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-account-api-openapi.yml
- filename: tryslicemedia-com-clips-api-openapi.yml
  format: yaml
  label: Slice Clips API
  slug: tryslicemedia-com-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-clips-api-openapi.yml
- filename: tryslicemedia-com-episodes-api-openapi.yml
  format: yaml
  label: Slice Episodes API
  slug: tryslicemedia-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-episodes-api-openapi.yml
- filename: tryslicemedia-com-jobs-api-openapi.yml
  format: yaml
  label: Slice Jobs API
  slug: tryslicemedia-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-jobs-api-openapi.yml
- filename: tryslicemedia-com-tools-api-openapi.yml
  format: yaml
  label: Slice Tools API
  slug: tryslicemedia-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-tools-api-openapi.yml
- filename: tryslicemedia-com-transcripts-api-openapi.yml
  format: yaml
  label: Slice Transcripts API
  slug: tryslicemedia-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-transcripts-api-openapi.yml
- filename: tryslicemedia-com-webhooks-api-openapi.yml
  format: yaml
  label: Slice Webhooks API
  slug: tryslicemedia-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryslicemedia-com/openapi/tryslicemedia-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Slice Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slice secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Slice
provider_slug: tryslicemedia-com
scheme_count: 1
schemes:
- description: slk_live_... or slk_test_..., from your Slice account settings.
  name: bearer
  scheme: bearer
  sources:
  - openapi/tryslicemedia-com-openapi.json
  type: http
slug: tryslicemedia-com-authentication
source_filename: tryslicemedia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tryslicemedia-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: slk_live_... or slk_test_..., from your Slice account settings.\n  sources:\n  - openapi/tryslicemedia-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tryslicemedia-com/authentication/tryslicemedia-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Podcasts
- Media Tools
- Content Creation
- Software-as-a-Service
---

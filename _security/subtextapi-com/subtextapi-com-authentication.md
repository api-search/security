---
anonymous_access: false
api_key_in: []
api_specs:
- filename: subtextapi-com-account-api-openapi.yml
  format: yaml
  label: Subtext Account API
  slug: subtextapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-account-api-openapi.yml
- filename: subtextapi-com-batch-api-openapi.yml
  format: yaml
  label: Subtext Batch API
  slug: subtextapi-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-batch-api-openapi.yml
- filename: subtextapi-com-comments-api-openapi.yml
  format: yaml
  label: Subtext Comments API
  slug: subtextapi-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-comments-api-openapi.yml
- filename: subtextapi-com-device-login-api-openapi.yml
  format: yaml
  label: Subtext Device login API
  slug: subtextapi-com-device-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-device-login-api-openapi.yml
- filename: subtextapi-com-discovery-api-openapi.yml
  format: yaml
  label: Subtext Discovery API
  slug: subtextapi-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-discovery-api-openapi.yml
- filename: subtextapi-com-sign-up-for-agents-api-openapi.yml
  format: yaml
  label: Subtext Sign-up for agents API
  slug: subtextapi-com-sign-up-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-sign-up-for-agents-api-openapi.yml
- filename: subtextapi-com-social-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Social Transcripts API
  slug: subtextapi-com-social-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-social-transcripts-api-openapi.yml
- filename: subtextapi-com-transcripts-api-openapi.yml
  format: yaml
  label: Subtext Transcripts API
  slug: subtextapi-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subtextapi-com/openapi/subtextapi-com-transcripts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Subtext Authentication
name_suffix: Authentication
oauth_flows: []
overview: Subtext secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Subtext
provider_slug: subtextapi-com
scheme_count: 1
schemes:
- description: 'Your API key: `Authorization: Bearer stx_...`'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/subtextapi-com-openapi.json
  type: http
slug: subtextapi-com-authentication
source_filename: subtextapi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/subtextapi-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: 'Your API key: `Authorization: Bearer stx_...`'\n  sources:\n  - openapi/subtextapi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/subtextapi-com/authentication/subtextapi-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Transcripts
- YouTube
- API
- Social Media
- No‑code Automation
---

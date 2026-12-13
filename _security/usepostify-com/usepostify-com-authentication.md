---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: usepostify-com-analytics-api-openapi.yml
  format: yaml
  label: Postify Analytics API
  slug: usepostify-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-analytics-api-openapi.yml
- filename: usepostify-com-channels-api-openapi.yml
  format: yaml
  label: Postify Channels API
  slug: usepostify-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-channels-api-openapi.yml
- filename: usepostify-com-media-api-openapi.yml
  format: yaml
  label: Postify Media API
  slug: usepostify-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-media-api-openapi.yml
- filename: usepostify-com-posts-api-openapi.yml
  format: yaml
  label: Postify Posts API
  slug: usepostify-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-posts-api-openapi.yml
- filename: usepostify-com-usage-api-openapi.yml
  format: yaml
  label: Postify Usage API
  slug: usepostify-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-usage-api-openapi.yml
- filename: usepostify-com-webhooks-api-openapi.yml
  format: yaml
  label: Postify Webhooks API
  slug: usepostify-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Postify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postify secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Postify
provider_slug: usepostify-com
scheme_count: 2
schemes:
- description: Organization API key as a Bearer token (`postify_live_…`).
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/usepostify-com-openapi.yml
  type: http
- description: Organization API key in the `x-api-key` header.
  in: header
  name: headerApiKey
  parameter: x-api-key
  sources:
  - openapi/usepostify-com-openapi.yml
  type: apiKey
slug: usepostify-com-authentication
source_filename: usepostify-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usepostify-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  description: Organization API key as a Bearer token (`postify_live_…`).\n  sources:\n  - openapi/usepostify-com-openapi.yml\n- name: headerApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Organization API key in the `x-api-key` header.\n  sources:\n  - openapi/usepostify-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/usepostify-com/authentication/usepostify-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Social Media Scheduler
- AI Copilot
- Content Management
- Analytics
- Integration
---

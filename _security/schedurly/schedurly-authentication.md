---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schedurly-account-api-openapi.yml
  format: yaml
  label: Schedurly Account API
  slug: schedurly-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-account-api-openapi.yml
- filename: schedurly-channels-api-openapi.yml
  format: yaml
  label: Schedurly Channels API
  slug: schedurly-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-channels-api-openapi.yml
- filename: schedurly-media-api-openapi.yml
  format: yaml
  label: Schedurly Media API
  slug: schedurly-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-media-api-openapi.yml
- filename: schedurly-posts-api-openapi.yml
  format: yaml
  label: Schedurly Posts API
  slug: schedurly-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-posts-api-openapi.yml
- filename: schedurly-webhooks-api-openapi.yml
  format: yaml
  label: Schedurly Webhooks API
  slug: schedurly-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Schedurly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Schedurly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Schedurly
provider_slug: schedurly
scheme_count: 1
schemes:
- description: API key from Schedurly, API & integrations
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/schedurly-openapi.json
  type: http
slug: schedurly-authentication
source_filename: schedurly-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/schedurly-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key from Schedurly, API & integrations\n  sources:\n  - openapi/schedurly-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/schedurly/authentication/schedurly-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media Scheduling
- AI Agents
- Marketing Automation
- Multi-Platform Publishing
- REST API
- Integration
- Agency Tools
---

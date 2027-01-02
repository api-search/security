---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: dopost-co-social-accounts-api-openapi.yml
  format: yaml
  label: dopost Social Accounts API
  slug: dopost-co-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-social-accounts-api-openapi.yml
- filename: dopost-co-analytics-api-openapi.yml
  format: yaml
  label: dopost Analytics API
  slug: dopost-co-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-analytics-api-openapi.yml
- filename: dopost-co-automations-api-openapi.yml
  format: yaml
  label: dopost Automations API
  slug: dopost-co-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-automations-api-openapi.yml
- filename: dopost-co-bio-page-api-openapi.yml
  format: yaml
  label: dopost Bio page API
  slug: dopost-co-bio-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-bio-page-api-openapi.yml
- filename: dopost-co-media-api-openapi.yml
  format: yaml
  label: dopost Media API
  slug: dopost-co-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-media-api-openapi.yml
- filename: dopost-co-posts-api-openapi.yml
  format: yaml
  label: dopost Posts API
  slug: dopost-co-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-posts-api-openapi.yml
- filename: dopost-co-public-downloads-api-openapi.yml
  format: yaml
  label: dopost Public downloads API
  slug: dopost-co-public-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-public-downloads-api-openapi.yml
- filename: dopost-co-recurring-posts-api-openapi.yml
  format: yaml
  label: dopost Recurring posts API
  slug: dopost-co-recurring-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-recurring-posts-api-openapi.yml
- filename: dopost-co-workspaces-api-openapi.yml
  format: yaml
  label: dopost Workspaces API
  slug: dopost-co-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dopost-co/openapi/dopost-co-workspaces-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: dopost Authentication
name_suffix: Authentication
oauth_flows: []
overview: dopost secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: dopost
provider_slug: dopost-co
scheme_count: 1
schemes:
- description: Workspace API key issued from the dopost web app.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/dopost-openapi.yml
  type: apiKey
slug: dopost-co-authentication
source_filename: dopost-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/dopost-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Workspace API key issued from the dopost web app.\n  sources:\n  - openapi/dopost-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/dopost-co/authentication/dopost-co-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Social Media
- Scheduling
- Publishing
- Instagram
- Facebook
- TikTok
- Pinterest
- X / Twitter
- YouTube
- Content Management
- REST
---

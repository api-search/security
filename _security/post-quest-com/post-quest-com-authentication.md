---
anonymous_access: false
api_key_in: []
api_specs:
- filename: post-quest-com-accounts-api-openapi.yml
  format: yaml
  label: PostQuest Accounts API
  slug: post-quest-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-quest-com/openapi/post-quest-com-accounts-api-openapi.yml
- filename: post-quest-com-analytics-api-openapi.yml
  format: yaml
  label: PostQuest Analytics API
  slug: post-quest-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-quest-com/openapi/post-quest-com-analytics-api-openapi.yml
- filename: post-quest-com-media-api-openapi.yml
  format: yaml
  label: PostQuest Media API
  slug: post-quest-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-quest-com/openapi/post-quest-com-media-api-openapi.yml
- filename: post-quest-com-posts-api-openapi.yml
  format: yaml
  label: PostQuest Posts API
  slug: post-quest-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-quest-com/openapi/post-quest-com-posts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PostQuest Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostQuest secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PostQuest
provider_slug: post-quest-com
scheme_count: 1
schemes:
- bearerFormat: pq_live_
  description: Workspace-scoped PostQuest API key sent only in the Authorization header.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/post-quest-com-openapi.yaml
  type: http
slug: post-quest-com-authentication
source_filename: post-quest-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/post-quest-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: pq_live_\n  description: Workspace-scoped PostQuest API key sent only in the Authorization header.\n  sources:\n  - openapi/post-quest-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/post-quest-com/authentication/post-quest-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Social Media
- Scheduler
- Automation
- Marketing
---

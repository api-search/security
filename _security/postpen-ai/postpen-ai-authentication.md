---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postpen-ai-read-api-openapi.yml
  format: yaml
  label: PostPen Read API
  slug: postpen-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-read-api-openapi.yml
- filename: postpen-ai-write-api-openapi.yml
  format: yaml
  label: PostPen Write API
  slug: postpen-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-write-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PostPen Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostPen secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PostPen
provider_slug: postpen-ai
scheme_count: 1
schemes:
- description: PostPen API key (pp_...) from https://app.postpen.ai/agents
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/postpen-ai-openapi.yml
  type: http
slug: postpen-ai-authentication
source_filename: postpen-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/postpen-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: PostPen API key (pp_...) from https://app.postpen.ai/agents\n  sources:\n  - openapi/postpen-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/postpen-ai/authentication/postpen-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media
- Artificial Intelligence
- Scheduling
- Automation
- Marketing
---

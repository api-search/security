---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PostQuickAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostQuickAI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PostQuickAI
provider_slug: postquick-ai
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: PostQuickAI API key in the format `pq_live_...`. Requires the API add-on.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/postquick-ai-openapi.json
  type: http
slug: postquick-ai-authentication
source_filename: postquick-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/postquick-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: PostQuickAI API key in the format `pq_live_...`. Requires the API add-on.\n  sources:\n  - openapi/postquick-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/postquick-ai/authentication/postquick-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Social Media Scheduling
- AI Content Generation
- Analytics
---

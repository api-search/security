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
name: Build to Launch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Build to Launch secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Build to Launch
provider_slug: buildtolaunch-ai
scheme_count: 1
schemes:
- description: Your Build to Launch token from https://community.buildtolaunch.ai/mcp
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/buildtolaunch-ai-openapi.json
  type: http
slug: buildtolaunch-ai-authentication
source_filename: buildtolaunch-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/buildtolaunch-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your Build to Launch token from https://community.buildtolaunch.ai/mcp\n  sources:\n  - openapi/buildtolaunch-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/buildtolaunch-ai/authentication/buildtolaunch-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Machine Learning
- Tools
- Automation
- Community
---

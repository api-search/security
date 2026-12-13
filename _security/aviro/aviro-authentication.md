---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Aviro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aviro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Aviro
provider_slug: aviro
scheme_count: 1
schemes:
- description: 'The first-party Python SDK sends "Authorization: Bearer <api_key>" to https://api.aviro.ai; the key is passed to Aviro(api_key=...) or read from the AVIRO_API_KEY environment variable.'
  env_vars:
  - AVIRO_API_KEY
  - AVIRO_BASE_URL
  in: header
  name: Authorization
  scheme: bearer
  type: http
slug: aviro-authentication
source_filename: aviro-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://github.com/aviro-ai/aviro-python/blob/master/aviro/client.py\nschemes:\n- type: http\n  scheme: bearer\n  name: Authorization\n  in: header\n  description: 'The first-party Python SDK sends \"Authorization: Bearer <api_key>\" to https://api.aviro.ai; the key is\n    passed to Aviro(api_key=...) or read from the AVIRO_API_KEY environment variable.'\n  env_vars: [AVIRO_API_KEY, AVIRO_BASE_URL]\nnote: No public authentication documentation exists; this profile is read from the provider's own SDK source. Keys are\n  obtained through an account on app.aviro.ai (login) after a sales conversation (Book a demo); no self-serve signup is published.\n"
source_yaml_url: https://artifacts.apis.io/aviro/authentication/aviro-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Reinforcement Learning
- Training Data
- Benchmarks
- Agents
- Machine Learning
---

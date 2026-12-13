---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aplisay-openapi.yml
  format: yaml
  label: LLM Agent API
  slug: llm-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplisay/openapi/aplisay-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Aplisay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aplisay secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Aplisay
provider_slug: aplisay
scheme_count: 1
schemes:
- description: 'Authenticate every request with `Authorization: Bearer <token>`, where the token is either

    an Aplisay API key issued for your account, or the identity token of a signed-in platform

    user. Keys are scoped to your organisation: agents, calls, numbers and usage are only ever

    visible within the organisation that owns them.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/aplisay-openapi.yml
  type: http
slug: aplisay-authentication
source_filename: aplisay-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/aplisay-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: |-\n    Authenticate every request with `Authorization: Bearer <token>`, where the token is either\n    an Aplisay API key issued for your account, or the identity token of a signed-in platform\n    user. Keys are scoped to your organisation: agents, calls, numbers and usage are only ever\n    visible within the organisation that owns them.\n  sources:\n  - openapi/aplisay-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/aplisay/authentication/aplisay-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Conversational AI
- Voice
- Open Source
- MIT License
---

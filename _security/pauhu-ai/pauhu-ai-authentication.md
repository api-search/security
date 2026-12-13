---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pauhu-ai-dcat-api-openapi.yml
  format: yaml
  label: Pauhu AI Dcat API
  slug: pauhu-ai-dcat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-dcat-api-openapi.yml
- filename: pauhu-ai-lds-api-openapi.yml
  format: yaml
  label: Pauhu AI Lds API
  slug: pauhu-ai-lds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-lds-api-openapi.yml
- filename: pauhu-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Pauhu AI Chat Completions API
  slug: pauhu-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-chat-completions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Pauhu AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pauhu AI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pauhu AI
provider_slug: pauhu-ai
scheme_count: 2
schemes:
- name: bearer
  scheme: bearer
  sources:
  - openapi/pauhu-ai-openapi.json
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/pauhu-ai-openapi.json
  type: apiKey
slug: pauhu-ai-authentication
source_filename: pauhu-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pauhu-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/pauhu-ai-openapi.json\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/pauhu-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pauhu-ai/authentication/pauhu-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Knowledge
- Citations
- Machine Learning
- Developer Tools
---

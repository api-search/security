---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: decuff-web-tor-and-cloud-browser-api-openapi.yml
  format: yaml
  label: decuff Web, Tor and cloud browser API
  slug: decuff-web-tor-and-cloud-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decuff/openapi/decuff-web-tor-and-cloud-browser-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: decuff Authentication
name_suffix: Authentication
oauth_flows: []
overview: decuff secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: decuff
provider_slug: decuff
scheme_count: 2
schemes:
- description: 'An API key from your account page: Authorization: Bearer dc_sk_…'
  name: bearer
  scheme: bearer
  sources:
  - openapi/decuff-openapi.yml
  type: http
- description: The same key in an x-api-key header.
  in: header
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/decuff-openapi.yml
  type: apiKey
slug: decuff-authentication
source_filename: decuff-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://decuff.ai/docs\nderived_from: openapi/decuff-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'An API key from your account page: Authorization: Bearer dc_sk_…'\n  sources:\n  - openapi/decuff-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same key in an x-api-key header.\n  sources:\n  - openapi/decuff-openapi.yml\ndocs: https://decuff.ai/docs\ndocs_notes:\n- 'Keys are created on the account page under API keys and carry the prefix dc_sk_ (docs: \"export DECUFFED_API_KEY=dc_sk_…\").'\n- OpenAI clients send Authorization Bearer against https://api.decuff.ai/v1; Anthropic clients use ANTHROPIC_AUTH_TOKEN against https://api.decuff.ai.\n- '401 invalid_api_key: \"The key is missing, malformed, unknown or revoked.\" The docs also state an account key is refused\
  \ on API calls: \"Requests need a dc_sk_ key.\"'\n- Keys may carry a monthly budget (402 key_budget_exceeded) and optional per-key concurrency caps.\n- Calls from a browser on another website are refused with 403 origin_denied; call from a server.\ndocs_also: https://decuff.ai/reference\n"
source_yaml_url: https://artifacts.apis.io/decuff/authentication/decuff-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Security
- Penetration Testing
- Offensive Security
- OpenAI Compatible
---

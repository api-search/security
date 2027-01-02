---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ANVX Authentication
name_suffix: Authentication
oauth_flows: []
overview: ANVX declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ANVX
provider_slug: anvx-io
scheme_count: 1
schemes:
- description: Create an ANVX token at Settings -> Connections -> Create new API key (shown once) and use it as the API key in an OpenAI client pointed at https://api.anvx.io/v1.
  in: header
  name: ANVX token
  quote: Replace your OpenAI base URL with https://api.anvx.io/v1 and use your ANVX token as the API key.
  scheme: bearer
  type: http
slug: anvx-io-authentication
source_filename: anvx-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ANVX authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: http://web.archive.org/web/20260818080654/https://anvx.io/docs\ndocs: https://anvx.io/docs\nschemes:\n- name: ANVX token\n  type: http\n  scheme: bearer\n  in: header\n  description: Create an ANVX token at Settings -> Connections -> Create new API key (shown once) and use it as the API key\n    in an OpenAI client pointed at https://api.anvx.io/v1.\n  quote: Replace your OpenAI base URL with https://api.anvx.io/v1 and use your ANVX token as the API key.\nnote: 'Read from the Internet Archive capture of the Getting Started docs (2026-08-18); the live docs returned HTTP 402 DEPLOYMENT_DISABLED\n  on 2026-12-24. Bearer is inferred from OpenAI-client compatibility, which sends the key as Authorization: Bearer.'\n"
source_yaml_url: https://artifacts.apis.io/anvx-io/authentication/anvx-io-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- LLM Routing
- FinOps
- Cost Management
- MCP
- Accounting
- Company
---

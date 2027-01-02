---
anonymous_access: true
api_key_in: []
api_specs:
- filename: wallabi-content-api-openapi.yml
  format: yaml
  label: Wallabi Content API
  slug: wallabi-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallabi/openapi/wallabi-content-api-openapi.yml
- filename: wallabi-meta-api-openapi.yml
  format: yaml
  label: Wallabi Meta API
  slug: wallabi-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallabi/openapi/wallabi-meta-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Wallabi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wallabi declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wallabi
provider_slug: wallabi
scheme_count: 2
schemes:
- applies_to: Wallabi website API (https://www.wallabi.ai/api/v1)
  description: '"The website API is public. ... It needs no authentication." The OpenAPI declares no securitySchemes.'
  name: none
  type: none
- applies_to: Wallabi platform (app.wallabi.ai) development tooling, not the website API
  description: '"The Wallabi platform uses API tokens: sign in to the Wallabi app, open Settings > API Tokens, and create one. Development tooling reads it from WALLABI_API_TOKEN."'
  docs:
  - https://www.wallabi.ai/docs/app/pre-requisites
  - https://www.wallabi.ai/docs/app/specific-steps-and-debugging
  env_var: WALLABI_API_TOKEN
  expiry_note: '"Your API token may be expired. Generate a new one in the Wallabi app under Settings > API Tokens" (troubleshooting page)'
  issuance: Wallabi app > Settings > API Tokens
  name: Wallabi API token
  transport_note: How the token is presented on the wire (header name/scheme) is not documented publicly.
  type: apiKey
slug: wallabi-authentication
source_filename: wallabi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.wallabi.ai/docs/developers\ndocs: https://www.wallabi.ai/docs/developers\nschemes:\n- name: none\n  type: none\n  applies_to: Wallabi website API (https://www.wallabi.ai/api/v1)\n  description: '\"The website API is public. ... It needs no authentication.\" The OpenAPI declares no securitySchemes.'\n- name: Wallabi API token\n  type: apiKey\n  applies_to: Wallabi platform (app.wallabi.ai) development tooling, not the website API\n  description: '\"The Wallabi platform uses API tokens: sign in to the Wallabi app, open Settings > API Tokens, and create one. Development tooling reads it from WALLABI_API_TOKEN.\"'\n  env_var: WALLABI_API_TOKEN\n  issuance: Wallabi app > Settings > API Tokens\n  expiry_note: '\"Your API token may be expired. Generate a new one in the Wallabi app under Settings > API Tokens\" (troubleshooting page)'\n  docs:\n  - https://www.wallabi.ai/docs/app/pre-requisites\n  - https://www.wallabi.ai/docs/app/specific-steps-and-debugging\n\
  \  transport_note: How the token is presented on the wire (header name/scheme) is not documented publicly.\n"
source_yaml_url: https://artifacts.apis.io/wallabi/authentication/wallabi-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Strategy
- Analytics
- Business Intelligence
- Data Apps
- Consulting
---

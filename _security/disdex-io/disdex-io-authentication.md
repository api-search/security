---
anonymous_access: true
api_key_in: []
api_specs:
- filename: disdex-io-openapi-generated.yml
  format: yaml
  label: Disdex API
  slug: disdex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disdex-io/openapi/_ae-authored/disdex-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Disdex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Disdex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Disdex
provider_slug: disdex-io
scheme_count: 2
schemes:
- description: No signup, no key. Just call it.
  name: anonymous
  type: none
- description: 'The whole API works without a key. A key does one thing today: it credits the invites you submit to your Disdex profile, so they count on the submitter leaderboard.'
  format: Bearer dsdx_your_key_here
  header: Authorization
  invalid_key_behaviour: 'invalid_key (401): An API key was sent and it is invalid or revoked. Leave it out to call anonymously.'
  key_prefix: dsdx_
  name: apiKeyBearer
  obtain: Log in at https://disdex.io/auth/login to create a key.
  required: false
  scheme: bearer
  type: http
  used_on:
  - post_api_v1_invites
slug: disdex-io-authentication
source_filename: disdex-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://disdex.io/api.md\ndocs: https://disdex.io/api#api-keys-optional\nname: Disdex authentication\nsummary: The whole API works anonymously; no key is required. An optional bearer API key (prefix dsdx_) only credits submitted invites to the caller's Disdex profile.\nanonymous_access: true\nschemes:\n- name: anonymous\n  type: none\n  description: \"No signup, no key. Just call it.\"\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: \"Bearer dsdx_your_key_here\"\n  key_prefix: dsdx_\n  required: false\n  used_on:\n  - post_api_v1_invites\n  description: \"The whole API works without a key. A key does one thing today: it credits the invites you submit to your Disdex profile, so they count on the submitter leaderboard.\"\n  obtain: Log in at https://disdex.io/auth/login to create a key.\n  invalid_key_behaviour: \"invalid_key (401): An API key was sent and it is invalid or revoked. Leave\
  \ it out to call anonymously.\"\nnote: The generated OpenAPI declares no securitySchemes; this profile is read from the docs page.\n"
source_yaml_url: https://artifacts.apis.io/disdex-io/authentication/disdex-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Discord
- Search
- Communities
- Social
- Open Data
- MCP
---

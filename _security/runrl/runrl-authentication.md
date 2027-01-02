---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runrl-openapi-generated.yml
  format: yaml
  label: RunRL REST API
  slug: runrl-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runrl/openapi/_ae-authored/runrl-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RunRL Authentication
name_suffix: Authentication
oauth_flows: []
overview: RunRL declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RunRL
provider_slug: runrl
scheme_count: 1
schemes:
- description: Every request must include an API key generated from Settings -> API Keys, presented in the Authorization header using the Bearer scheme. Keys can be scoped to read, write, or admin permissions.
  format: 'Authorization: Bearer rl_xxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
  header: Authorization
  in: header
  issuance: Self-serve in the RunRL dashboard (Settings -> API Keys) or via POST /keys with an admin key.
  key_prefix: rl_
  name: bearer
  scheme: bearer
  scopes:
  - read
  - write
  - admin
  sdk: The Python SDK reads the key from the environment (https://docs.runrl.com/python/installation).
  type: http
slug: runrl-authentication
source_filename: runrl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.runrl.com/rest-api\ndocs: https://docs.runrl.com/rest-api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer rl_xxxxxxxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'\n  key_prefix: rl_\n  description: Every request must include an API key generated from Settings -> API Keys, presented in the Authorization header using the Bearer scheme. Keys can be scoped to read, write, or admin permissions.\n  scopes: [read, write, admin]\n  issuance: Self-serve in the RunRL dashboard (Settings -> API Keys) or via POST /keys with an admin key.\n  sdk: 'The Python SDK reads the key from the environment (https://docs.runrl.com/python/installation).'\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/runrl/authentication/runrl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Reinforcement Learning
- LLM Training
- Fine-Tuning
- MCP
---

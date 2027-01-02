---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: nana800-io-node-api-openapi.yml
  format: yaml
  label: nana800 Node API
  slug: nana800-io-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-api-openapi.yml
- filename: nana800-io-node-process-api-openapi.yml
  format: yaml
  label: nana800 Node Process API
  slug: nana800-io-node-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-node-process-api-openapi.yml
- filename: nana800-io-payment-account-api-openapi.yml
  format: yaml
  label: nana800 Payment Account API
  slug: nana800-io-payment-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-payment-account-api-openapi.yml
- filename: nana800-io-project-api-openapi.yml
  format: yaml
  label: nana800 Project API
  slug: nana800-io-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-project-api-openapi.yml
- filename: nana800-io-scheme-api-openapi.yml
  format: yaml
  label: nana800 Scheme API
  slug: nana800-io-scheme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-api-openapi.yml
- filename: nana800-io-scheme-process-api-openapi.yml
  format: yaml
  label: nana800 Scheme Process API
  slug: nana800-io-scheme-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nana800-io/openapi/nana800-io-scheme-process-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: nana800 Authentication
name_suffix: Authentication
oauth_flows: []
overview: nana800 secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: nana800
provider_slug: nana800-io
scheme_count: 1
schemes:
- description: API key for authentication
  in: header
  name: api-key
  parameter: x-nana-api-key
  sources:
  - openapi/nana800-io-openapi.yml
  type: apiKey
slug: nana800-io-authentication
source_filename: nana800-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/nana800-io-openapi.yml; https://nana800.gitbook.io/doc/api-i-ii/api-klyuch-i-swagger.md\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api-key\n  type: apiKey\n  in: header\n  parameter: x-nana-api-key\n  description: API key for authentication\n  sources:\n  - openapi/nana800-io-openapi.yml\ndocs: https://nana800.gitbook.io/doc/api-i-ii/api-klyuch-i-swagger.md\nnotes:\n- Key created at https://cloud.nana800.io/settings (\"Создать API ключ\"); \"Пересоздать\" issues a new key and the old one stops working immediately.\n- The key carries the account owner role (reader/editor/owner) per project.\n- Webhook-triggered schemes are called at https://api.nana800.io/runner/webhook/<SCHEME_ID>/<PATH> without a key.\n- A separate project key is used for website analytics.\n"
source_yaml_url: https://artifacts.apis.io/nana800-io/authentication/nana800-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Automation
- No-Code
- Workflows
- Integration
- Analytics
- MCP
- Russia
---

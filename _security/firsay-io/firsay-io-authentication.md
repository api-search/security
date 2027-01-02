---
anonymous_access: false
api_key_in: []
api_specs:
- filename: firsay-io-openapi-generated.yml
  format: yaml
  label: Firsay API
  slug: firsay-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firsay-io/openapi/_ae-authored/firsay-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Firsay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Firsay declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Firsay
provider_slug: firsay-io
scheme_count: 1
schemes:
- description: Sign in on firsay.io, open Account, API keys & MCP and create a key. It starts with fsy_ and is shown once; revocable on the same screen. Used for POST /api/run, the CLI (FIRSAY_API_KEY) and the remote MCP server.
  header: Authorization
  in: header
  key_prefix: fsy_
  name: bearer
  scheme: bearer
  type: http
slug: firsay-io-authentication
source_filename: firsay-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://firsay.io/docs#key\ndocs: https://firsay.io/docs#key\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: fsy_\n  description: Sign in on firsay.io, open Account, API keys & MCP and create a key. It starts with fsy_ and is shown once; revocable on the same screen. Used for POST /api/run, the CLI (FIRSAY_API_KEY)\n    and the remote MCP server.\nsummary: 'Single API key (fsy_ prefix) sent as Authorization: Bearer; no OAuth.'\n"
source_yaml_url: https://artifacts.apis.io/firsay-io/authentication/firsay-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Web3
- Cryptocurrency
- People Search
- Lead Generation
- Telegram
- MCP
- AI Agents
---

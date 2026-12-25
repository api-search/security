---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Forkbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forkbit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Forkbit
provider_slug: forkbit-io
scheme_count: 1
schemes:
- env_vars:
  - FORKBIT_API_KEY
  evidence: SDK sends the X-API-Key header; @forkbit/mcp README shows "FORKBIT_API_KEY=fkb_live_... npx @forkbit/mcp"
  header: X-API-Key
  in: header
  key_format_example: fkb_live_...
  name: apiKey
  provisioning: Get an API key from your Forkbit dashboard.
  type: apiKey
slug: forkbit-io-authentication
source_filename: forkbit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://registry.npmjs.org/@forkbit/js/-/js-1.0.1.tgz\ndocs: https://www.npmjs.com/package/@forkbit/js\nnote: Read from the official @forkbit/js 1.0.1 README and dist (the API docs at https://forkbit.io/docs returned 404 on 2026-12-25). No OpenAPI is held in this repo.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_format_example: fkb_live_...\n  evidence: SDK sends the X-API-Key header; @forkbit/mcp README shows \"FORKBIT_API_KEY=fkb_live_... npx @forkbit/mcp\"\n  provisioning: Get an API key from your Forkbit dashboard.\n  env_vars: [FORKBIT_API_KEY]\n"
source_yaml_url: https://artifacts.apis.io/forkbit-io/authentication/forkbit-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Nutrition
- Food
- Recipes
- Health
- MCP
- AI Agents
---

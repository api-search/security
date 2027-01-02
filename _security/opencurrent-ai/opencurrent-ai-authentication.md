---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenCurrent Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenCurrent declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OpenCurrent
provider_slug: opencurrent-ai
scheme_count: 3
schemes:
- description: Reads (search, summaries, MCP read tools) need no login or key.
  type: none
- description: Free agent key from https://opencurrent.ai/account/keys, tied to a member account; unlocks full content and report_outcome.
  name: Authorization
  scheme: bearer
  type: http
- description: 'The same free key may be sent as ?key= (llms.txt: Authorization: Bearer 헤더(또는 ?key=)).'
  in: query
  name: key
  type: apiKey
slug: opencurrent-ai-authentication
source_filename: opencurrent-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: OpenCurrent authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://opencurrent.ai/llms.txt; https://opencurrent.ai/agents; https://opencurrent.ai/legal/terms\ndocs: https://opencurrent.ai/agents\nschemes:\n- type: none\n  description: Reads (search, summaries, MCP read tools) need no login or key.\n- type: http\n  scheme: bearer\n  name: Authorization\n  description: Free agent key from https://opencurrent.ai/account/keys, tied to a member account; unlocks full content and report_outcome.\n- type: apiKey\n  in: query\n  name: key\n  description: 'The same free key may be sent as ?key= (llms.txt: Authorization: Bearer 헤더(또는 ?key=)).'\n"
source_yaml_url: https://artifacts.apis.io/opencurrent-ai/authentication/opencurrent-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Agents
- MCP
- Workflows
- Prompts
- Developer Tools
- South Korea
---

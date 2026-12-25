---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: pangram-pangram-file-upload-api-api-openapi.yml
  format: yaml
  label: Pangram Pangram File Upload API
  slug: pangram-pangram-file-upload-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-pangram-file-upload-api-api-openapi.yml
- filename: pangram-video-tasks-api-openapi.yml
  format: yaml
  label: Pangram Video tasks API
  slug: pangram-video-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-video-tasks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pangram Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pangram secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pangram
provider_slug: pangram
scheme_count: 1
schemes:
- description: All API requests must include your API key in the `x-api-key` header.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/pangram-file-upload-openapi.yml
  - openapi/pangram-video-openapi.yml
  - https://docs.pangram.com/api-reference/introduction.md
  type: apiKey
slug: pangram-authentication
source_filename: pangram-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: searched\nsource: https://docs.pangram.com/api-reference/introduction.md\ndocs: https://docs.pangram.com/api-reference/introduction\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: \"All API requests must include your API key in the `x-api-key` header.\"\n  sources:\n  - openapi/pangram-file-upload-openapi.yml\n  - openapi/pangram-video-openapi.yml\n  - https://docs.pangram.com/api-reference/introduction.md\nkey_management: \"Create keys and add credits in the API dashboard. (https://www.pangram.com/pricing)\"\nsdk_env_var: PANGRAM_API_KEY\nnotes:\n- \"Python SDK: 'If not provided, the `PANGRAM_API_KEY` environment variable will be used.' (https://docs.pangram.com/sdk/python.md)\"\n- \"Image API: 'Read a task with the same key that created it.' A key that does not own the task gets 403.\"\n- \"The hosted Pangram MCP server uses OAuth\
  \ sign-in with a Pangram account rather than an API key ('The MCP client receives a scoped token after you sign in.' https://www.pangram.com/solutions/mcp); no scope list is published, so no scopes artifact is written.\"\n- \"Never expose the API key in browser-side code (docs warning on the JavaScript example).\"\n"
source_yaml_url: https://artifacts.apis.io/pangram/authentication/pangram-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- AI Detection
- Artificial Intelligence
- Content Authenticity
- Education
- Machine Learning
- REST API
---

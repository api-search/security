---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: visualdimension-ai-register-audio-api-tag-api-openapi.yml
  format: yaml
  label: VisualDimension Register Audio API Tag API
  slug: visualdimension-ai-register-audio-api-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visualdimension-ai/openapi/visualdimension-ai-register-audio-api-tag-api-openapi.yml
- filename: visualdimension-ai-videos-data-api-tag-api-openapi.yml
  format: yaml
  label: VisualDimension Videos Data API Tag API
  slug: visualdimension-ai-videos-data-api-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visualdimension-ai/openapi/visualdimension-ai-videos-data-api-tag-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: VisualDimension Authentication
name_suffix: Authentication
oauth_flows: []
overview: VisualDimension secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: VisualDimension
provider_slug: visualdimension-ai
scheme_count: 3
schemes:
- in: header
  name: API Key
  parameter: X-API-KEY
  sources:
  - openapi/visualdimension-ai-openapi.yml
  - https://visualdimension.ai/docs/README.md
  type: apiKey
- in: header
  name: User ID
  note: Account user ID header sent alongside the API key on every REST and API-key MCP call.
  parameter: X-USER-ID
  sources:
  - openapi/visualdimension-ai-openapi.yml
  - https://visualdimension.ai/docs/README.md
  type: apiKey
- applies_to: https://mcp.visualdimension.ai/mcp
  authorization_servers:
  - https://cognito-idp.us-east-1.amazonaws.com/us-east-1_RQekEGITO
  flow: authorization_code (browser login; the provider example uses a local callback on 127.0.0.1:8765)
  name: MCP OAuth
  scopes:
  - openid
  sources:
  - https://mcp.visualdimension.ai/.well-known/oauth-protected-resource
  - https://github.com/visualdimension-ai/mcp-examples
  type: oauth2
slug: visualdimension-ai-authentication
source_filename: visualdimension-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://visualdimension.ai/docs/README.md\ndocs: https://visualdimension.ai/docs/README.md\nderived_from: openapi/visualdimension-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  note: REST API calls send both an API key (x-api-key) and the account user ID (x-user-id) as headers. The hosted MCP server is offered in two variants, OAuth (Amazon Cognito, scope openid) and API key.\nschemes:\n- name: API Key\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  sources:\n  - openapi/visualdimension-ai-openapi.yml\n  - https://visualdimension.ai/docs/README.md\n- name: User ID\n  type: apiKey\n  in: header\n  parameter: X-USER-ID\n  note: Account user ID header sent alongside the API key on every REST and API-key MCP call.\n  sources:\n  - openapi/visualdimension-ai-openapi.yml\n  - https://visualdimension.ai/docs/README.md\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.visualdimension.ai/mcp\n\
  \  authorization_servers:\n  - https://cognito-idp.us-east-1.amazonaws.com/us-east-1_RQekEGITO\n  scopes:\n  - openid\n  flow: authorization_code (browser login; the provider example uses a local callback on 127.0.0.1:8765)\n  sources:\n  - https://mcp.visualdimension.ai/.well-known/oauth-protected-resource\n  - https://github.com/visualdimension-ai/mcp-examples\n"
source_yaml_url: https://artifacts.apis.io/visualdimension-ai/authentication/visualdimension-ai-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Video
- Audio To Video
- Video Generation
- Media
- Streaming
- CDN
- Generative AI
- MCP
---

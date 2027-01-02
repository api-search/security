---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: extracthub-io-batch-api-openapi.yml
  format: yaml
  label: ExtractHub Batch API
  slug: extracthub-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-batch-api-openapi.yml
- filename: extracthub-io-extractor-api-openapi.yml
  format: yaml
  label: ExtractHub Extractor API
  slug: extracthub-io-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-extractor-api-openapi.yml
- filename: extracthub-io-jobs-api-openapi.yml
  format: yaml
  label: ExtractHub Jobs API
  slug: extracthub-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-jobs-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ExtractHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: ExtractHub secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ExtractHub
provider_slug: extracthub-io
scheme_count: 2
schemes:
- description: Your ExtractHub API key
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/extracthub-io-openapi.yml
  type: apiKey
- description: Your ExtractHub API key as the Bearer token
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/extracthub-io-openapi.yml
  type: http
slug: extracthub-io-authentication
source_filename: extracthub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/extracthub-io-openapi.yml\n- https://extracthub.io/llms.txt\n- https://extracthub.io/blog/web-scraping-sandbox\n- https://extracthub.io/mcp\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Your ExtractHub API key\n  sources:\n  - openapi/extracthub-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Your ExtractHub API key as the Bearer token\n  sources:\n  - openapi/extracthub-io-openapi.yml\ndocs: https://extracthub.io/mcp\nkey_formats:\n  live: exth_\n  test: exth_test_\nkey_management: Keys are created on the API keys page of the dashboard (https://dash.extracthub.io/app/api-keys);\n  the provider stores a hash and a short prefix, the full key is shown once.\nnotes:\n- 'The same API key authenticates REST and the remote MCP server (Authorization: Bearer or X-API-Key).'\n\
  - Sending two different keys in X-API-Key and Authorization is 400 ambiguous_credentials.\n- After 10 invalid-key attempts from one IP within a minute, that IP gets 429 rate_limited for about a minute.\n- 'Webhooks are signed with a whsec_ signing secret (X-Webhook-Signature: t=...,v1=HMAC-SHA256).'\n"
source_yaml_url: https://artifacts.apis.io/extracthub-io/authentication/extracthub-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Web Scraping
- Data Extraction
- MCP
- AI Agents
- Structured Data
- Batch Processing
---

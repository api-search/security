---
anonymous_access: false
api_key_in: []
api_specs:
- filename: convertfly-io-api-keys-api-openapi.yml
  format: yaml
  label: ConvertFly API keys API
  slug: convertfly-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-api-keys-api-openapi.yml
- filename: convertfly-io-jobs-api-openapi.yml
  format: yaml
  label: ConvertFly Jobs API
  slug: convertfly-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-jobs-api-openapi.yml
- filename: convertfly-io-operations-api-openapi.yml
  format: yaml
  label: ConvertFly Operations API
  slug: convertfly-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-operations-api-openapi.yml
- filename: convertfly-io-tasks-api-openapi.yml
  format: yaml
  label: ConvertFly Tasks API
  slug: convertfly-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-tasks-api-openapi.yml
- filename: convertfly-io-webhooks-api-openapi.yml
  format: yaml
  label: ConvertFly Webhooks API
  slug: convertfly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convertfly-io/openapi/convertfly-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ConvertFly Authentication
name_suffix: Authentication
oauth_flows: []
overview: ConvertFly secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ConvertFly
provider_slug: convertfly-io
scheme_count: 1
schemes:
- description: API key of the form cvfly_sk_<40 hex chars>
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/convertfly-io-openapi.yml
  type: http
slug: convertfly-io-authentication
source_filename: convertfly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://convertfly.io/docs/api#authentication\n- openapi/convertfly-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key of the form cvfly_sk_<40 hex chars>\n  sources:\n  - openapi/convertfly-io-openapi.yml\ndocs: https://convertfly.io/docs/api#authentication\nkey_prefixes:\n  live: cvfly_sk_\n  test: cf_test_\nheader: 'Authorization: Bearer <key>'\nkey_management:\n  dashboard: https://convertfly.io/dashboard/api-keys\n  operations:\n  - createApiKey\n  - listApiKeys\n  - getApiKey\n  - revokeApiKey\n  note: The full API key is only shown once at creation time.\nkey_scopes:\n- scope: job:read\n  description: Read jobs\n  default: true\n- scope: job:write\n  description: Create, cancel, retry and delete jobs and their tasks\n  default: true\n- scope: task:read\n  description: Read tasks\n  default: true\n- scope: convert\n  description: Run conversions\n\
  \  default: true\n- scope: api-key:read\n  description: List API keys\n  default: false\n- scope: api-key:write\n  description: Create and revoke API keys\n  default: false\n- scope: webhook:read\n  description: List webhooks\n  default: false\n- scope: webhook:write\n  description: Create and delete webhooks\n  default: false\nmcp:\n  endpoint: https://convertfly.io/api/mcp\n  auth: Same API key as a Bearer Authorization header\n"
source_yaml_url: https://artifacts.apis.io/convertfly-io/authentication/convertfly-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- File Conversion
- Documents
- Image
- Video
- Audio
- PDF
- OCR
- Webhook
- MCP
- Switzerland
---

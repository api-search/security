---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aiveed-io-auth-api-openapi.yml
  format: yaml
  label: AIVeed Auth API
  slug: aiveed-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-auth-api-openapi.yml
- filename: aiveed-io-batch-api-openapi.yml
  format: yaml
  label: AIVeed Batch API
  slug: aiveed-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-batch-api-openapi.yml
- filename: aiveed-io-credits-api-openapi.yml
  format: yaml
  label: AIVeed Credits API
  slug: aiveed-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-credits-api-openapi.yml
- filename: aiveed-io-discovery-api-openapi.yml
  format: yaml
  label: AIVeed Discovery API
  slug: aiveed-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-discovery-api-openapi.yml
- filename: aiveed-io-docs-api-openapi.yml
  format: yaml
  label: AIVeed Docs API
  slug: aiveed-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-docs-api-openapi.yml
- filename: aiveed-io-generation-api-openapi.yml
  format: yaml
  label: AIVeed Generation API
  slug: aiveed-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-generation-api-openapi.yml
- filename: aiveed-io-jobs-api-openapi.yml
  format: yaml
  label: AIVeed Jobs API
  slug: aiveed-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-jobs-api-openapi.yml
- filename: aiveed-io-library-api-openapi.yml
  format: yaml
  label: AIVeed Library API
  slug: aiveed-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-library-api-openapi.yml
- filename: aiveed-io-system-api-openapi.yml
  format: yaml
  label: AIVeed System API
  slug: aiveed-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-system-api-openapi.yml
- filename: aiveed-io-uploads-api-openapi.yml
  format: yaml
  label: AIVeed Uploads API
  slug: aiveed-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-uploads-api-openapi.yml
- filename: aiveed-io-usage-api-openapi.yml
  format: yaml
  label: AIVeed Usage API
  slug: aiveed-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-usage-api-openapi.yml
- filename: aiveed-io-webhooks-api-openapi.yml
  format: yaml
  label: AIVeed Webhooks API
  slug: aiveed-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-webhooks-api-openapi.yml
- filename: aiveed-io-realtime-api-openapi.yml
  format: yaml
  label: AIVeed Realtime API
  slug: aiveed-io-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiveed-io/openapi/aiveed-io-realtime-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AIVeed Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIVeed declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AIVeed
provider_slug: aiveed-io
scheme_count: 2
schemes:
- format: aiv_sk_<64 hex> (71 characters)
  header: X-API-Key
  in: header
  name: apiKey
  type: apiKey
- name: bearerAuth
  note: 'Authorization: Bearer accepts an API key or a dashboard session JWT; key management routes require the session JWT.'
  scheme: bearer
  type: http
slug: aiveed-io-authentication
source_filename: aiveed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.aiveed.io/docs/authentication\ndocs: https://api.aiveed.io/docs/authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  format: aiv_sk_<64 hex> (71 characters)\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  note: 'Authorization: Bearer accepts an API key or a dashboard session JWT; key management routes require the session JWT.'\nsummary: API keys are created on the developer dashboard (up to 5 active per account, optional expires_in_days), rotated with immediate invalidation, and revoked irreversibly. Keys are never accepted in the query string. Key-management routes are session-only so a leaked key cannot mint keys (403 insufficient_scope).\nkey_scopes:\n- scope: generate\n  grants: 'Job creation: /generate/*, /extend/video, /batch, /uploads, /webhooks management'\n- scope: read\n  grants: 'Reads: /jobs, /videos, /images, /credits, /usage/*, SSE tickets and streams'\n\
  webhook_signing:\n  header: X-AIVeed-Signature\n  format: t=<unix-seconds>,sha256=<hex>\n  algorithm: HMAC-SHA256(secret, t + \".\" + raw_body)\n  tolerance_seconds: 300\n  source: https://api.aiveed.io/docs/webhooks\n"
source_yaml_url: https://artifacts.apis.io/aiveed-io/authentication/aiveed-io-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Generative AI
- Media
- MCP
- Webhook
---

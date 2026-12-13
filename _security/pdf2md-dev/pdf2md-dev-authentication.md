---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: pdf2md-dev-config-api-openapi.yml
  format: yaml
  label: PDF2MD Config API
  slug: pdf2md-dev-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-config-api-openapi.yml
- filename: pdf2md-dev-identity-api-openapi.yml
  format: yaml
  label: PDF2MD Identity API
  slug: pdf2md-dev-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-identity-api-openapi.yml
- filename: pdf2md-dev-jobs-api-openapi.yml
  format: yaml
  label: PDF2MD Jobs API
  slug: pdf2md-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-jobs-api-openapi.yml
- filename: pdf2md-dev-settings-api-openapi.yml
  format: yaml
  label: PDF2MD Settings API
  slug: pdf2md-dev-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-settings-api-openapi.yml
- filename: pdf2md-dev-v2-account-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Account API
  slug: pdf2md-dev-v2-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-account-api-openapi.yml
- filename: pdf2md-dev-v2-admin-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Admin API
  slug: pdf2md-dev-v2-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-admin-api-openapi.yml
- filename: pdf2md-dev-v2-api-keys-api-openapi.yml
  format: yaml
  label: PDF2MD v2 API Keys API
  slug: pdf2md-dev-v2-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-api-keys-api-openapi.yml
- filename: pdf2md-dev-v2-auth-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Auth API
  slug: pdf2md-dev-v2-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-auth-api-openapi.yml
- filename: pdf2md-dev-v2-billing-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Billing API
  slug: pdf2md-dev-v2-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-billing-api-openapi.yml
- filename: pdf2md-dev-v2-jobs-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Jobs API
  slug: pdf2md-dev-v2-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-jobs-api-openapi.yml
- filename: pdf2md-dev-v2-mcp-api-openapi.yml
  format: yaml
  label: PDF2MD v2 MCP API
  slug: pdf2md-dev-v2-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-mcp-api-openapi.yml
- filename: pdf2md-dev-v2-webhooks-api-openapi.yml
  format: yaml
  label: PDF2MD v2 Webhooks API
  slug: pdf2md-dev-v2-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf2md-dev/openapi/pdf2md-dev-v2-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: PDF2MD Authentication
name_suffix: Authentication
oauth_flows: []
overview: PDF2MD secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PDF2MD
provider_slug: pdf2md-dev
scheme_count: 3
schemes:
- description: 'v2 (EP-023-T9): support read-view secret (ADMIN_SECRET). Server-only; empty → /api/v2/admin/* 404.'
  name: AdminSecret
  scheme: bearer
  sources:
  - openapi/pdf2md-dev-openapi.json
  type: http
- description: 'v2 (EP-023): the extension/web OAuth session (Google login). Used by the UI for /api/v2/me, /api/v2/limits, /api/v2/api-keys.'
  in: cookie
  name: Session
  parameter: p2m_session
  sources:
  - openapi/pdf2md-dev-openapi.json
  type: apiKey
- description: 'v2 (EP-048): a one-time, short-TTL ticket from POST /api/v2/jobs/upload-ticket, bound

    server-side to {device, account, tier, byte cap}. Authenticates the streamed

    POST /api/v2/jobs/upload WITHOUT a per-body ES256 signature (so the body can stream).

    Single-use (consumed on arrival) and short-lived, which bounds theft/replay.'
  in: header
  name: UploadTicket
  parameter: Upload-Ticket
  sources:
  - openapi/pdf2md-dev-openapi.json
  type: apiKey
slug: pdf2md-dev-authentication
source_filename: pdf2md-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/pdf2md-dev-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: AdminSecret\n  type: http\n  scheme: bearer\n  description: 'v2 (EP-023-T9): support read-view secret (ADMIN_SECRET). Server-only; empty\n    → /api/v2/admin/* 404.'\n  sources:\n  - openapi/pdf2md-dev-openapi.json\n- name: Session\n  type: apiKey\n  in: cookie\n  parameter: p2m_session\n  description: 'v2 (EP-023): the extension/web OAuth session (Google login). Used by the UI\n    for /api/v2/me, /api/v2/limits, /api/v2/api-keys.'\n  sources:\n  - openapi/pdf2md-dev-openapi.json\n- name: UploadTicket\n  type: apiKey\n  in: header\n  parameter: Upload-Ticket\n  description: |-\n    v2 (EP-048): a one-time, short-TTL ticket from POST /api/v2/jobs/upload-ticket, bound\n    server-side to {device, account, tier, byte cap}. Authenticates the streamed\n    POST /api/v2/jobs/upload WITHOUT a per-body\
  \ ES256 signature (so the body can stream).\n    Single-use (consumed on arrival) and short-lived, which bounds theft/replay.\n  sources:\n  - openapi/pdf2md-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pdf2md-dev/authentication/pdf2md-dev-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- PDF
- Conversion
- Markdown
- OCR
---

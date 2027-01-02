---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hrum-ai-partners-api-openapi.yml
  format: yaml
  label: HRUM (흐름) Partners API
  slug: hrum-ai-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hrum-ai/openapi/hrum-ai-partners-api-openapi.yml
auth_types:
- apiKey
- hmac
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: HRUM (흐름) Authentication
name_suffix: Authentication
oauth_flows: []
overview: HRUM (흐름) secures its APIs with apiKey, hmac, and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HRUM (흐름)
provider_slug: hrum-ai
scheme_count: 3
schemes:
- description: Partner API key in X-Partner-Api-Key (prefix float_live_), shown once at issuance. Keys can be limited to scopes payments, orders.read, refunds, settlement.read, webhooks, apps; calls outside the scope return 403 KEY_SCOPE_MISSING. Saju and reading APIs use the master (all-scope) key.
  in: header
  name: partnerKey
  parameter: X-Partner-Api-Key
  sources:
  - openapi/hrum-ai-payments-openapi.yml
  type: apiKey
- description: Console management token (hrum_cm_…, 30 days) for /api/v1/partners/v1/console-ai/*, issued through a human consent flow; write scopes keys, credit, hosting, seller, hosting_ops are ticked individually by the user.
  name: consoleManagementToken
  parameter: Authorization
  scheme: bearer
  sources:
  - https://hrum.ai/llms.txt
  type: http
- description: Outbound seller webhooks signed t=<unix>,v1=<hex> with HMAC-SHA256 over t + "." + raw body using whsec_ secret; reject t older than 5 minutes.
  name: webhookSignature
  parameter: Hrum-Signature
  sources:
  - https://hrum.ai/hosting-docs.html#webhooks
  type: hmac
slug: hrum-ai-authentication
source_filename: hrum-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://hrum.ai/docs.html#api-key; https://hrum.ai/llms.txt; openapi/hrum-ai-payments-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - hmac\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: partnerKey\n  type: apiKey\n  in: header\n  parameter: X-Partner-Api-Key\n  sources:\n  - openapi/hrum-ai-payments-openapi.yml\n  description: Partner API key in X-Partner-Api-Key (prefix float_live_), shown once at issuance. Keys can be limited to scopes payments, orders.read, refunds, settlement.read, webhooks, apps; calls outside\n    the scope return 403 KEY_SCOPE_MISSING. Saju and reading APIs use the master (all-scope) key.\n- name: consoleManagementToken\n  type: http\n  scheme: bearer\n  parameter: Authorization\n  description: Console management token (hrum_cm_…, 30 days) for /api/v1/partners/v1/console-ai/*, issued through a human consent flow; write scopes keys, credit, hosting, seller, hosting_ops are ticked\n    individually\
  \ by the user.\n  sources:\n  - https://hrum.ai/llms.txt\n- name: webhookSignature\n  type: hmac\n  parameter: Hrum-Signature\n  description: Outbound seller webhooks signed t=<unix>,v1=<hex> with HMAC-SHA256 over t + \".\" + raw body using whsec_ secret; reject t older than 5 minutes.\n  sources:\n  - https://hrum.ai/hosting-docs.html#webhooks\ndocs: https://hrum.ai/docs.html#api-key\n"
source_yaml_url: https://artifacts.apis.io/hrum-ai/authentication/hrum-ai-authentication.yml
summary_line: apiKey/hmac/http · 3 schemes
tags:
- Company
- Saju
- Fortune Telling
- Astrology
- Artificial Intelligence
- LLM
- Payments
- App Hosting
- No-Code
- MCP
- South Korea
- Webhook
---

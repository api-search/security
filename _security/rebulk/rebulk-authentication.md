---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: rebulk-alert-rules-api-openapi.yml
  format: yaml
  label: Rebulk Alert Rules API
  slug: rebulk-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-alert-rules-api-openapi.yml
- filename: rebulk-authentication-api-openapi.yml
  format: yaml
  label: Rebulk Authentication API
  slug: rebulk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-authentication-api-openapi.yml
- filename: rebulk-blueprint-api-openapi.yml
  format: yaml
  label: Rebulk Blueprint API
  slug: rebulk-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-blueprint-api-openapi.yml
- filename: rebulk-content-api-openapi.yml
  format: yaml
  label: Rebulk Content API
  slug: rebulk-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-content-api-openapi.yml
- filename: rebulk-customer-portal-api-openapi.yml
  format: yaml
  label: Rebulk Customer Portal API
  slug: rebulk-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-customer-portal-api-openapi.yml
- filename: rebulk-deliveries-api-openapi.yml
  format: yaml
  label: Rebulk Deliveries API
  slug: rebulk-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-deliveries-api-openapi.yml
- filename: rebulk-docs-api-openapi.yml
  format: yaml
  label: Rebulk Docs API
  slug: rebulk-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-docs-api-openapi.yml
- filename: rebulk-ingest-api-openapi.yml
  format: yaml
  label: Rebulk Ingest API
  slug: rebulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-ingest-api-openapi.yml
- filename: rebulk-lead-intake-api-openapi.yml
  format: yaml
  label: Rebulk Lead intake API
  slug: rebulk-lead-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-lead-intake-api-openapi.yml
- filename: rebulk-materials-api-openapi.yml
  format: yaml
  label: Rebulk Materials API
  slug: rebulk-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-materials-api-openapi.yml
- filename: rebulk-notifications-api-openapi.yml
  format: yaml
  label: Rebulk Notifications API
  slug: rebulk-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-notifications-api-openapi.yml
- filename: rebulk-push-devices-api-openapi.yml
  format: yaml
  label: Rebulk Push Devices API
  slug: rebulk-push-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-push-devices-api-openapi.yml
- filename: rebulk-reference-api-openapi.yml
  format: yaml
  label: Rebulk Reference API
  slug: rebulk-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-reference-api-openapi.yml
- filename: rebulk-sites-api-openapi.yml
  format: yaml
  label: Rebulk Sites API
  slug: rebulk-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-sites-api-openapi.yml
- filename: rebulk-usage-api-openapi.yml
  format: yaml
  label: Rebulk Usage API
  slug: rebulk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-usage-api-openapi.yml
- filename: rebulk-webhooks-api-openapi.yml
  format: yaml
  label: Rebulk Webhooks API
  slug: rebulk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebulk/openapi/rebulk-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Rebulk Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rebulk secures its APIs with apiKey and http across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Rebulk
provider_slug: rebulk
scheme_count: 5
schemes:
- description: 'A session token from `POST /session`, `POST /session/google` or

    `POST /registration`. Sent as `Authorization: Bearer <token>`.'
  name: sessionBearer
  scheme: bearer
  sources:
  - openapi/rebulk-transload-openapi.yml
  type: http
- description: 'The signed cookie the operator portal sets. Browsers send it

    automatically; it is not usable from a non-browser client.'
  in: cookie
  name: sessionCookie
  parameter: session_token
  sources:
  - openapi/rebulk-transload-openapi.yml
  type: apiKey
- description: HTTP Basic, username `actionmailbox`. Used only by the email receiver.
  name: basicAuth
  scheme: basic
  sources:
  - openapi/rebulk-transload-openapi.yml
  type: http
- description: Twilio's HMAC-SHA1 request signature.
  in: header
  name: twilioSignature
  parameter: X-Twilio-Signature
  sources:
  - openapi/rebulk-transload-openapi.yml
  type: apiKey
- description: Base64 HMAC-SHA256 of the raw request body.
  in: header
  name: intuitSignature
  parameter: intuit-signature
  sources:
  - openapi/rebulk-transload-openapi.yml
  type: apiKey
slug: rebulk-authentication
source_filename: rebulk-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://app.rebulk.com/openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: sessionBearer\n  type: http\n  scheme: bearer\n  description: 'A session token from `POST /session`, `POST /session/google` or\n\n    `POST /registration`. Sent as `Authorization: Bearer <token>`.'\n  sources:\n  - openapi/rebulk-transload-openapi.yml\n- name: sessionCookie\n  type: apiKey\n  in: cookie\n  parameter: session_token\n  description: 'The signed cookie the operator portal sets. Browsers send it\n\n    automatically; it is not usable from a non-browser client.'\n  sources:\n  - openapi/rebulk-transload-openapi.yml\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: HTTP Basic, username `actionmailbox`. Used only by the email receiver.\n  sources:\n  - openapi/rebulk-transload-openapi.yml\n- name: twilioSignature\n  type: apiKey\n  in: header\n  parameter: X-Twilio-Signature\n\
  \  description: Twilio's HMAC-SHA1 request signature.\n  sources:\n  - openapi/rebulk-transload-openapi.yml\n- name: intuitSignature\n  type: apiKey\n  in: header\n  parameter: intuit-signature\n  description: Base64 HMAC-SHA256 of the raw request body.\n  sources:\n  - openapi/rebulk-transload-openapi.yml\ndocs: https://app.rebulk.com/openapi.yaml\nnotes:\n- The transload OpenAPI states there is no personal-access-token (rbk_...) authentication on /api/v1; sessions carrying the blueprint scope are rejected fail-closed by endpoints that have not opted into it.\n- The MCP server at https://app.rebulk.com/api/mcp uses OAuth 2.0 authorization code with PKCE S256, refresh tokens, dynamic client registration and scope mcp (https://app.rebulk.com/.well-known/oauth-authorization-server).\n- The agent surface lead-intake endpoints on rebulk.com need no authentication.\n"
source_yaml_url: https://artifacts.apis.io/rebulk/authentication/rebulk-authentication.yml
summary_line: apiKey/http · 5 schemes
tags:
- Company
- Rail
- Logistics
- Transload
- Bulk Materials
- Supply Chain
- Inventory
- Y Combinator
- MCP
---

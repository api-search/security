---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jetapi-io-openapi-from-postman.yml
  format: yaml
  label: JetAPI Messaging API
  slug: jetapi-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetapi-io/openapi/_ae-authored/jetapi-io-openapi-from-postman.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JetAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: JetAPI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: JetAPI
provider_slug: jetapi-io
scheme_count: 2
schemes:
- description: Jetapi uses Bearer Token authorization for all client requests. Token obtained in the personal account; missing or invalid returns HTTP 401 (Not authorized).
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
- description: HMAC SHA-256 checksum keyed with the IDEMPOTENCY KEY from the personal account (optional, for idempotent requests)
  header: checksum
  in: header
  name: checksum
  purpose: idempotency
  type: apiKey
slug: jetapi-io-authentication
source_filename: jetapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://documenter.gw.postman.com/api/collections/31634267/2sA2r834S1?segregateAuth=true&versionTag=latest\ndocs: https://docs.jetapi.io/\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Jetapi uses Bearer Token authorization for all client requests. Token obtained in the personal account; missing or invalid returns HTTP 401 (Not authorized).\n- name: checksum\n  type: apiKey\n  in: header\n  header: checksum\n  purpose: idempotency\n  description: HMAC SHA-256 checksum keyed with the IDEMPOTENCY KEY from the personal account (optional, for idempotent requests)\nsummary: Single bearer token per account/instance; corporate developers use the same bearer scheme on /developer/v1 instance-management endpoints.\n"
source_yaml_url: https://artifacts.apis.io/jetapi-io/authentication/jetapi-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Messaging
- WhatsApp
- Telegram
- SMS
- Chatbots
- Webhook
- MCP
- CRM Integration
---

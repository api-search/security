---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: smshub-dev-alerts-api-openapi.yml
  format: yaml
  label: SMSHub Alerts API
  slug: smshub-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-alerts-api-openapi.yml
- filename: smshub-dev-blocked-api-openapi.yml
  format: yaml
  label: SMSHub Blocked API
  slug: smshub-dev-blocked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-blocked-api-openapi.yml
- filename: smshub-dev-conversations-api-openapi.yml
  format: yaml
  label: SMSHub Conversations API
  slug: smshub-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-conversations-api-openapi.yml
- filename: smshub-dev-credits-api-openapi.yml
  format: yaml
  label: SMSHub Credits API
  slug: smshub-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-credits-api-openapi.yml
- filename: smshub-dev-groups-api-openapi.yml
  format: yaml
  label: SMSHub Groups API
  slug: smshub-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-groups-api-openapi.yml
- filename: smshub-dev-invites-api-openapi.yml
  format: yaml
  label: SMSHub Invites API
  slug: smshub-dev-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-invites-api-openapi.yml
- filename: smshub-dev-lines-api-openapi.yml
  format: yaml
  label: SMSHub Lines API
  slug: smshub-dev-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-lines-api-openapi.yml
- filename: smshub-dev-messages-api-openapi.yml
  format: yaml
  label: SMSHub Messages API
  slug: smshub-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-messages-api-openapi.yml
- filename: smshub-dev-numbers-api-openapi.yml
  format: yaml
  label: SMSHub Numbers API
  slug: smshub-dev-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-numbers-api-openapi.yml
- filename: smshub-dev-redeem-api-openapi.yml
  format: yaml
  label: SMSHub Redeem API
  slug: smshub-dev-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-redeem-api-openapi.yml
- filename: smshub-dev-webhooks-api-openapi.yml
  format: yaml
  label: SMSHub Webhooks API
  slug: smshub-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smshub-dev/openapi/smshub-dev-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SMSHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: SMSHub secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SMSHub
provider_slug: smshub-dev
scheme_count: 2
schemes:
- example: 'X-API-Key: smshub_...'
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/smshub-dev-openapi.yml
  - https://raw.githubusercontent.com/profullstack/smshub/master/src/app/docs/api/page.tsx
  type: apiKey
- description: 'Authorization: Bearer smshub_...'
  name: bearer
  scheme: bearer
  sources:
  - openapi/smshub-dev-openapi.yml
  - https://raw.githubusercontent.com/profullstack/smshub/master/src/app/docs/api/page.tsx
  type: http
slug: smshub-dev-authentication
source_filename: smshub-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/profullstack/smshub/master/src/app/docs/api/page.tsx\ndocs: https://smshub.dev/docs/api\nnote: smshub.dev timed out from this host on 2026-12-24; the docs page text was read from the provider's own source for that page (profullstack/smshub src/app/docs/api/page.tsx).\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  key_prefix: smshub_\n  key_issuance: 'Create an API key in Settings → API Keys (https://smshub.dev/settings/api-keys).'\n  shared_across: 'The same key works for the REST API, the CLI and MCP.'\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  example: 'X-API-Key: smshub_...'\n  sources:\n  - openapi/smshub-dev-openapi.yml\n  - https://raw.githubusercontent.com/profullstack/smshub/master/src/app/docs/api/page.tsx\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer smshub_...'\n  sources:\n\
  \  - openapi/smshub-dev-openapi.yml\n  - https://raw.githubusercontent.com/profullstack/smshub/master/src/app/docs/api/page.tsx\nmcp:\n  endpoint: https://smshub.dev/api/mcp\n  transport: streamable-http\n  auth: 'your key in X-API-Key or Authorization: Bearer'\n"
source_yaml_url: https://artifacts.apis.io/smshub-dev/authentication/smshub-dev-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- SMS
- Messaging
- Phone Numbers
- Verification Codes
- Twilio
- Telnyx
- Webhooks
- AI Agents
- MCP
---

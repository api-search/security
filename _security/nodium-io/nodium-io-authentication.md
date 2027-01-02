---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nodium-io-api-keys-api-openapi.yml
  format: yaml
  label: Nodium API keys API
  slug: nodium-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-api-keys-api-openapi.yml
- filename: nodium-io-billing-api-openapi.yml
  format: yaml
  label: Nodium Billing API
  slug: nodium-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-billing-api-openapi.yml
- filename: nodium-io-broadcasts-api-openapi.yml
  format: yaml
  label: Nodium Broadcasts API
  slug: nodium-io-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-broadcasts-api-openapi.yml
- filename: nodium-io-channels-api-openapi.yml
  format: yaml
  label: Nodium Channels API
  slug: nodium-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-channels-api-openapi.yml
- filename: nodium-io-contacts-api-openapi.yml
  format: yaml
  label: Nodium Contacts API
  slug: nodium-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-contacts-api-openapi.yml
- filename: nodium-io-conversations-api-openapi.yml
  format: yaml
  label: Nodium Conversations API
  slug: nodium-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-conversations-api-openapi.yml
- filename: nodium-io-events-api-openapi.yml
  format: yaml
  label: Nodium Events API
  slug: nodium-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-events-api-openapi.yml
- filename: nodium-io-flows-api-openapi.yml
  format: yaml
  label: Nodium Flows API
  slug: nodium-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-flows-api-openapi.yml
- filename: nodium-io-media-api-openapi.yml
  format: yaml
  label: Nodium Media API
  slug: nodium-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-media-api-openapi.yml
- filename: nodium-io-messages-api-openapi.yml
  format: yaml
  label: Nodium Messages API
  slug: nodium-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-messages-api-openapi.yml
- filename: nodium-io-sandbox-api-openapi.yml
  format: yaml
  label: Nodium Sandbox API
  slug: nodium-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-sandbox-api-openapi.yml
- filename: nodium-io-statistics-api-openapi.yml
  format: yaml
  label: Nodium Statistics API
  slug: nodium-io-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-statistics-api-openapi.yml
- filename: nodium-io-status-api-openapi.yml
  format: yaml
  label: Nodium Status API
  slug: nodium-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-status-api-openapi.yml
- filename: nodium-io-templates-api-openapi.yml
  format: yaml
  label: Nodium Templates API
  slug: nodium-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-templates-api-openapi.yml
- filename: nodium-io-tenants-api-openapi.yml
  format: yaml
  label: Nodium Tenants API
  slug: nodium-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-tenants-api-openapi.yml
- filename: nodium-io-webhooks-api-openapi.yml
  format: yaml
  label: Nodium Webhooks API
  slug: nodium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nodium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nodium secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nodium
provider_slug: nodium-io
scheme_count: 1
schemes:
- description: 'Send `Authorization: Bearer nod_…`. A key belongs to your account and acts as itself, not as the person who created it: removing that person does not revoke the key, and messages it sends are attributed to the key''s label. Name the client with the `Nodium-Tenant` header (its id, or your own `externalId`); a key pinned to one client acts on that client only.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/nodium-io-openapi.yml
  type: http
slug: nodium-io-authentication
source_filename: nodium-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/nodium-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Send `Authorization: Bearer nod_…`. A key belongs to your account and acts as\n    itself, not as the person who created it: removing that person does not revoke the key,\n    and messages it sends are attributed to the key''s label. Name the client with the `Nodium-Tenant`\n    header (its id, or your own `externalId`); a key pinned to one client acts on that client\n    only.'\n  sources:\n  - openapi/nodium-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nodium-io/authentication/nodium-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- WhatsApp
- Messaging
- Conversations
- Webhook
- Templates
- Multi-Tenant
- MCP
---

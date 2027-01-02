---
anonymous_access: false
api_key_in: []
api_specs:
- filename: elaan-io-api-keys-api-openapi.yml
  format: yaml
  label: Elaan API Keys API
  slug: elaan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-api-keys-api-openapi.yml
- filename: elaan-io-auth-api-openapi.yml
  format: yaml
  label: Elaan Auth API
  slug: elaan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-auth-api-openapi.yml
- filename: elaan-io-billing-api-openapi.yml
  format: yaml
  label: Elaan Billing API
  slug: elaan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-billing-api-openapi.yml
- filename: elaan-io-brandings-api-openapi.yml
  format: yaml
  label: Elaan Brandings API
  slug: elaan-io-brandings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-brandings-api-openapi.yml
- filename: elaan-io-contacts-api-openapi.yml
  format: yaml
  label: Elaan Contacts API
  slug: elaan-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-contacts-api-openapi.yml
- filename: elaan-io-email-templates-api-openapi.yml
  format: yaml
  label: Elaan Email Templates API
  slug: elaan-io-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-templates-api-openapi.yml
- filename: elaan-io-email-transport-api-openapi.yml
  format: yaml
  label: Elaan Email Transport API
  slug: elaan-io-email-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-transport-api-openapi.yml
- filename: elaan-io-health-api-openapi.yml
  format: yaml
  label: Elaan Health API
  slug: elaan-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-health-api-openapi.yml
- filename: elaan-io-inbox-templates-api-openapi.yml
  format: yaml
  label: Elaan Inbox Templates API
  slug: elaan-io-inbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-inbox-templates-api-openapi.yml
- filename: elaan-io-meta-api-openapi.yml
  format: yaml
  label: Elaan Meta API
  slug: elaan-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-meta-api-openapi.yml
- filename: elaan-io-notification-types-api-openapi.yml
  format: yaml
  label: Elaan Notification Types API
  slug: elaan-io-notification-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notification-types-api-openapi.yml
- filename: elaan-io-notifications-api-openapi.yml
  format: yaml
  label: Elaan Notifications API
  slug: elaan-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notifications-api-openapi.yml
- filename: elaan-io-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Push Templates API
  slug: elaan-io-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-templates-api-openapi.yml
- filename: elaan-io-push-transport-api-openapi.yml
  format: yaml
  label: Elaan Push Transport API
  slug: elaan-io-push-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-transport-api-openapi.yml
- filename: elaan-io-sender-domains-api-openapi.yml
  format: yaml
  label: Elaan Sender Domains API
  slug: elaan-io-sender-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-sender-domains-api-openapi.yml
- filename: elaan-io-web-push-api-openapi.yml
  format: yaml
  label: Elaan Web Push API
  slug: elaan-io-web-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-api-openapi.yml
- filename: elaan-io-web-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Web Push Templates API
  slug: elaan-io-web-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-templates-api-openapi.yml
- filename: elaan-io-webhooks-api-openapi.yml
  format: yaml
  label: Elaan Webhooks API
  slug: elaan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Elaan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Elaan declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Elaan
provider_slug: elaan-io
scheme_count: 2
schemes:
- format: Bearer sk_...
  grants: management calls, triggering events, minting contact tokens
  header: Authorization
  holder: your backend
  name: service-key
  scheme: bearer
  type: http
- format: Bearer eyJ...
  grants: a single contact's inbox, preferences, push tokens and stream; no management routes
  header: Authorization
  holder: browser / SDK
  lifetime_seconds: 900
  minted_by: POST /v1/contacts/tokens (operationId issue_contact_token_v1_contacts_tokens_post)
  name: contact-token
  scheme: bearer
  type: http
slug: elaan-io-authentication
source_filename: elaan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Elaan authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://elaan.io/docs/authentication.html\ndocs: https://elaan.io/docs/authentication.html\nschemes:\n- name: service-key\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer sk_...\n  holder: your backend\n  grants: management calls, triggering events, minting contact tokens\n- name: contact-token\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer eyJ...\n  holder: browser / SDK\n  lifetime_seconds: 900\n  minted_by: POST /v1/contacts/tokens (operationId issue_contact_token_v1_contacts_tokens_post)\n  grants: a single contact's inbox, preferences, push tokens and stream; no management routes\nkey_prefixes:\n- sk_\nkey_management:\n  issue: issue_api_key_v1_api_keys_post\n  list: list_api_keys_v1_api_keys_get\n  revoke: revoke_api_key_v1_api_keys__api_key_id__delete\n  console: https://console.elaan.io\nnote: The published OpenAPI declares no securitySchemes,\
  \ only an optional authorization header parameter; the schemes above are from the docs.\n"
source_yaml_url: https://artifacts.apis.io/elaan-io/authentication/elaan-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Notification
- In-App Inbox
- Email
- Push Notifications
- Messaging
- Real-Time
- Server-Sent Events
- Multi-Tenant
- Self-Hosted
- MCP
---

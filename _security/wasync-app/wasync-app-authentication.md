---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wasync-app-account-api-openapi.yml
  format: yaml
  label: WASync Account API
  slug: wasync-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-account-api-openapi.yml
- filename: wasync-app-connections-api-openapi.yml
  format: yaml
  label: WASync Connections API
  slug: wasync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-connections-api-openapi.yml
- filename: wasync-app-messages-api-openapi.yml
  format: yaml
  label: WASync Messages API
  slug: wasync-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-messages-api-openapi.yml
- filename: wasync-app-reports-api-openapi.yml
  format: yaml
  label: WASync Reports API
  slug: wasync-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-reports-api-openapi.yml
- filename: wasync-app-webhook-api-openapi.yml
  format: yaml
  label: WASync Webhook API
  slug: wasync-app-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-webhook-api-openapi.yml
auth_types: []
description: Authentication methods for WASync API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: WASync Authentication
name_suffix: Authentication
oauth_flows: []
overview: WASync declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: WASync
provider_slug: wasync-app
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer wsk_live_… now works on every endpoint.'
  header: Authorization
  location: header
  name: API Key
  type: http-bearer
- evidence: OAuth 2.0 remains, unchanged, for apps that OTHER WASync customers install and consent to.
  name: OAuth 2.0
  type: oauth2
slug: wasync-app-authentication
source_filename: wasync-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.wasync.app/docs/quickstart
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.wasync.app/docs/quickstart\nsources:\n- https://docs.wasync.app/docs/quickstart\n- https://docs.wasync.app/docs/changelog/2026-09-14\n- https://docs.wasync.app/docs/changelog/2026-08-17\n- https://docs.wasync.app/docs\ndescription: Authentication methods for WASync API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authorization: Bearer wsk_live_… now works on every endpoint.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth 2.0 remains, unchanged, for apps that OTHER WASync customers install and consent to.\ndocs: https://docs.wasync.app/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/wasync-app/authentication/wasync-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- WhatsApp
- CRM
- Integration
- Bitrix24
- Pipedrive
---

---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: telli-account-api-openapi.yml
  format: yaml
  label: telli Account API
  slug: telli-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-account-api-openapi.yml
- filename: telli-add-contact-api-openapi.yml
  format: yaml
  label: telli Add Contact API
  slug: telli-add-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-add-contact-api-openapi.yml
- filename: telli-add-contacts-batch-api-openapi.yml
  format: yaml
  label: telli Add Contacts Batch API
  slug: telli-add-contacts-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-add-contacts-batch-api-openapi.yml
- filename: telli-agents-api-openapi.yml
  format: yaml
  label: telli Agents API
  slug: telli-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-agents-api-openapi.yml
- filename: telli-contacts-api-openapi.yml
  format: yaml
  label: telli Contacts API
  slug: telli-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-contacts-api-openapi.yml
- filename: telli-delete-contact-api-openapi.yml
  format: yaml
  label: telli Delete Contact API
  slug: telli-delete-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-delete-contact-api-openapi.yml
- filename: telli-external-api-openapi.yml
  format: yaml
  label: telli External API
  slug: telli-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-external-api-openapi.yml
- filename: telli-get-call-api-openapi.yml
  format: yaml
  label: telli Get Call API
  slug: telli-get-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-get-call-api-openapi.yml
- filename: telli-get-contact-api-openapi.yml
  format: yaml
  label: telli Get Contact API
  slug: telli-get-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-get-contact-api-openapi.yml
- filename: telli-get-contact-by-external-id-api-openapi.yml
  format: yaml
  label: telli Get Contact By External Id API
  slug: telli-get-contact-by-external-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-get-contact-by-external-id-api-openapi.yml
- filename: telli-get-contacts-batch-api-openapi.yml
  format: yaml
  label: telli Get Contacts Batch API
  slug: telli-get-contacts-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-get-contacts-batch-api-openapi.yml
- filename: telli-initiate-call-api-openapi.yml
  format: yaml
  label: telli Initiate Call API
  slug: telli-initiate-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-initiate-call-api-openapi.yml
- filename: telli-list-calls-api-openapi.yml
  format: yaml
  label: telli List Calls API
  slug: telli-list-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-list-calls-api-openapi.yml
- filename: telli-phone-numbers-api-openapi.yml
  format: yaml
  label: telli Phone Numbers API
  slug: telli-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-phone-numbers-api-openapi.yml
- filename: telli-properties-api-openapi.yml
  format: yaml
  label: telli Properties API
  slug: telli-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-properties-api-openapi.yml
- filename: telli-remove-from-auto-dialer-api-openapi.yml
  format: yaml
  label: telli Remove From Auto Dialer API
  slug: telli-remove-from-auto-dialer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-remove-from-auto-dialer-api-openapi.yml
- filename: telli-remove-from-auto-dialer-batch-api-openapi.yml
  format: yaml
  label: telli Remove From Auto Dialer Batch API
  slug: telli-remove-from-auto-dialer-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-remove-from-auto-dialer-batch-api-openapi.yml
- filename: telli-schedule-call-api-openapi.yml
  format: yaml
  label: telli Schedule Call API
  slug: telli-schedule-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-schedule-call-api-openapi.yml
- filename: telli-schedule-calls-batch-api-openapi.yml
  format: yaml
  label: telli Schedule Calls Batch API
  slug: telli-schedule-calls-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-schedule-calls-batch-api-openapi.yml
- filename: telli-update-contact-api-openapi.yml
  format: yaml
  label: telli Update Contact API
  slug: telli-update-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-update-contact-api-openapi.yml
- filename: telli-update-contacts-batch-api-openapi.yml
  format: yaml
  label: telli Update Contacts Batch API
  slug: telli-update-contacts-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-update-contacts-batch-api-openapi.yml
- filename: telli-verify-api-key-api-openapi.yml
  format: yaml
  label: telli Verify Api Key API
  slug: telli-verify-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telli/openapi/telli-verify-api-key-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: telli Authentication
name_suffix: Authentication
oauth_flows: []
overview: telli secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: telli
provider_slug: telli
scheme_count: 3
schemes:
- description: 'API key must be provided as: Bearer <api_key>'
  in: header
  name: apiKey
  parameter: Authorization
  sources:
  - openapi/telli-v1-openapi.yml
  type: apiKey
- description: API key authentication. Use your telli API key as the bearer token.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/telli-v2-openapi.yml
  type: http
- authorization_servers:
  - https://api.telli.com/auth
  description: The MCP server is a personal connection authorized via OAuth in the telli app; protected resource metadata names authorization server https://api.telli.com/auth and bearer tokens in the header.
  name: telli MCP OAuth
  protected_resource_metadata: https://mcp.telli.com/.well-known/oauth-protected-resource
  sources:
  - https://docs.telli.com/platform/mcp.md
  surface: https://mcp.telli.com/mcp
  type: oauth2
slug: telli-authentication
source_filename: telli-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.telli.com/api-getting-started.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.telli.com/api-getting-started.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'API key must be provided as: Bearer <api_key>'\n  sources:\n  - openapi/telli-v1-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key authentication. Use your telli API key as the bearer token.\n  sources:\n  - openapi/telli-v2-openapi.yml\n- name: telli MCP OAuth\n  type: oauth2\n  surface: https://mcp.telli.com/mcp\n  description: The MCP server is a personal connection authorized via OAuth in the telli app; protected resource metadata names authorization server https://api.telli.com/auth and bearer tokens in the header.\n  protected_resource_metadata: https://mcp.telli.com/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://api.telli.com/auth\n\
  \  sources:\n  - https://docs.telli.com/platform/mcp.md\nsources:\n- https://docs.telli.com/api-getting-started.md\n- https://docs.telli.com/platform/mcp.md\n- https://mcp.telli.com/.well-known/oauth-protected-resource\n- openapi/telli-v1-openapi.yml\n- openapi/telli-v2-openapi.yml\ndocs: https://docs.telli.com/api-getting-started.md\nhow_to_obtain: 'Create a key in Settings > Developer > API Keys in the telli app. Choose the permissions your integration needs and optionally set an expiry date, then copy the secret before closing the\n  dialog: it is only available when created.'\nkey_features:\n  permissions: per-key permissions chosen at creation\n  expiry: optional expiry date\n  shown_once: true\nwebhook_verification:\n  method: Svix signatures (svix-id, svix-timestamp, svix-signature) verified with the portal signing secret\n  docs: https://docs.telli.com/webhooks.md\noutbound_credentials:\n  note: Credentials telli uses when its agents and workflows call YOUR systems (not authentication\
  \ to the telli API).\n  schemes:\n  - type: oauth2\n    name: Salesforce OAuth\n    evidence: A Salesforce OAuth credential connects telli to **one Salesforce user**.\n    flows:\n    - authorization_code\n    scopes:\n    - web\n    - api\n    - refresh_token\n    - id\n    how_to_obtain: Create an external client app in Salesforce, enable OAuth, copy the client ID and client secret, then create the credential in telli with those values.\n  - type: http-bearer\n    name: Bearer token\n    evidence: 'Enter the token from your external service without the `Bearer ` prefix. telli sends it in the `Authorization: Bearer <token>` header.'\n    location: header\n    header: Authorization\n    how_to_obtain: Create a Bearer token credential in Settings → Developer → Create credential and paste the token.\n  - type: hmac\n    name: HMAC-SHA256\n    evidence: Each request includes the signature header configured on the credential (`x-telli-signature` by default), containing the HMAC-SHA256 signature\
  \ of the exact request body.\n    location: header\n    header: x-telli-signature\n    how_to_obtain: Create an HMAC‑SHA256 credential in Settings → Developer → Create credential, providing the secret (or letting telli generate one).\n  sources:\n  - https://docs.telli.com/credentials/salesforce-oauth.md\n  - https://docs.telli.com/platform/browser-use/sign-in.md\n  - https://docs.telli.com/credentials/bearer-token.md\n  - https://docs.telli.com/credentials/hmac-sha256.md\n"
source_yaml_url: https://artifacts.apis.io/telli/authentication/telli-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- AI Agents
- Voice AI
- Customer Experience
- Conversational AI
- CRM Integration
- Call Automation
- MCP
---
